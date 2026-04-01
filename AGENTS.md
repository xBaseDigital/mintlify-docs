# Relm Developer Portal — Documentation instructions

## About this project

- This is the **Relm Developer Portal** documentation, built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Run `mint dev` to preview locally
- Run `mint broken-links` to check links

## Terminology

- Use "Relm" (not "RELM" or "relm") when referring to the company
- Use "Banking API" (not "banking api" or "Bank API")
- Use "POS API" (not "pos api" or "Point of Sale API")
- Use "Partner SDK" for the Sumsub KYC/KYB integration
- Use "sandbox" (lowercase) for the test environment
- Use "ECDSA signature" for the authentication method
- Use "beneficiary" (not "payee" or "recipient") for transfer targets

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, endpoints, and code references
- Always show cURL examples for API endpoints
- Include both request and response examples for every endpoint
- Use `api.relm.co/v1` for production URLs, `sandbox.api.relm.co/v1` for sandbox

## Content boundaries

- Document only public-facing API endpoints
- Do not document internal admin endpoints or internal tooling
- Do not include real API keys, secrets, or customer data in examples
- Use placeholder values like `cust_abc123`, `acc_xyz789` in examples
