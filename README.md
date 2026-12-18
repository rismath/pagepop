# PagePop

[Open PagePop](https://rismath.github.io/pagepop/)

Use My family to create a learner nickname and grade. Select a learner, enter a subject and enable Save quiz & score before generating a quiz. My family shows subject averages, saved attempts and missed questions. Guest use needs no account.

## Page scanning

Sign in under My family and choose photos. Cloudflare Vision is the primary scanner for signed-in users. Approve each batch to send resized JPEGs to the authenticated Worker for transcription by Meta Llama 3.2 11B Vision. Check each page for private information first. PagePop never writes the images to D1. Review and correct the returned text before generating a quiz.

Select Scan on this device only for private scans. Guest, offline and correction scans use local English Tesseract. A failed, timed-out or unreadable cloud scan falls back to Tesseract. Switching after upload cannot recall an image already sent. The scan route limits each account to six requests per minute per Cloudflare location. Scans and quizzes share the Workers AI quota. Separate deployments must accept the [model terms](https://developers.cloudflare.com/workers-ai/models/llama-3.2-11b-vision-instruct/) before using Vision.

## Data choices

Local profiles are visible to anyone using the same browser profile and share the GitHub Pages origin. Use nicknames. Clearing site storage removes local history. The app keeps the latest 30 saved quizzes per learner, including questions, scores and source excerpts. Photos and free-text replies are excluded. Retrying a saved quiz is unsaved practice.

Cloud features are configured for the live PagePop site. Open My family and choose Connect Google account. Google Auth Platform is in Testing mode. Use the registered test account during the pilot. Signing in opens a separate cloud family without uploading local profiles. Cloud saving sends the family records to D1. Cloud generation sends selected excerpts to Workers AI after confirmation. Remove personal details first. Sign out after use on shared devices. The Google credential is held in memory and expires. Reloading returns to local mode. Use Delete cloud data while signed in to remove the family's stored row.

## Configure a separate deployment

1. Create a [Cloudflare account](https://dash.cloudflare.com/sign-up) and use Workers Free. Set up a workers.dev subdomain when prompted. Do not enable paid usage. [Check the current Workers AI limits](https://developers.cloudflare.com/workers-ai/platform/pricing/). The app uses up to four generation requests per quiz. Failed generation falls back to standard questions.
2. In [Google Auth Platform](https://console.cloud.google.com/auth/clients) set up a project, branding and audience. Create a Web application OAuth client. Add https://rismath.github.io as an authorized JavaScript origin, without the repository path. Add parent testers if in testing mode. Use the public client ID only. Never commit a secret or token.
3. In a checkout with Node.js installed, run these commands from backend. Use the intended Free account and a new database.

```sh
npx wrangler@4 login
npx wrangler@4 whoami
npx wrangler@4 d1 create pagepop-family
```

4. Replace the database_id and GOOGLE_CLIENT_ID values in backend/wrangler.jsonc with the new database ID and public web client ID. Then run from backend.

```sh
npx wrangler@4 d1 execute pagepop-family --remote --file schema.sql
npx wrangler@4 deploy
```

5. In index.html find the single line `const config=`. Put the deployed HTTPS workers.dev URL without a trailing slash in api and the same public Google client ID in client. Commit the updated file to main. The Worker only accepts the configured GitHub Pages origin and verifies Google ID tokens. It limits generation to six requests per minute per Google subject per Cloudflare location. This is not a global spending cap.
6. Confirm Google sign-in under My family, cloud profile isolation, saving, deletion and AI output using non-sensitive sample text. Verify a second browser sees saved cloud results. Review personal data handling and provider terms before opening sign-in to other families.

The Worker uses Meta Llama 3.3 70B Instruct FP8 Fast through Cloudflare Workers AI. Browser AI uses Qwen 2.5 through WebLLM. Standard generation uses local rules. Review generated answers against the original text.




## Workbook Mode

Enable before selecting photos. Signed-in parents can approve Cloudflare Vision (Gemma 4) to transcribe printed exercises and replace handwriting with blanks. Review the editable text, especially tables, cropped lines, extra blanks and retained answers. Local Tesseract may include handwriting.

Use ___ for missing words and put numbered choices on separate lines. Keep "Word bank:" at the end of its page. PagePop selects exercises across pages on device. A parent checks each response against the workbook and marks it correct or needing practice. The selected count is a maximum.

## Scan and question quality

Two pages can be processed concurrently. Local OCR stays serialized. Reading quizzes filter incomplete text, worksheet instructions and noisy fragments, and use at most one question per distinct sentence. Workbook practice skips mismatched blanks and verb hints. Correct the editable scan to recover omitted exercises.
