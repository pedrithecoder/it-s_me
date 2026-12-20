# Deploy Hardik's site + real chatbot (all free)

## 1. Get a free Gemini key
1. Go to https://aistudio.google.com/apikey and create a key. Do NOT add billing.
2. Open the Gemini API pricing page (ai.google.dev/gemini-api/docs/pricing) and pick a model whose Free tier says "Free of charge". Note its model ID (for example `gemini-...-flash`). Not every model is free.

## 2. Create the Worker (the secure middle-man)
1. Make a free account at https://dash.cloudflare.com. If anything asks for payment details, stop.
2. Workers & Pages -> Create -> Worker -> name it `hardik-chat` -> Deploy.
3. Click Edit code, delete everything, paste all of `worker.js`, then Deploy.
4. Settings -> Variables and Secrets -> add:
   - `GEMINI_API_KEY` = your key (type: **Secret**)
   - `GEMINI_MODEL` = the free model ID from step 1 (type: Text)
   - `ALLOWED_ORIGIN` = your site address, filled in at step 4 (type: Text)
5. Copy the Worker address, like `https://hardik-chat.YOURNAME.workers.dev`.

## 3. Put the Worker address in the site
Open `index.html` in Notepad, find `https://YOUR-WORKER.workers.dev` and replace it with your Worker address. Save.

## 4. Host the site
1. Workers & Pages -> Create -> Pages -> Upload assets -> name it e.g. `hardik-manglani`.
2. Upload the folder containing `index.html` (not worker.js) -> Deploy.
3. Your site: `https://hardik-manglani.pages.dev`.
4. Go back to the Worker -> set `ALLOWED_ORIGIN` to exactly that address (no slash at the end) -> Deploy.

## 5. Test
Open your site, tap the compass, and ask: "What does Hardik do for fun?", "Tell me about his parents" (it should politely decline), "What's his favourite food?" (it should say it doesn't know).

## Editing what the bot knows
Open `worker.js`, change the "APPROVED FACTS" text, and redeploy the Worker. Never put your key in index.html.
