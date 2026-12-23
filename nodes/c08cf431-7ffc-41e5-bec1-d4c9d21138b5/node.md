---
id: "c08cf431-7ffc-41e5-bec1-d4c9d21138b5"
name: "AudioFlinger standby timeout"
micro_summary: "Does audioflinger's output thread enter standby after a period of no writes? Standby Time mSec=3000. If mixer thread stops or AudioTrack is destroyed, standby triggers and PCM closes."
status: "discarded"
see_also: []
scope: "Does audioflinger's output thread enter standby after a period of no writes? Standby Time mSec=3000. If mixer thread stops or AudioTrack is destroyed, standby triggers and PCM closes."
discard_reason: "Incorrect hypothesis. Standby timeout (3000ms) is a symptom, not the root cause. The standby fires because the mixer writes slower than real-time (12ms sleep vs 11.6ms audio), causing the AudioTrack buffer to drain. Fix: calculate sleep from sample rate to match real-time. Standby timeout itself is fine — it prevents PCM from staying open when no app is using audio."
position: 2048
---
