# EXP-001 | The missing phone

[Overview](README.md) · [One-page report](KozPulse_EXP_001.pdf) · [Next test](System_Instructions.md)

**18 December 2026 · Almaty · One staged recording · Offline review**

## Question

Can a short cue preserve a connection between two actions separated by several seconds without covering speech?

## Material and method

The recording lasts 32.73 seconds at 30 frames per second, with a 576 × 768 image and an audio track. ChatGPT assisted with reviewing sampled frames and drafting descriptions. Kazakh was drafted first, followed by a shortened bilingual version. The languages were developed in the same conversation, so these outputs do not measure comparative language performance.

The scene creator then checked the sequence and recalled the dialogue. The man says he feels tired after waking early. The girl does not speak. The dialogue provides no explanation for the missing phone.

## Initial bilingual draft before creator feedback

Times are proposed cue starts in seconds from the beginning of the clip. They are not measured playback times.

| Cue | Start (s) | Kazakh | Russian |
| --- | ---: | --- | --- |
| 1 | 0.00 | Ер адам кітап оқып отыр. | Мужчина читает книгу. |
| 2 | 4.60 | Үстелде телефон жатыр. | На столе лежит телефон. |
| 3 | 13.31 | Қыз үстелдің жанында тұр. | Девушка стоит у стола. |
| 4 | 16.30 | Қыз үстелден телефонды алады. | Девушка берёт телефон со стола. |
| 5 | 20.50 | Қалтасына салады. | Кладёт в карман. |
| 6 | 25.00 | Қыз кетіп барады. | Девушка уходит. |
| 7 | 30.71 | Ер адам үстелді сипалайды. | Мужчина ощупывает стол. |

## What the reviewer changed

The creator confirmed that the girl took the phone and put it in her pocket. Cue 7 captured the man's hand movement but omitted the discovery that the phone was missing. The creator confirmed he was looking for it.

| Revised cue 7 | Proposed narration |
| --- | --- |
| Kazakh | Ер адам телефонды іздейді. |
| Russian | Мужчина ищет телефон. |

The revision relies on the creator’s explanation. It does not demonstrate that a model independently inferred the connection. In an unfamiliar scene, the same gesture might have another explanation. A useful follow-up is to stage a second take in which the man wipes the table while the phone remains visible.

## Timing evidence

FFmpeg detected six quiet intervals longer than two seconds. Values below are rounded to hundredths of a second. Shorter gaps are omitted.

| Start (s) | End (s) | Duration (s) | Candidate cues |
| ---: | ---: | ---: | --- |
| 0.00 | 2.96 | 2.96 | 1 |
| 4.59 | 8.35 | 3.76 | 2 |
| 13.31 | 15.39 | 2.09 | 3 |
| 16.24 | 22.61 | 6.37 | 4 and 5 |
| 24.31 | 27.57 | 3.26 | 6 |
| 30.70 | 32.72 | 2.01 | 7 |

Durations use unrounded boundaries. The last interval ran from 30.702902 to 32.715465 seconds. Subtracting the rounded endpoints gives 2.02 seconds. At the proposed start of 30.71 seconds, about 2.01 seconds remain.

To repeat the quiet-interval check on an authorised local recording, replace input.mp4 with its filename.

```sh
ffmpeg -hide_banner -i input.mp4 -af "silencedetect=noise=-35dB:d=0.45" -f null -
```

A low signal level does not establish a speech-free interval. No narration was recorded or mixed. The private source recording is excluded, so the exact detections cannot be independently reproduced from this repository alone.

## Next evaluation

Run the [two prompt conditions](System_Instructions.md) on new clips. Keep raw outputs separate from edits. For a listener test, assign one version of the ending per participant and ask “What happened at the end?” before any follow-up. Record whether the listener mentions the missing phone without prompting, whether any dialogue was obscured and whether the wording sounded natural. Report results separately by language and version.

The 12 needs-assessment interviews preceded this test. No listener outcomes, model accuracy rate or live latency figures are available.
