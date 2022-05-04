## System Design

<img width="659" alt="system" src="https://user-images.githubusercontent.com/2084868/166718614-2ceb070a-612a-42a3-9445-c8d1aae35887.png">

The render pipeline uses several managed services to implement an _asynchronous stateful jobs pattern_, a variation of Google's [long-running-operation API contract](https://github.com/googleapis/googleapis/tree/master/google/longrunning).

Some benefits of this approach are:

- The `Caller` does not need to wait for the work to be complete.
- The distributed nature of the system allows for adding resources without downtime.
- A centralized entry point (`API`) reduces the need for complex authentication schemas.
- `Workers` are language agnostic.
- `Workers` can run on the cloud or locally on specialized machines.


### Job Definition

<!-- Taken from `./TBA` -->

```ts
type JobType = 'test' | 'web-optimize' | 'flash-render' | 'asset-render'

enum JobState {
  Created,
  Running,
  Completed,
  Failed,
}

interface Job {
  id: string
  type: JobType
  createdTime: Date
  doneTime: Date
  done: boolean
  result: string
  state: JobState
  task: { [x: string]: any; webhook: string | null } // Placeholder, Omitted on response
  // Maybe add more metadata like ip ,
}
```

## Implentation Details

<img width="827" alt="architecture" src="https://user-images.githubusercontent.com/2084868/166719401-f654eb49-2544-4b2a-a160-aada777a8495.png">


## Render Type: `asset-render`

![Render Pipeline Diagram](img/render-pipeline.jpg)

[View diagram on Figma](https://www.figma.com/file/LP5anxXZkKefdsUKzuEhRg/Render-Pipeline)

### Cloud Functions
They are triggered by webhooks or `Cloud Scheduler`

#### Webhook Triggers

- Shopify: `order/new`

#### Cloud Scheduler

- Failed renders: Every 3H
- Stalled renders: Every 4h
- New orders: Every 12H

Defined in infrastructure repo:
- https://github.com/infiniteobjects/infrastructue/blob/d8d20ebdb170bd5efb3d1c7316f840b6fcc56ea4/modules/render_pipeline/main.tf#L41

### Related libraries
What they do, and where they're defined
https://github.com/infiniteobjects/stack/tree/main/libraries
  - stack/libraries/render-worker
  - stack/libraries/render-video*
