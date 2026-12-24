# After the audio

[Try the lesson](https://study-aryanrajak.vercel.app/lesson.html) · [Read the independent NotebookLM teardown](https://study-aryanrajak.vercel.app/)

Students can finish a clear explanation without knowing whether they can recall it. Aryan Rajak compared four study workflows and built a three-part lesson with optional checkpoints, a mistake deck and a delayed check. This is an independent experiment, unaffiliated with Google.

## Walkthrough

Follow one concept from the audio player to a quiz, then return to a missed question. The four screens are reconstructions. The proposed changes are independent of Google. The [audio](https://support.google.com/gemininotebook/answer/16212820) and [practice](https://support.google.com/gemininotebook/answer/16958963) references describe the existing features.

## Try it

Run `python -m http.server 8000 --directory web` and open http://localhost:8000. Play an excerpt or read the transcript, answer incorrectly and retry from the deck. A correct retry clears the card. Return with the same browser after 24 hours for a different question on the same concept. Download your attempts as JSON. The log stays in local storage and records a zero-based item number, timestamp, mode and correctness plus the question form.

## Decision and limitations

Prompt coaching scored higher under assumed reach and effort. Audio checkpoints were chosen because they let a student practise recall without switching tools. The delayed question changes the example to reduce simple answer memorization. It cannot isolate the effect of practice. To test transfer, randomly assign the same lecture with or without checkpoints, then use unseen questions a day later. Report completion, missing follow-ups and blinded scores by group. No improvement in learning has been established.

## Simulated return visit

Run `node test-recall.cjs` with playwright-core and Chrome available. Set CHROME_PATH if Chrome is outside the default Windows location. Add --live to check the public lesson. A clean browser skips a question, makes the same mistake twice, retries correctly and returns immediately before and at 24 hours on a simulated clock. The test caught a CSS rule showing Recall too early. This verifies the interaction and timing. Only a study with real learners can measure how much they remember.
