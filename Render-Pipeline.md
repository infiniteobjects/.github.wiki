## Overview
![Render Pipeline Diagram](../img/render-pipeline.jpg)
[View diagram on Figma](https://www.figma.com/file/LP5anxXZkKefdsUKzuEhRg/Render-Pipeline)

### Cloud Scheduler
Runs on x schedule. It checks for these these thing:
1. Failed renders
2. Stalled renders
3. New orders
4. Is there a fourth type?

### Related libraries
What they do, and where they're defined
https://github.com/infiniteobjects/stack/tree/main/libraries
  - stack/libraries/render-worker
  - stack/libraries/render-video*

- Lots of info in repo readme
  - https://github.com/infiniteobjects/render-pipeline
  - Copy this into wiki page? Is it still up to date?