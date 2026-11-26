---
"@moonshot-ai/agent-core-v2": minor
---

Allow `AgentSwarm` execution and single-call batch enforcement when `KIMI_CODE_SWARM` is truthy without activating swarm mode or emitting swarm mode status transitions. Remove the swarm mode enter reminder and the `swarmReminderDelivered` replayable state while keeping legacy reminder history replayable.
