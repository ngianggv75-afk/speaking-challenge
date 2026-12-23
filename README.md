# SPEAKING CHALLENGE

A static, responsive English speaking-practice website based on the uploaded **SPEAKING TEST-Review** task cards.

## Included
- Task Card 801: Weekend Lifestyle & Traditional Culture Day
- Task Card 802: Healthy Habits & Two-Day Family Holiday
- Original guiding questions, options, useful language, four Basic/Good sample answers, and both Teacher–Student conversation scripts from the 3-page updated document
- Learn, Practice, Roleplay (pair and solo), Mock Test, and local Progress pages
- 30-second preparation timer for each mock-test phase
- Microphone recording using `MediaRecorder` when supported
- Optional English speech-to-text using browser `SpeechRecognition` / `webkitSpeechRecognition`
- LocalStorage practice history and CSV export

## Run locally
Open `index.html` in a modern browser. Microphone and speech-recognition features generally require HTTPS or localhost. For best compatibility, use a current Chrome or Edge browser and allow microphone access.

## Publish with GitHub Pages
1. Create a GitHub repository, for example `speaking-challenge`.
2. Upload the contents of this folder (not the enclosing folder) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The public URL will be shown in the Pages settings.

## Important scoring note
The source document states 1.0 point for each phase but does not provide a detailed analytic rubric. This build uses a clearly labelled **indicative practice estimate**, not an official grade. It cannot reliably assess pronunciation or fluency from a transcript. Teachers should use their official rubric for formal assessment.

## Privacy and storage
No account or backend is used. Practice history is stored in the current browser's LocalStorage. Recordings are created locally in the browser and can be downloaded by the learner; they are not uploaded to a server. Data does not automatically sync between devices or reach the teacher. Export CSV to back up results.

## Source fidelity
The exact task topics, guiding prompts, option names and bullet points, optional useful language, expected Basic/Good answers, and conversation scripts were transcribed from the latest 3-page uploaded document. Minor typographic normalization is applied to apostrophes and ellipses for web display; wording is otherwise retained.
