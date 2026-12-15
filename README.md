# Samad_PDF
I'll check Groq's current models endpoint first, then write and test the files.

Now a quick smoke test with a mocked Groq client and a sample PDF.

I've written `app.py` (165 lines, with plain comments for beginners) and `requirements.txt`, which installs only Streamlit, Groq and pypdf. I tested the app with a fake Groq connection and a sample two-page PDF. The missing-key message appears, the model list drops speech and safety models, and the page search finds the right page. I haven't run it against the real Groq API, because that needs your key.

**How it works**
- **Model list:** each time it loads, the app asks Groq for its current models and offers only the chat models in the dropdown. It hides speech models (Whisper, TTS) and safety models ("guard"). The list is kept for an hour.
- **Finding the answer:** the PDF is read page by page. For each question, the app finds the pages that share the most words with the question and sends up to 5 of them to the model, labelled `[Page N]`. This keeps each request small enough for the free tier.
- **Strict answers:** the model is told to use only those pages and to end its answer with the page numbers it used. If the answer isn't there, it must reply "I couldn't find that in the PDF." Temperature is 0, which stops it from making things up.
- **Friendly messages:** you get a clear message if the API key is missing, the PDF won't open, the PDF has no text (for example a scanned image), or a model is busy or over its rate limit.

**1. Get a Groq API key**
1. Go to console.groq.com and sign up. It's free and no card is needed.
2. Open **API Keys** and click **Create API Key**.
3. Copy the key (it starts with `gsk_`). You won't be able to see it again later.

**2. Upload the files to GitHub**
1. On github.com, click **New repository**, give it a name (e.g. `chat-with-pdf`), choose **Public** and click **Create**.
2. Click **Add file → Upload files**, drag in `app.py` and `requirements.txt`, then click **Commit changes**.
3. Never upload your API key or a `secrets.toml` file to the repository, because anyone can read a public repository.

**3. Deploy on Streamlit Community Cloud**
1. Go to share.streamlit.io and sign in with GitHub.
2. Click **Create app → Deploy a public app from GitHub**.
3. Pick your repository, the branch `main`, and the main file path `app.py`.

**4. Add the key in Streamlit secrets**
1. On the deploy screen, open **Advanced settings → Secrets** and paste:
   ```toml
   GROQ_API_KEY = "gsk_your_key_here"
   ```
2. Click **Deploy**. After a minute or two the app is live.
3. If the app is already running, you can do this later: open the app's **⋮ menu → Settings → Secrets**, paste the same line and save. The app restarts by itself.

**To run it on your own computer:** put the same line in a file called `.streamlit/secrets.toml`. Then run `pip install -r requirements.txt` and `streamlit run app.py`. Add `.streamlit/` to a `.gitignore` file so the key is never uploaded.

The page search matches words, so it works best when questions use words that appear in the PDF. If you later want it to understand questions phrased differently from the text, the next step would be a free local embedding model, though that would make the app heavier.
