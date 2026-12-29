---
title: "Ashline"
summary: "Find leaked API keys, move them out of your code, and verify the old ones are actually revoked."
detail: "Replacing a key in code doesn't turn it off, so Ashline checks with the provider that the old one is actually dead."
order: 5
featured: true
year: "2026"
status: "Open Source · Beta"
accent: "#E2A336"
panel: "#111114"
bullets:
  - "No secret reaches a model: code is redacted to handles like SEC-001 before any request, and a guard blocks any request that still carries a key"
  - "Revocation check against GitHub, Stripe, OpenAI, Anthropic, AWS and Slack, run only after you approve each key and the address it goes to"
  - "A signed proof file that can't be edited to fake a pass, and a GitHub Action that fails the pull request until every leaked key is confirmed dead"
  - "Built-in rewrite for ten languages, a local web UI, and a guide mode for coding agents"
tech: ["Python", "gitleaks", "Ed25519", "GitHub Actions", "httpx"]
gallery:
  - src: "/videos/ashline-demo-v2.mp4"
    alt: "Ashline demo: find a leaked key, apply the fix, check revocation, and write a signed receipt"
    kind: "video"
    poster: "/images/ashline-poster.jpg"
    caption: "Demo"
    width: 1440
    height: 900
  - src: "/images/ashline-fix-applied.webp"
    src2x: "/images/ashline-fix-applied-2x.webp"
    alt: "Ashline after a fix: before/after diff of GITHUB_TOKEN moved to an environment variable, with the SEC-001 progress checklist"
    kind: "wide"
    caption: "Fix applied"
    width: 1440
    height: 900
  - src: "/images/ashline-receipt.webp"
    src2x: "/images/ashline-receipt-2x.webp"
    alt: "Signed .ashline/receipt.json beside a pull request preview showing PR Gate PASS"
    kind: "wide"
    caption: "Signed proof and PR Gate pass"
    width: 1440
    height: 900
  # CLI screenshot: replace public/images/ashline-cli.webp and ashline-cli-2x.webp to swap it.
  - src: "/images/ashline-cli.webp"
    src2x: "/images/ashline-cli-2x.webp"
    alt: "Ashline CLI: scan finds SEC-001, sweep rewrites the code, and verify reports Receipt verification PASS"
    kind: "wide"
    caption: "CLI"
    width: 1440
    height: 900
links:
  - label: "GitHub"
    href: "https://github.com/martinezeth/ashline"
caseStudy: false
---
