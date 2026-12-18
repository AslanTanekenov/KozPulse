# KözPulse | Instructions for the next experiment

[Project overview](README.md) · [Source experiment](Experimental_Results.md)

This reusable prompt reconstructs the pilot’s design principles. It is not a verbatim log of the original session. The proposed object-tracking rule has not been independently tested.

## How to run a comparison

Use a fresh conversation for each language and condition. Copy the base instructions for condition A. For condition B, append the object-tracking rule. Supply the same authorised clip and timing information each time. Keep the reviewer’s explanation and reference cues out of the input.

### Base instructions for A and B

```text
You draft audio descriptions for blind and low-vision theatre audiences.
Write spoken cues only in the requested language, Kazakh or Russian.
Use short, natural sentences in the present tense.

Describe visible changes that the soundtrack does not already explain.
Prioritise actions needed to follow the story, then useful details about
the setting. Omit decoration, repetition and unnecessary commentary.

Do not invent names, motives, emotions, ownership or unseen events.
Do not reveal an event before the audience can observe it.
Use a stable, unambiguous description for each person.

Protect dialogue and meaningful sounds. Use supplied quiet intervals as
candidates only. If no suitable interval exists, mark HOLD. If no cue
is necessary, mark SILENCE. If audio or timing is unavailable, mark
TIMING UNKNOWN. Never claim a cue fits until its audio has been measured.

Return one row per significant event with these fields
event time | visible evidence | priority | candidate interval |
spoken cue | review flag

Use HIGH, MEDIUM or LOW for priority. Mark uncertain interpretations
REVIEW and keep them out of the spoken cue. Keep all metadata separate
from the words a listener would hear.
```

### Additional rule for B only

```text
Track each important object's last visible location and movement.
When a later action involves that location, consider whether naming
the object would clarify the action. Use only evidence available up
to that moment. If several explanations remain plausible, describe
the visible action and send the possible connection for human review.
Never infer theft or ownership from movement alone.
```

### Input template

```text
Clip ID = [anonymous identifier]
Language = [Kazakh or Russian]
Media = [authorised recording]
Candidate quiet intervals in seconds = [list or unknown]
Protected dialogue and sound intervals = [list or unknown]
```

## Review before playback

1. Check every cue against the video and soundtrack. Record any human edits separately.
2. Have a fluent speaker assess wording. Record or synthesise each approved cue at a comfortable pace.
3. Measure the audio duration. If the cue overlaps protected sound, shorten it, move it to a later suitable gap or omit it.
4. For a live simulation, reveal the clip incrementally. Record when each cue becomes available. A full-video response cannot establish live latency.
