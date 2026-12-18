# KözPulse | Development roadmap

[Overview](README.md) · [Pilot findings](Experimental_Results.md) · [Prompt comparison](System_Instructions.md)

The first pilot identified a question for further testing. When does naming an object help a listener follow a scene, and when does it add an unsupported interpretation?

## 1. Define quality with listeners

Invite blind and low-vision Kazakh and Russian speakers and professional audio describers to review the evaluation questions. Agree on what makes a description useful, intrusive or misleading. Offer accessible consent materials and budget for participant compensation.

**Milestone** — A bilingual review form and agreed criteria for pausing or revising a test.

## 2. Test the proposed instructions

Record short scenes with consenting adults. Include a missing object, an unrelated gesture in the same location, a scene fully explained by dialogue and a scene with no usable pause. Prepare a human reference before generating any outputs.

Compare the base and extended prompts in fresh sessions. Record missed actions, unsupported inferences, premature descriptions and appropriate silence. Keep model output separate from human corrections.

**Milestone** — A results table with counts and denominators for each language, including unsuccessful examples.

## 3. Build an offline audio prototype

Generate or record spoken cues, measure their duration and mix them with the original soundtrack. Ask listeners to describe what happened in their own words. Collect feedback on clarity, pacing, naturalness and missed dialogue.

**Milestone** — A permission-cleared demonstration with an accessible transcript, cue timings and documented listener feedback.

## 4. Test live delivery in rehearsal

With venue approval, compare a fixed camera and a phone under the same lighting. Process incoming frames incrementally. Measure the delay from visible action to headphone playback, audio overlap and missed cues. Let the listener select language, change volume or mute commentary. Give a human operator a way to suppress uncertain cues.

**Milestone** — A rehearsal log showing typical and worst observed delays, playback failures, processing cost per minute and listener decisions about acceptable trade-offs.

## 5. Make the work reusable

Publish approved scripts, prompt versions, evaluation forms and a guide for running the test with another model. Agree on licensing and data governance with contributors before sharing recordings or datasets. Keep participant identities and private feedback out of the public repository.

**Milestone** — A second team can repeat the protocol on its own authorised footage and report results using the same measures.
