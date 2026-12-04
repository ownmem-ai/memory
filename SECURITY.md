# Security

## Zero-knowledge design

- Your memory and chat history are encrypted in your browser with AES-256-GCM before upload. The server stores ciphertext only.
- Passphrases go through Argon2id and HKDF-SHA256. Passkeys (WebAuthn PRF) and recovery phrases are optional unlock methods.
- MCP tool calls run in your unlocked ownmem tab by default, so the MCP server relays arguments and results but never holds your vault key.
- Approving a new device uses a hybrid key exchange, ECDH P-256 + ML-KEM-768 (NIST FIPS 203), with a SHA-256 fingerprint of both public keys carried in the URL fragment so the server can't swap keys. Details: [Was RSA-2048 just broken? What it means for your AI memory](https://ownmem.ai/blog/rsa-2048-post-quantum-ai-memory?ref=gh-mcp).
- Agent share is opt-in and is not zero-knowledge: the folders you share are readable by the server so agents can search them without an open tab.

Full write-up: https://ownmem.ai/security?ref=gh-mcp

## Reporting a vulnerability

Email support@ownmem.ai with the details. Please don't open a public issue for security reports.
