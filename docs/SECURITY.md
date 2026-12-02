# Security posture (public summary)

Mailstorm is designed for **self-hosted** operation. Highlights of the intended model:

- Mail credentials and OAuth tokens **encrypted at rest**
- **HttpOnly** session cookies
- **CSRF** protection on state-changing API calls
- HTML body **sanitization** + sandboxed rendering for messages
- Rate limiting at the API/edge layer
- Production CSP headers via reverse proxy

### Responsible disclosure

If you believe you found an issue in a **deployed** instance you operate or were invited to test, contact the maintainer privately.  
Do not file public issues that include tokens, message content, or personal data.
