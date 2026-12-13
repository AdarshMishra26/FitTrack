# Configuration and secrets

Credentials are no longer stored in this repository. Set these environment variables (locally in your shell or a git-ignored `.env` file, and in your hosting provider's settings, e.g. Vercel → Project → Settings → Environment Variables):

- `MONGO_URI`
- `FLASK_SECRET_KEY`
- `TWILIO_ACCOUNT_SID`
- `TWILIO_AUTH_TOKEN`
- `TWILIO_PHONE_NUMBER`
- `GMAIL_USER`
- `GMAIL_PASSWORD`

See `.env.example` for the list. Any credential that was previously committed must be treated as leaked and rotated.
