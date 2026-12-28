---
title: "Ashline"
summary: "An open-source tool for what happens after an API key leaks into a repository. It finds the key, rewrites the code to read it from an environment variable, keeps the old value in a vault so nothing breaks, and checks with the provider that the old key is actually dead. Replacing a key in code does not turn it off, and Ashline covers that second half."
order: 15
featured: true
year: "2026"
status: "Open Source · Beta"
accent: "#E2A336"
panel: "#111114"
bullets:
  - "No secret reaches a model: code is redacted to handles like SEC-001 before any request, and a guard blocks any request that still carries a key"
  - "Revocation check against GitHub, Stripe, OpenAI, Anthropic, AWS and Slack, run only after you approve each key and the address it goes to"
  - "Ed25519-signed receipts and a GitHub Action that fails a pull request until every leaked key is proven revoked"
  - "Built-in rewrite for ten languages, a local web UI, and a guide mode for coding agents"
tech: ["Python", "gitleaks", "Ed25519", "GitHub Actions", "httpx"]
# No screenshots yet: the panel renders the sweep pipeline diagram instead.
gallery: []
links:
  - label: "GitHub"
    href: "https://github.com/martinezeth/ashline"
caseStudy: false
---
