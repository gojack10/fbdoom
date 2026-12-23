---
id: "ff3756c9-aaa3-41a7-912d-241c26577c87"
name: "SF2 shdr field offsets"
micro_summary: "shdr start/end/loop_start/loop_end are SAMPLE COUNTS (standard SF2 format), not byte offsets. Proved by WAV dump: byte-offset interpretation plays static; sample-count interpretation plays a beautiful string instrument. The previous \"byte offset fix\" (commit a70c063) was wrong and has been reverted."
status: "discarded"
see_also: []
scope: "shdr start/end/loop_start/loop_end are SAMPLE COUNTS (standard SF2 format), not byte offsets. Proved by WAV dump: byte-offset interpretation plays static; sample-count interpretation plays a beautiful string instrument. The previous \"byte offset fix\" (commit a70c063) was wrong and has been reverted."
discard_reason: "shdr start/end/loop_start/loop_end are SAMPLE COUNTS (standard SF2 format), not byte offsets. Proved by WAV dump: byte-offset interpretation = static; sample-count interpretation = beautiful string instrument. The previous \"byte offset fix\" (commit a70c063) was wrong and reverted in this session. Fixed in sf2_loader.c: off = smpl_off + start * 2, length_bytes = (end - start) * 2."
position: 1024
---
Corrected analysis: shdr start/end/loop_start/loop_end are SAMPLE COUNTS (standard SF2), not byte offsets. Proved by WAV dump comparison. The "byte offset fix" was wrong and was reverted.