# Security Policy

## Credential Handling

Do not commit private credentials to this repository. This includes:

- Telegram bot tokens
- API keys
- Authorization headers
- webhook URLs containing secrets
- n8n credential IDs
- personal Telegram chat IDs
- exported execution data
- raw voice samples containing personal audio

Use n8n credentials or environment variables instead.

## Before Publishing Changes

Open every workflow JSON file and search for:

```text
token
api_key
apikey
authorization
bearer
credential
chat_id
webhook
secret
```

Replace sensitive values with placeholders before committing.

## If a Secret Was Committed

1. Revoke the exposed token or API key immediately.
2. Generate a new token or API key.
3. Remove the secret from the repository and Git history.
4. Push the cleaned repository only after confirming the secret no longer appears.
