---
title: "Equipment Alarm Triage in MES v12 with Laya, a System One Decision Model"
description: "A Data Platform workflow asks Laya for the ISA-18.2 priority of every resource alarm, then downs the resource, holds the material, opens a protocol, requests maintenance, notifies roles and writes the logbook. We run it live and read the audit trail."
summary: "Jev and Laya answer with typed probabilities instead of text. We use Laya, an open-source model that runs next to the MES, to classify equipment alarms. A custom Connect IoT task calls a custom service, a Data Platform workflow acts on the answer, and a fail-safe rule keeps the model from ever lowering a severity when it is unsure."
categories: ["AI"]
tags: ["v12.0", "Laya", "Jev", "Data Platform", "Connect IoT", "AI Agents", "Fine-tuning"]
date: 2026-12-18
showInRSS: true
draft: false
authors:
  - Roque
---
Equipment alarms are notorious for their mysterious nature. Each machine has different alarms, different classifications and many alarms are not part of any manual. Some machines call a spindle bearing at 92 °C a warning. Others call an open door a critical alarm. 

So how can you create a system that reacts to alarms that are more or less unknowable until they happen?

In the last posts we used [agents](https://j-roque.com/posts/20261118-agenticframework/) that read, reason and write text. One of the criticisms is of course the need to use remote frontier models, when most of the use cases are based on more or less closed loop classification.

This time the model runs locally and answers one small question: it gets one alarm and returns one priority, and the MES acts on that priority without waiting for an operator.



---



{{< youtubeLite id="imVUemdRZb0" label="Equipment Alarm Triage with Laya" >}}



---

## Overview

The decision is made by **Laya**, an open-source model from the same family as **Jev**. 



These models are completely different from the traditional LLMs and are something between an LLM and an [ML classification model](https://j-roque.com/posts/20250709-ml-iot-ii/). Neither generates text. Both answer a question with a typed value and a probability.


| Part                            | What it does                                                              |
| ------------------------------- | ------------------------------------------------------------------------- |
| Laya                            | Classifies the alarm: severity, consequence, response time, nature        |
| Custom Business service         | Builds the Laya request, calls Laya, parses the answer, never throws      |
| Custom Connect IoT task         | Takes the alarm as inputs, calls the service, emits the answer as outputs |
| Data Platform workflow          | Triggered by the `ResourceAlarm` event; dedupes, asks, decides, acts      |
| `AlarmTriagePolicy` smart table | Thresholds, reasons, protocol, roles, per resource, resource type or area |


The post follows that order, then runs a Critical and a Warning alarm against a local MES v12 stack and reads what each one did. It ends by fine-tuning Laya on 45,000 synthetic alarms and running the same two alarms again with the new model.

## System One: Jev and Laya

Daniel Kahneman's **System One** is the fast, automatic kind of thinking, and **System Two** is the slow, deliberate kind. A chat model reasoning through a problem is System Two: it writes a lot of tokens and spends a lot of compute before it commits to an answer. Alarm triage has to answer in a second and has to answer the same way every time.

**Jev** is TypeSafe's proprietary, cloud-hosted System One model. You send a `state` and a list of `questions`, and it returns typed answers with probabilities. The [AI/ML API documentation](https://docs.aimlapi.com/api-references/decision-models/typesafe/jev.md) lists the question types, and [OpenRouter exposes the same decisions](https://openrouter.ai/docs/guides/features/decisions).


| Question type | Answer                                                            | Example                                                      |
| ------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| `choice`      | One option, with a probability for each option                    | Is the consequence safety, equipment, quality or throughput? |
| `score`       | A position on an ordered rubric, with a fractional expected level | How severe is this alarm on a five-level scale?              |
| `noul`        | The probability that a yes/no condition holds                     | Is this alarm a duplicate?                                   |
| `box`         | Where something is in an image (experimental, Jev 1.14)           | Not used here                                                |


**Laya** is the open-source (Apache 2.0) counterpart. It is a non-autoregressive model built on ModernBERT-large, about 421 million parameters, that you can run on your own hardware and fine-tune. It offers the same primitives behind a Jev-compatible `/v1/systemone` endpoint. The [Unsloth documentation](https://unsloth.ai/docs/models/decision-laya) has the details, and warns that Laya computes `confidence` with a different formula than Jev, so a threshold tuned for one does not carry over to the other. We compare against probabilities and calibrate the threshold on our own data.

The research around these models is recent. [JEV and Laya as System One decision layers](https://arxiv.org/pdf/2609.28940) evaluates both inside a pentest-agent harness, [JEV-as-a-Judge](https://arxiv.org/pdf/2609.26550) shows the rule "accept when confident, escalate when unsure" that our workflow also uses, and [a hitchhiker's guide to System 1 models](https://arxiv.org/pdf/2610.33775) covers the wider field. The benchmarks are mixed: Jev tends to be the more accurate of the two, and Laya is fast and local. Alarm data from the plant floor stays inside the network, so we picked Laya.

On our stack Laya runs inside the MES GenAI component, in the `core-ollama` container. Since ollama is part of the MES stack, other local models can run there too. The model shows up as `laya:latest`, 844 MB, capability `decision`. The first call takes about 9.5 seconds while the model loads. Warm calls take between 0.4 and 4.5 seconds in our runs.

A direct call shows what comes back. The request carries a compact state and four questions:

```json
{
  "model": "laya",
  "keep_alive": "30m",
  "state": {
    "alarm": { "code": "SP-VIB-900", "equipmentSeverity": "Critical",
               "description": "Spindle bearing temperature 92 C exceeds limit 85 C, rising 3 C/min during roughing",
               "subResource": "LAYA-CNC-01-Spindle" },
    "resource": { "name": "LAYA-CNC-01", "type": "CNCMachiningCenter", "state": "Standby", "area": "LAYA-Machining" },
    "work": { "materialsInProcess": 1, "product": "LAYA-Bracket", "operation": "LAYA-Machining" }
  },
  "questions": {
    "severity": {
      "type": "score",
      "instructions": "Using ISA-18.2 alarm priority (consequence of inaction combined with time available to respond), how severe is this equipment alarm really, regardless of the severity the equipment reported?",
      "criteria": [
        "Journal: no operator action needed; informational, nuisance or self-clearing",
        "Low: minor impact; can be handled at the next convenient moment",
        "Medium: moderate impact on throughput or quality if not handled within hours",
        "High: significant equipment damage, scrap or downtime if not handled within the shift",
        "Critical: risk to people, or major equipment damage or scrap within minutes; stop now"
      ]
    }
    // consequence, responseTime and nature: three `choice` questions, same shape
  }
}
```

The answer, trimmed to the severity and one `choice`:

```json
{
  "model": "laya",
  "answers": {
    "severity": {
      "type": "score",
      "score": 2.5877,
      "probabilities": { "0": 0.0081, "1": 0.1695, "2": 0.2399, "3": 0.3918, "4": 0.1908 },
      "confidence": 0.3385
    },
    "consequence": {
      "type": "choice",
      "choice": "equipment",
      "probabilities": { "safety": 0.1386, "equipment": 0.6580, "quality": 0.0644, "throughput": 0.0492, "none": 0.0897 },
      "confidence": 0.5725
    }
    // responseTime and nature follow
  },
  "usage": { "input_tokens": 912, "output_tokens": 0 }
}
```

Laya returns zero output tokens. The four answers come from one forward pass, and every one of them is a number the workflow can compare.

## The Use Case: Triage of Resource Alarms

In MES v12 every equipment alarm reaches the Data Platform as a `ResourceAlarm` IoT event. The event carries the equipment's own severity, a code, a description and a cause. Nothing in the MES reads it and decides what to do, so an operator has to see the alarm on screen and react.

We want each alarm to get a true severity on the ISA-18.2 priority scale (Journal, Low, Medium, High, Critical), and we want the follow-up for that severity to run by itself. Each severity triggers different actions in the MES:


| Final severity | What the MES does                                                                                             |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| Critical       | Resource to Unscheduled Down, hold the material in process, open a protocol, notify a role, write the logbook |
| High           | Request a maintenance activity order, notify a role, write the logbook                                        |
| Medium         | Notify a role, write the logbook                                                                              |
| Low            | Write the logbook                                                                                             |
| Journal        | Nothing in the MES; the decision event is still recorded                                                      |


No person confirms these actions. Autonomy is acceptable here because each action is something a shift supervisor would do within minutes, and because each one leaves a record. The record is a feature of its own and gets a section further down.

The starting state is a CNC machining center, `LAYA-CNC-01`, in Standby:


| ![LAYA-CNC-01 resource page in Standby](https://image.j-roque.com/posts/20261214-laya-alarm-triage/01-resource-standby.png) |
| :---------------------------------------------------------------------------------------------------------------------------: |
| *LAYA-CNC-01 before the alarm: Standby (SBY)* — Image source: *Critical Manufacturing MES v12, local stack*                 |


## Feature 1: A Controller in the Data Platform

The logic lives in a Connect IoT automation controller, but this one is not tied to equipment. Its scope is `DataPlatform`, so it runs next to the event store and starts from an IoT event, not from a driver. The controller is called `LAYA-AlarmTriage` and subscribes to `ResourceAlarm`.


| ![Automation Controller LAYA-AlarmTriage with scope Data Platform](https://image.j-roque.com/posts/20261214-laya-alarm-triage/10-controller-details.png) |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Controller details: scope Data Platform, trigger IoT event `ResourceAlarm`* — Image source: *Critical Manufacturing MES v12, local stack*               |


The [Data Platform documentation](https://help.criticalmanufacturing.com/userguide/data-platform/) covers the event store. The [Automation Task Library](https://help.criticalmanufacturing.com/userguide/automation/administration/automation-tasks-library/) page covers the tasks that this controller uses.

## Feature 2: The Policy Is a Smart Table

The workflow contains no MES names. It does not know which hold reason to use, which protocol to open or which role to notify. All of that comes from the `AlarmTriagePolicy` smart table, resolved per resource, then resource type, then area.


| ![AlarmTriagePolicy smart table with two rows](https://image.j-roque.com/posts/20261214-laya-alarm-triage/30-policy-table.png)                   |
| :------------------------------------------------------------------------------------------------------------------------------------------------: |
| *`AlarmTriagePolicy`: one row per resource type here (CMM and CNCMachiningCenter)* — Image source: *Critical Manufacturing MES v12, local stack* |



| Column                                         | Used for                                                                      |
| ---------------------------------------------- | ----------------------------------------------------------------------------- |
| `ConfidenceThreshold`                          | Below it, the model is not trusted alone (0.6 for the CNC, 0.7 for the CMM)   |
| `DedupWindowMin`                               | A repeat of the same resource and alarm code inside the window is a duplicate |
| `RaiseActions`                                 | The alarm actions the policy reacts to (`Set`)                                |
| `EquipmentSeverityMap`                         | How this equipment's own severities map to the five levels                    |
| `DownReason`, `DownState`, `HoldReason`        | `UDT/Alarm triage`, Unscheduled Down, `AlarmTriageCriticalHold`               |
| `Protocol`, `MaintenanceActivity`              | `AlarmTriageCriticalInvestigation`, `AlarmTriageInspection`                   |
| `NotifyCritical`, `NotifyHigh`, `NotifyMedium` | The roles that get each notification                                          |


A process engineer changes the threshold or the notified role in the smart table. The workflow version does not change. This is the same split as in the [agent posts](https://j-roque.com/posts/20261202-agentmemory/): Laya returns a severity, and the thresholds, reasons and roles are stored in an MES table that a person can read and approve.

## Feature 3: A Custom Task That Calls a Custom Service

Laya has to be called from inside the workflow. There are two ways to do it.

The quick and dirty way is a code task that builds the request and posts it with `fetch`. The way we chose is a custom service plus a custom task. The service holds the request, the endpoint, the timeout and the parsing in C#, where it has unit tests. The task only maps its inputs to the service call and the service response to its outputs. I wrote about the trade-off in [the code task to custom task post](https://j-roque.com/posts/20260702-codetasktocustomtask/). Here it matters more than usual, because the Laya URL is a configuration entry (`/MESProject/AlarmTriage/LayaUrl/`) and the request is something a reviewer should read in one file.

The service is `CustomAlarmTriageAskLaya`, a `POST` on `api/CMFLabs/CustomAlarmTriageAskLaya`. It builds the four questions and posts to `<LayaUrl>/v1/systemone`. It never throws, because a model that is down must not stop an alarm from being handled:

```cs
private string AskLaya(string request, out string error)
{
    error = "";
    try
    {
        string url = (ReadConfig(CMFLabsConstants.AlarmTriageLayaUrlConfig) as string)?.Trim();
        if (string.IsNullOrWhiteSpace(url))
        {
            error = "missing config " + CMFLabsConstants.AlarmTriageLayaUrlConfig;
            return "";
        }
        // ...
        using (CancellationTokenSource timeout = new CancellationTokenSource(timeoutMs))
        using (StringContent content = new StringContent(request, Encoding.UTF8, "application/json"))
        using (HttpResponseMessage reply = _layaClient.PostAsync(url.TrimEnd('/') + "/v1/systemone", content, timeout.Token).GetAwaiter().GetResult())
        {
            string body = reply.Content.ReadAsStringAsync(timeout.Token).GetAwaiter().GetResult();
            if (!reply.IsSuccessStatusCode)
            {
                error = "http " + (int)reply.StatusCode;
                return "";
            }
            return body;
        }
    }
    catch (OperationCanceledException) { error = "timeout"; }
    catch (HttpRequestException ex) { error = ex.Message.ToLowerInvariant(); }
    catch (Exception ex) { error = ex.GetType().Name + ": " + ex.Message; }   // never throw: the workflow takes the laya-unavailable path
    return "";
}
```

The task is a custom `Alarm Triage Ask Laya` task in its own task library. A custom service has no generated LBO, so the task puts the route and the type on a `BaseInput`, the same way the stock Execute Service Call task does:

```ts
const input: any = new System.LBOS.Cmf.Foundation.BusinessOrchestration.BaseInput();
input["$type"] = ASK_LAYA_SERVICE.type;
input["constructor"] = { _CMFInternal_HTTPMethod: ASK_LAYA_SERVICE.httpMethod, _CMFInternal_URLSuffix: ASK_LAYA_SERVICE.urlSuffix };
for (const name of Object.keys(SERVICE_FIELDS)) {
    if (this[name] != null) {
        input[SERVICE_FIELDS[name]] = this[name];
    }
}
const output: any = await this.executeSystemCall(input, { /* retries */ });
this.layaSeverity.emit(output.LayaSeverity ?? "");
this.layaConfidence.emit(Number(output.LayaConfidence ?? 0));
this.layaProbabilities.emit(output.LayaProbabilities ?? "");
this.layaError.emit(output.LayaError ?? "");
this.layaElapsedMs.emit(Number(output.LayaElapsedMs ?? 0));
this.success.emit(true);
```

When Laya is unreachable, the task sets `layaError` and still ends on `success`. Only a failed MES call ends on `error`, so the workflow reaches the decision step even when Laya is down.

## Feature 4: The Main Workflow

The main workflow `AlarmTriage` starts from the `ResourceAlarm` event and does the same steps for every alarm. It reads the alarm and its policy, drops duplicates, reads the work in process on the resource, and calls the custom task.


| ![Main AlarmTriage workflow in the Workflow Designer](https://image.j-roque.com/posts/20261214-laya-alarm-triage/11-workflow-main.png)                                                                                                                                                                                                                          |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *The whole main workflow, as a map. Color says what a task does: blue reads the MES, purple asks Laya, teal decides, green records the decision, and red, orange, yellow and light blue are the severity calls. The colored notes on top name each stage. The two close-ups below are readable* — Image source: *Critical Manufacturing MES v12, local stack* |


| ![Trigger, filter, dedupe, work in process and the Laya task](https://image.j-roque.com/posts/20261214-laya-alarm-triage/11a-workflow-filter-laya.png)                                                                                                               |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Left half: the ResourceAlarm trigger, the policy filter, the dedupe, the work-in-process read and the custom Laya task (purple). Filtered and duplicate alarms drop to the small tasks at the bottom* — Image source: *Critical Manufacturing MES v12, local stack* |


The purple task on the right of the close-up is the custom one. Its title is the service route, `POST api/CMFLabs/CustomAlarmTriageAskLaya`, and its outputs are the Laya severity, confidence, probabilities, consequence, response time, nature, error and elapsed time.

The dedupe step is a few lines of code. The first alarm for a resource and alarm code is stored with an expiration of the policy's window. A repeat while the entry is alive goes straight to the decision as a Journal entry, and Laya is not asked:

```ts
const key = `AlarmTriage|${ctx.dedupeKey}`;
let seen: any = null;
try {
    seen = await this.framework.dataStore.retrieve(key, null);
} catch (error: any) {
    // 12.0 engine: retrieving an expired entry deletes it and rejects instead of returning the default
    this.framework.logger.info(`Dedupe entry '${key}' not usable (${error?.message ?? error}): not a duplicate`);
}
if (seen != null) {
    return { duplicate: { ...ctx, isDuplicate: true } };
}
const windowMs = Math.max(0, Number(ctx.policy?.dedupWindowMin) || 0) * 60000;
await this.framework.dataStore.store(key, new Date().toISOString(), "Persistent" as any, { validUntil: Date.now() + windowMs });
return { fresh: { ...ctx, isDuplicate: false } };
```

The workflow is wide, so here is a pan across it at normal zoom. The twelve inputs of the Laya task line up with the outputs that feed them, so those links are straight, and links that skip a column arc above the tasks:


| ![Pan across the main workflow](https://image.j-roque.com/posts/20261214-laya-alarm-triage/12-workflow-pan.gif)                                          |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *From the trigger to the severity calls and the three Job Ends (success, filtered, error)* — Image source: *Critical Manufacturing MES v12, local stack* |


## Feature 5: The Decision Rule

After Laya answers, a code task, `decideSeverity`, makes the decision. The rule is short on purpose.


| Situation                                                  | Final severity                                           | `DecisionReason`           |
| ---------------------------------------------------------- | -------------------------------------------------------- | -------------------------- |
| Repeat inside the dedupe window                            | Journal                                                  | `duplicate`                |
| Laya answered, confidence at or above the policy threshold | Laya's severity                                          | `laya`                     |
| Laya answered, confidence below the threshold              | The higher of Laya's and the equipment's mapped severity | `low-confidence-escalated` |
| Laya unreachable or unusable                               | The equipment's mapped severity                          | `laya-unavailable`         |


The equipment's own severity is mapped through the policy (`critical` and `fatal` to Critical, `alarm` and `error` to High, `warning` to Medium, `info` to Low, anything else to Medium). In code:

```ts
const mapped = severityMap[String(alarm.severity ?? "").trim().toLowerCase()];
const equipmentLevel = levels.indexOf(mapped) >= 0 ? levels.indexOf(mapped) : levels.indexOf("Medium");

const laya = ctx.isDuplicate === true ? null : this.readLaya(inputs);
if (laya == null) {
    finalLevel = 0;
    reason = "duplicate";
} else if (laya.level != null) {
    layaLevel = laya.level;
    if (laya.confidence < Number(policy.confidenceThreshold)) {
        finalLevel = Math.max(layaLevel, equipmentLevel);
        reason = "low-confidence-escalated";
    } else {
        finalLevel = layaLevel;
        reason = "laya";
    }
} else {
    finalLevel = equipmentLevel;
    reason = "laya-unavailable";
}
```

When the model is unsure, it can raise a severity and it cannot lower one. A wrong escalation costs a notification and a look at the machine, and a wrong downgrade of a bearing failure can leave the spindle running until it is damaged. This is the "accept when confident, escalate when unsure" rule from the JEV-as-a-Judge paper, with the escalation direction fixed by what each error costs on a plant floor.

## Feature 6: One Subworkflow per Action

The workflow switches on the final severity and calls one `SEV_` subworkflow. These only pick the actions to run. You can read the policy from them.


| ![Decide, record, switch and severity calls](https://image.j-roque.com/posts/20261214-laya-alarm-triage/11b-workflow-decide-act.png)                                                                                                                          |
| :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Right half: `decideSeverity` (teal), the `AlarmTriageDecision` post (green), the switch on the final severity, one call per severity colored like it, and the Job Ends for success and error* — Image source: *Critical Manufacturing MES v12, local stack* |


| ![The 11 workflows of the controller](https://image.j-roque.com/posts/20261214-laya-alarm-triage/13-workflows-list.png)                                                                                                                                                                          |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Eleven workflows, nested by caller and colored by severity: the actions only `SEV_Critical` uses sit under it, `ACT_RequestMaintenance` under `SEV_High`, and the shared `ACT_Notify` and `ACT_Logbook` under the main workflow* — Image source: *Critical Manufacturing MES v12, local stack* |



| Severity workflow | Calls, in order                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------- |
| `SEV_Critical`    | `ACT_ResourceDown`, `ACT_HoldMaterials`, `ACT_OpenProtocol`, `ACT_Notify`, `ACT_Logbook` |
| `SEV_High`        | `ACT_RequestMaintenance`, `ACT_Notify`, `ACT_Logbook`                                    |
| `SEV_Medium`      | `ACT_Notify`, `ACT_Logbook`                                                              |
| `SEV_Low`         | `ACT_Logbook`                                                                            |



| ![SEV_Critical calling the action subworkflows](https://image.j-roque.com/posts/20261214-laya-alarm-triage/14-sev-critical.png)                                                                                                                                                                                |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *The start of `SEV_Critical`: each call runs on the previous call's success or error, so a failed action never stops the next. The arcs on top hand every call the start's triage. The chain goes on to `ACT_Notify`, `ACT_Logbook` and the end* — Image source: *Critical Manufacturing MES v12, local stack* |


Each `ACT_` subworkflow does one MES operation, and each one is idempotent. `ACT_RequestMaintenance`, for example, asks the MES which maintenance activities are requestable on the resource, and skips when the policy's activity is not offered, which is the case when an order is already open. It never throws, so a failed action does not stop the ones after it:

```ts
const get = new Mm.GetRequestableMaintenanceActivitiesForEntityInput();
get.Entity = entity;
get.IsToIncludeSubEntities = false;
const map: any = (await this.framework.system.call(get) as any).MaintenancePlanInstanceActivities;
// ...
if (activity == null) {
    action = { Action: "RequestMaintenance", Status: "Skipped", Entity: "",
        Message: `${activityName} is not requestable on ${resource.name} (an order is already open, or no plan instance offers it)` };
} else {
    // RequestMaintenanceActivityOrders with the policy activity; Status "Done", Entity = the order
}
```

The shape of an action subworkflow is the same everywhere: a code task, a task that posts an `AlarmTriageAction` event, and an end.


| ![ACT_ResourceDown subworkflow](https://image.j-roque.com/posts/20261214-laya-alarm-triage/15-act-resourcedown.png)                                                  |
| :------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *`ACT_ResourceDown`: code task, post the `AlarmTriageAction` event, end. A failed post is only logged* — Image source: *Critical Manufacturing MES v12, local stack* |


## Feature 7: Every Decision and Every Action Is an Event

Before any action runs, the workflow posts an `AlarmTriageDecision` event to the Data Platform. Each action then posts an `AlarmTriageAction` event with a status of `Done`, `Skipped` or `Failed`. Both are custom IoT event definitions.


| ![AlarmTriageDecision IoT event definition](https://image.j-roque.com/posts/20261214-laya-alarm-triage/31-decision-event-schema.png)                                                                                |
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *`AlarmTriageDecision`: the equipment severity, Laya's severity, confidence, probabilities, final severity, reason, planned actions and elapsed time* — Image source: *Critical Manufacturing MES v12, local stack* |


With both events in the Data Platform, a query can show which alarms the model escalated last month and whether it was right, because the model's answer, the equipment's severity, the final severity and the reason are in one row per alarm.

## Running It Live

We posted two alarms on `LAYA-CNC-01` as `ResourceAlarm` events through the Data Platform. The first is a spindle alarm, `SP-VIB-900`, that the equipment reports as Critical.


| ![Live Critical alarm: resource flips from Standby to Unscheduled Down](https://image.j-roque.com/posts/20261214-laya-alarm-triage/20-live-critical.gif)                                |
| :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *The alarm is posted; the resource page flips from Standby to Unscheduled Down (UDT/Alarm triage) about 18 seconds later* — Image source: *Critical Manufacturing MES v12, local stack* |


The decision event for that alarm:

```json
{
  "EquipmentSeverity": "Critical",
  "LayaSeverity": "High",
  "LayaConfidence": 0.3264,
  "LayaProbabilities": "{\"Journal\":0.0082,\"Low\":0.1834,\"Medium\":0.2455,\"High\":0.3914,\"Critical\":0.1716}",
  "Consequence": "equipment",
  "ResponseTime": "none",
  "Nature": "genuine",
  "FinalSeverity": "Critical",
  "DecisionReason": "low-confidence-escalated",
  "PlannedActions": "ResourceDown, HoldMaterials, OpenProtocol, Notify, Logbook",
  "LayaElapsedMs": 4523
}
```

Laya's most probable level is High, with 0.39. The confidence is 0.33, under the CNC threshold of 0.6, so the rule takes the higher of High and the equipment's Critical. The final severity is Critical. Laya was not sure, so the alarm stays at the severity the equipment reported.

Five actions ran, and each one posted its event with status `Done`:


| Action          | Entity                                       | Message                                             |
| --------------- | -------------------------------------------- | --------------------------------------------------- |
| `ResourceDown`  | `LAYA-CNC-01`                                | `Standby -> Unscheduled Down (UDT/Alarm triage)`    |
| `HoldMaterials` | `BLOG-282-102642`                            | `on hold with AlarmTriageCriticalHold`              |
| `OpenProtocol`  | `AlarmTriageCriticalInvestigation-000000034` | `opened for LAYA-CNC-01`                            |
| `Notify`        | `LAYA-ProductionManagers`                    | `Notification 226 for role LAYA-ProductionManagers` |
| `Logbook`       | shift logbook entry                          | `Entry in LAYA-Machining_20261214_LAYA-Morning`     |


The resource after the actions:


| ![LAYA-CNC-01 in Unscheduled Down](https://image.j-roque.com/posts/20261214-laya-alarm-triage/21-resource-down.png)          |
| :----------------------------------------------------------------------------------------------------------------------------: |
| *`LAYA-CNC-01`: Unscheduled Down with reason UDT/Alarm triage* — Image source: *Critical Manufacturing MES v12, local stack* |


The material that was in process on it, on hold with the policy's hold reason:


| ![Material BLOG-282-102642 on hold](https://image.j-roque.com/posts/20261214-laya-alarm-triage/22-material-hold.png)           |
| :------------------------------------------------------------------------------------------------------------------------------: |
| *Material `BLOG-282-102642` held with `AlarmTriageCriticalHold`* — Image source: *Critical Manufacturing MES v12, local stack* |


The protocol instance, with the decision in its description and the resource related to it:


| ![Protocol instance AlarmTriageCriticalInvestigation-000000034](https://image.j-roque.com/posts/20261214-laya-alarm-triage/23-protocol.png)   |
| :---------------------------------------------------------------------------------------------------------------------------------------------: |
| *`AlarmTriageCriticalInvestigation-000000034`, open in the Investigation state* — Image source: *Critical Manufacturing MES v12, local stack* |


The notifications. The Critical alarm reached the Critical role, and the High alarm that comes next reached the maintenance role:


| ![Notifications to roles](https://image.j-roque.com/posts/20261214-laya-alarm-triage/24-notifications.png)                                                           |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Notifications for the Critical and High alarms, with severity, resource and the decision in the text* — Image source: *Critical Manufacturing MES v12, local stack* |


And the shift logbook entry, which holds the whole decision in a sentence a supervisor can read at the next handover:


| ![Shift logbook entry for the Critical alarm](https://image.j-roque.com/posts/20261214-laya-alarm-triage/25-logbook.png)                                                                                                |
| :-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
| *Logbook entry: equipment severity, final severity and reason, Laya's severity and confidence, consequence, response time, nature, and the actions taken* — Image source: *Critical Manufacturing MES v12, local stack* |


All five effects in sequence:


| ![The Critical alarm's effects, one after the other](https://image.j-roque.com/posts/20261214-laya-alarm-triage/27-critical-effects.gif) |
| :----------------------------------------------------------------------------------------------------------------------------------------: |
| *Down, hold, protocol, notification and logbook, from one alarm* — Image source: *Critical Manufacturing MES v12, local stack*           |


### The Warning That Laya Raised

The second alarm, `CL-PRS-210`, comes in as a Warning. The policy maps Warning to Medium, which would mean a notification and a logbook entry. Laya returns High:

```json
{
  "EquipmentSeverity": "Warning",
  "LayaSeverity": "High",
  "LayaConfidence": 0.2879,
  "FinalSeverity": "High",
  "DecisionReason": "low-confidence-escalated",
  "PlannedActions": "RequestMaintenance, Notify, Logbook",
  "LayaElapsedMs": 3512
}
```

Laya's High (0.40 against 0.32 for Medium) is above the equipment's mapped Medium, and the confidence is again below the threshold, so the higher level wins. Here the model raised the alarm above what the equipment said. On the first alarm the model said High and the rule kept Critical. Both outcomes come from the same rule, and the decision event records the equipment, Laya and final severities, so you can see which one was used.

The High branch requested a maintenance activity order, `AlarmTriageInspection`, on the resource:


| ![Maintenance activity order 72](https://image.j-roque.com/posts/20261214-laya-alarm-triage/26-maintenance-order.png)      |
| :--------------------------------------------------------------------------------------------------------------------------: |
| *Maintenance activity order 72, requested by the High alarm* — Image source: *Critical Manufacturing MES v12, local stack* |


The order is documented in the [maintenance activity order page](https://help.criticalmanufacturing.com/userguide/business-data/maintenance-activity-order/). A second request while that order is open ends as `Skipped`, and a repeat of the same alarm inside the dedupe window ends as a Journal entry.

## Did Fine-Tuning Help?

Two alarms are not a test. In the live run above Laya's confidence was 0.15 and 0.29, under the 0.60 threshold both times, so the rule escalated both and Laya's own answer never decided anything. The stock model knows nothing about our alarms or our machine states. Laya is small enough to fine-tune, so we did, and measured whether it helped.

### What We Trained On

There is no labelled alarm history for a demo plant, so the training set is synthetic: 56,000 alarms across four domains (SMT electronics, semiconductors, medical devices and industrial equipment), written from catalogues by domain-expert agents and labelled with the four questions the workflow asks. The split is by alarm family, so every alarm in the test set is from a family the model never saw. One rented RTX 4090 trained it in 102 minutes, for about $1.50 of compute.

### How Much It Helped

The same questions, before and after, on alarm families the model never saw. The *Plant* row is the subset in our own demo plant's naming (CNC and CMM machines).

| Test set | Severity right | All four answers right | Severity off by more than one level |
| --- | --- | --- | --- |
| General (5,235 alarms) | 22% → **68%** | 0% → **49%** | 28% → **5%** |
| Plant (642 alarms) | 13% → **49%** | 0% → **37%** | 29% → **2%** |

- **Severity** went from about one in five to about two in three on general alarms, and from one in eight to one in two on our plant.
- **Critical alarms called Medium or lower** went from 87 to 0 on the plant set. On the general set it is still 106 of 687, which is too many to run unattended.
- **Most remaining misses are one level off**, mainly Medium against Low, and on the plant rows the model leans low.
- Inference stays at about 14 ms per alarm.

### The Catch: Confidence

Accuracy rose, but confidence did not follow. After fine-tuning, the model reports a mean confidence of 0.99 while being right about 71% of the time. Our workflow decides what to trust by looking at confidence, so this matters more than the accuracy gain. Recalibrating on held-out data brought the calibration error from 0.23 down to 0.05, but the HTTP server applies only part of that correction, and even above the fitted cut-off about one severity answer in five was still wrong. Confidence works as a filter for the choice questions (0.9% error when accepted), not for severity.

### The Use Case Again

The product serves Laya through Ollama, and there is no documented way to load a fine-tuned checkpoint into it. So for this run the `core-ollama` container was replaced by Laya's own server, `laya-serve`, under the same name and port. The task, the service, the policy and the workflows did not change. Base Laya ran behind the same server for a fair comparison, which is why its numbers differ a little from the Ollama run earlier (0.21 against 0.29 confidence on the Warning).

The same two alarms, the same stack, the same reset in between. Both carry the same description, the spindle bearing at 92 °C against an 85 °C limit, and only the code and the equipment severity differ:

| Alarm | Equipment | Base Laya | Fine-tuned Laya |
| --- | --- | --- | --- |
| `SP-VIB-900` | Critical | High (0.40), confidence 0.154, escalated to **Critical** | High (0.27), confidence 0.025, escalated to **Critical** |
| `CL-PRS-210` | Warning | High (0.41), confidence 0.211, escalated to **High** | Low (0.91), confidence 0.737, accepted as **Low** |

On the Critical alarm the fine-tuned model was unsure (confidence 0.025, nearly flat probabilities), and the rule kept the equipment's Critical. That is the behaviour we want from an unsure model.

On the Warning alarm confidence rose from 0.21 to 0.74, and the rule trusted it. The base model's High raised a maintenance request. The fine-tuned model's Low wrote a logbook entry and nothing else. In our reading a bearing seven degrees over its limit and rising three degrees a minute needs attention within the shift, so this Low is an under-triage, and the policy's threshold on `confidence` could not catch it. We sent the same request four times with the equipment severity and machine state changed, and the answer was Low every time. What moved was only how sure the model was (0.50 to 0.91).

### The Verdict

Fine-tuning helped a lot on accuracy: severity from 22% to 68% on unseen alarms, from 13% to 49% on our plant, and no more Critical plant alarms called Medium or lower. It did not yet help the workflow's confidence gate. Confidence fell where the model was unsure, which is right, and rose where it was sure, including one answer we would not accept. To use it:

- **Keep the equipment's severity as a floor.** The model may raise a severity on its own, but lowering one takes a person.
- **Gate on `answer_confidence` with the fitted cut-offs, not on `confidence`.**
- **Get real labels.** The model learned the generator's rules, not our plant. A few hundred real alarms labelled by the people who handled them are the test that decides.

The model, the data and the training took a day. The decision about how far to trust it took the rest of this section.

## How It Was Built

The delivery of this story ran through the agentic pipeline from [the Orca post](https://j-roque.com/posts/20261116-orca-agentic-mes/) and [the agentic framework](https://j-roque.com/posts/20261118-agenticframework/): a refined brief, specialist agents for the data, IoT and Business slices, and a review before the pull request. The human decisions were few and went where a person has to decide: a custom task with a service behind it instead of a code task, and the policy in a smart table. The [human-in-the-loop post](https://j-roque.com/posts/20261125-humanintheloop/) covers the part where a person stays in the loop. In this workflow no person confirms the actions, and the `AlarmTriageDecision` and `AlarmTriageAction` events record what was decided and done.

## Final Thoughts

A System One model suits a decision with a fixed set of answers, a latency budget in seconds, and an answer that has to be compared with a threshold. The MES supplies everything around the model: the policy, the dedupe, the actions, the audit.

Fine-tuning makes the model better and makes the policy matter more. A small decision model learns a plant's rules in under two hours for a couple of dollars, but its confidence needs recalibrating, and a confident answer can still be a wrong one. The rule that never lowers a severity when the model is unsure held in both runs. It did not catch a model that was sure and wrong.

Laya's confidence was low on both alarms, and the rule still produced a sensible severity for each without any tuning. Calibrating the threshold on real alarm history is the next step.