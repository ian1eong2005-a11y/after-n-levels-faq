# After N-Levels FAQ 2026

A Streamlit app for students getting their 2026 GCE N-Level results. It has two tabs:

- **FAQ sheet:** the full FAQ (JIE 'N', JIE 'H' / DPP, JIE 'E', PFP, Sec 5, key dates), with a download button.
- **Ask a question:** a chatbot that answers only from the FAQ sheet, using Claude. Without an API key it shows the closest FAQ sections instead.

## Files

| File | What it is |
|---|---|
| `app.py` | The app |
| `faq.html` | The FAQ sheet. The chatbot reads its text, so update this file to update both tabs |
| `requirements.txt` | Python packages for Streamlit Community Cloud |
| `.streamlit/config.toml` | Colours |

## Deploy on Streamlit Community Cloud (free)

1. Go to share.streamlit.io and sign in with GitHub.
2. Click **Create app**, choose this repository, branch `main`, main file `app.py`.
3. Before deploying, open **Advanced settings → Secrets** and paste:

   ```toml
   ANTHROPIC_API_KEY = "your key from console.anthropic.com"
   ```

4. Click **Deploy**. Anyone with the link can use it.

## Cost and limits

- Each question costs roughly 1 to 3 US cents with `claude-opus-5-5`. Change `MODEL` in `app.py` to `claude-haiku-5-5` for a much cheaper bot.
- Each visitor can ask 15 questions per visit (`MAX_QUESTIONS_PER_VISIT`). That limit resets when they refresh the page, so also set a monthly **spend limit** in the Claude Console, or only top up a small amount of credit.
- If a request is declined by Claude's safety checks, the app retries automatically on another model (`fallbacks="default"`).

## Run on your own computer

```
pip install -r requirements.txt
streamlit run app.py
```
