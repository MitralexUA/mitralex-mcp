# Security

The Mitralex MCP server is hosted by Mitralex at `https://mcp.mitralex.com/mcp`. It reads data and does not change it, and requires OAuth sign-in with a Mitralex account. The only action that affects the user's account is a refresh of a company card from the state register: it can cost credits and runs only after the user agrees to the price.

- Files uploaded to Claude or ChatGPT stay in the assistant. Mitralex receives only the search queries sent to the tools.
- Hosting: Microsoft Azure data centers in the European Union. Encryption: AES-256 at rest, TLS 1.2+ in transit.
- Access to the connector can be revoked at any time in the assistant settings.

To report a security issue, email info@mitralex.com with the subject "Security". Please do not open a public issue for vulnerabilities.

Privacy policy: https://www.mitralex.com/en/privacy/
