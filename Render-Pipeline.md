## Overview
![Render Pipeline Diagram](img/render-pipeline.jpg)
[View diagram on Figma](https://www.figma.com/file/LP5anxXZkKefdsUKzuEhRg/Render-Pipeline)

### Cloud Scheduler
Runs on x schedule. It checks for these these thing:
1. Failed renders
2. Stalled renders
3. New orders
4. Is there a fourth type?

Defined in infrastructure repo:
- https://github.com/infiniteobjects/infrastructue/blob/d8d20ebdb170bd5efb3d1c7316f840b6fcc56ea4/modules/render_pipeline/main.tf#L41

### Related libraries
What they do, and where they're defined
https://github.com/infiniteobjects/stack/tree/main/libraries
  - stack/libraries/render-worker
  - stack/libraries/render-video*

- Lots of info in repo readme
  - https://github.com/infiniteobjects/render-pipeline
  - Copy this into wiki page? Is it still up to date?