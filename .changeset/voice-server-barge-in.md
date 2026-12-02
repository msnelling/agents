---
"agents": patch
---

Voice: `VoiceClient` takes `interruptDetection: "server"` to leave barge-in to the transcriber, so background noise no longer cuts the agent off, and the server sends `playback_interrupt` on every speech start, so speech also stops a reply whose audio is still playing after its pipeline finished.
