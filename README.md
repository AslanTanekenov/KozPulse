# KözPulse

**Kazakh and Russian audio description for live theatre**  
Aslan Tanekenov · Almaty, Kazakhstan · Research pilot v0.1 · 18 December 2026

A girl takes a phone from a table. Later, a man runs his hand over the empty spot. What should a blind audience member hear in the two seconds available at the end of the scene?

| Language | Initial short cue | Revision after human review |
| --- | --- | --- |
| Kazakh | Ер адам үстелді сипалайды. | Ер адам телефонды іздейді. |
| Russian | Мужчина ощупывает стол. | Мужчина ищет телефон. |
| English gloss | The man feels the table. | The man looks for the phone. |

The first cue describes the gesture. The revision connects it to the missing phone. The scene creator confirmed that connection. Whether listeners find the revision clearer remains an open question.

[Read the one-page report (PDF)](KozPulse_EXP_001.pdf) · [Inspect the full experiment](Experimental_Results.md)

## Why theatre?

I interviewed 12 blind and low-vision people in Kazakhstan. They described a practical difference between watching a video at home and attending a play. A friend can pause a video to explain an action. In a theatre, the performance continues and whispered explanations can obscure the next line.

KözPulse explores how to deliver short descriptions through a listener’s headphones, with Kazakh as a priority language and Russian as a parallel test language. The interviews informed the choice of setting. They were separate from prototype testing.

## What exists today

I staged a 32.73-second scene and reviewed AI-generated descriptions against the intended action. ChatGPT assisted with visual analysis, bilingual drafting and documentation. FFmpeg identified quiet intervals in the recording. I flagged a missing narrative link in the closing cue.

This repository documents an offline experiment. Live capture, speech synthesis, headphone delivery and listener evaluation are planned. There is no runnable application in this release.

## Explore the work

- [Experimental results](Experimental_Results.md) includes the initial bilingual script, timing evidence, failure analysis and a repeatable test design.
- [System instructions](System_Instructions.md) provides a reusable prompt and a separate experimental rule for tracking objects across time.
- [Roadmap](Roadmap.md) outlines listener involvement, technical milestones and release criteria.

## Privacy and participation

The recording and individual interview responses are private. The written scene can be restaged with consenting participants. For public feedback, please refer to the cue number and language and avoid posting personal details or recordings.
