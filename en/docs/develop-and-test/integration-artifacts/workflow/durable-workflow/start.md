---
sidebar_position: 2
title: "Start a Workflow"
description: Launch a durable workflow run from a service or an automation with the Run Workflow step, keep its ID, and read the result when it finishes.
keywords: [wso2 integrator, durable workflow, start workflow, run workflow, workflow id, workflow result, entry point]
slug: /develop-and-test/integration-artifacts/workflow/durable-workflow/start
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Start a Workflow

A workflow does not start itself. Something has to launch it. It can be any type of trigger: a service resource that receives a request, an automation that runs on a schedule, a file handler that runs when a file arrives, or an operator starting one by hand. Whatever the trigger, starting a run returns a **workflow ID**, and that ID is the handle to the run from then on.

<ThemedImage
    alt="A POST resource that starts a workflow: a Run Workflow step capturing workflowId, with a link across to the orderWorkflow it starts, followed by a Return of that same workflowId"
    sources={{
        light: useBaseUrl('/img/workflows/develop/start-workflow/run-workflow-light.png'),
        dark: useBaseUrl('/img/workflows/develop/start-workflow/run-workflow-dark.png'),
    }}
/>

## Start one from an integration

1. In the trigger artifact flow design, click **+**.
2. In the node panel, under **Workflow**, click **Run Workflow**. The form opens.

   <ThemedImage
       alt="The node panel with Run Workflow, Run with ID, and Send Data Event under the Workflow group"
       sources={{
           light: useBaseUrl('/img/workflows/develop/start-workflow/run-workflow-node.png'),
           dark: useBaseUrl('/img/workflows/develop/start-workflow/run-workflow-node.png'),
       }}
   />

3. Fill in the form:

   | Field | Required | Description |
   |---|---|---|
   | **Workflow** | Yes | The workflow to start. When the project has only one workflow, it is already selected. |
   | **Input** | Yes | The data the workflow starts with. It must match the workflow's [input type](create.md). Pick the request payload from **Inputs** in the value helper. |
   | **Workflow ID Variable Name** | Yes | The variable that receives the ID of the started run. |

4. Click **Save**.

<ThemedImage
    alt="Adding a Run Workflow step that starts shipmentWorkflow with the request payload"
    sources={{
        light: useBaseUrl('/img/workflows/develop/start-workflow/add-run-workflow.gif'),
        dark: useBaseUrl('/img/workflows/develop/start-workflow/add-run-workflow.gif'),
    }}
/>

The step is drawn with an arrow across to the workflow it starts, so an entry point shows at a glance which process it kicks off. Click that marker to open the workflow itself.

## Start a run under your own ID

**Run Workflow** gives each run a new, generated ID. To start the run under an ID you choose instead, such as the order number, use **Run with ID**. The ID then doubles as the key that ties the run to your own record, and a retried request can be told to join the run it already started rather than start a second one.

1. In the trigger artifact flow design, click **+**.
2. In the node panel, under **Workflow**, click **Run with ID**.
3. Fill in the form:

   | Field | Required | Description |
   |---|---|---|
   | **Workflow** | Yes | The workflow to start. When the project has only one workflow, it is already selected. |
   | **Instance ID** | Yes | The ID to start the run under. It must not be blank, be longer than 255 bytes, or start with `humantask-`, `reviewactivity-`, `childwf-`, or `childagent-`. |
   | **Input** | Yes | The data the workflow starts with, as for **Run Workflow**. |
   | **If Running** | No | What happens when a run with this ID is still running. **FAIL** (the default) refuses the start with an error. **USE_EXISTING** returns the running run's ID and leaves that run as it is; the new input is not delivered. |
   | **If Closed** | No | What happens when a run with this ID has already finished. **ALLOW_DUPLICATE** (the default) starts a new run. **ALLOW_DUPLICATE_FAILED_ONLY** starts one only if the earlier run failed, was cancelled, was terminated, or timed out. **REJECT_DUPLICATE** refuses the start while the engine still keeps the finished run. |
   | **Workflow ID Variable Name** | Yes | The variable that receives the ID, the same one you passed in. |

   **If Running** and **If Closed** are under **Advanced Configurations**.

   <ThemedImage
       alt="The Run with ID form starting shipmentWorkflow under the instance ID shipment-1001 with the request payload"
       sources={{
           light: useBaseUrl('/img/workflows/develop/start-workflow/run-with-id-form.png'),
           dark: useBaseUrl('/img/workflows/develop/start-workflow/run-with-id-form.png'),
       }}
   />

4. Click **Save**.

:::note
**REJECT_DUPLICATE** only holds while the engine retains the finished run, which is a limited time. It is not a lasting guard against handling the same business key twice; keep that check in your own data.
:::

## Starting returns immediately

**Run Workflow** starts the run and returns its ID straight away. It does not wait for the workflow to finish, and that is the point: a durable workflow may sit on a [human task](await-human-task.md) or a [data event](data-events.md) for days, and no caller should be held open for that.

So hand the ID back to whoever will need it:

- Return it in the response, so the caller can ask about the run later.
- Store it against your own record, such as the order row, so the process can be traced from your data.
- Include it in the callback URL you give a partner system, so the value they post [comes back to the right run](data-events.md).

## Other ways to start a run

| Route | Use it for                                                                             |
|---|----------------------------------------------------------------------------------------|
| [Integration Control Plane](../../../../icp/manage-workflows/start-a-workflow.md) | Starting a run by hand from a generated form, for testing, onboarding, and operations. |
| [Management API](management-api.md) | `POST /workflows` for custom portals and automation of your own. |

## Next steps

- [Await data events](data-events.md) — deliver data into a run using the ID you kept.
- [Workflow executions](../../../../icp/manage-workflows/workflow-executions.md) — follow a started run through its timeline and execution graph.
- [Build an order processing workflow](../../../../get-started/quickstarts/build-order-processing.md) — a service resource that starts a workflow, end to end.
