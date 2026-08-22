# Matt M.

Security-first full-stack engineer and independent application security auditor in New York.

I do two things, and they feed each other. I test web applications the way an attacker would and hand the owners a report they can act on. And I build production systems where the database is the security boundary, money is handled with invariants instead of hope, and every webhook is verified before it is trusted.

Most of what I audit was built fast, often with AI. That is not a criticism. It is the reason the work exists: code ships faster than anyone is securing it.

## Application security

Through [Maru Security](https://marusystems.dev) I run independent, authorized application security assessments: black-box, grey-box, and source-assisted.

- **Method.** 136 controls across 16 testing phases, aligned to the OWASP Web Security Testing Guide, OWASP Top 10, and OWASP API Security Top 10. Findings scored with CVSS 3.1, mapped to CWE, each with a redacted proof of concept and specific remediation. Retest verification included.
- **Deliverable.** A report the engineering team can work from and the business can read. [Sample report (PDF, 21 pages)](https://marusystems.dev/maru-security-sample-report.pdf).
- **Independence.** I find and report. The client's engineers fix. No conflict of interest, no upsell into a rebuild.
- **Rules of engagement.** Nothing is tested without signed authorization and a defined scope. Every engagement runs under a written authorization-to-test with in-scope and out-of-scope tables, a test window, and stop conditions.

Where I spend the most time: authorization and access control, injection, session and token handling, multi-tenant isolation, payment flows, and the new class of LLM-application issues (prompt injection, tool abuse, data exfiltration through model context).

## How I build

The same eye applied to my own work. These are shipped and running in production.

- **Secure multi-tenant document custody platform** for a financial institution (subpoena and records-request fulfillment). Row Level Security on every table, constraint triggers enforcing the state machine and approval gates (no self-approval), append-only audit log, TOTP MFA required for privileged roles, delivery tokens stored as SHA-256 only, 60-second signed URLs, browser-to-storage uploads. Ships with a 27-check adversarial suite that attacks the live database holding nothing but the public key and real user sessions, and must stay 27/27 before deploy.
- **Multi-store CRM and POS platform** for a luxury brand's US flagship operations: sales, commissions, returns netting, reconciliation, repairs, reporting. Next.js, Supabase with RLS as the enforcement boundary, Vercel.
- **Retail operations platform** for a fine jeweler: POS with invoicing and deposits, consignment, inventory, thermal label printing, Stripe payments. Non-technical staff run the whole store on it.
- **Subscription SaaS** with Stripe billing, AI chat tools, and content moderation. Founded and operated solo, end to end.

Defaults on everything I ship: RLS on every table with policies per verb, security-definer functions with pinned `search_path`, raw-body webhook signature verification with idempotent processing, least-privilege service keys that never reach the client, full security header set (CSP, HSTS, frame denial, referrer and permissions policies), DMARC and SPF, a `security.txt`, and dependency audits in CI.

## Open source

| Repo | What it is |
|---|---|
| [vibe-coders-security-checklist](https://github.com/themusashimaru/vibe-coders-security-checklist) | A no-shame security checklist for AI-assisted web apps, plus a zero-dependency scanner (`npx github:themusashimaru/vibe-coders-security-checklist`) that flags leaked keys, exposed service-role references, open RLS policies, and more. Exit 1 on criticals, so it drops into CI |
| [supabase-rls-patterns](https://github.com/themusashimaru/supabase-rls-patterns) | Row Level Security that survives production: tenant isolation, role gates, security-definer RPCs, storage policies, the gotchas, and a five-query pre-deploy RLS audit |
| [nextjs-stripe-webhook-kit](https://github.com/themusashimaru/nextjs-stripe-webhook-kit) | Stripe webhooks done properly: raw-body signature verification, race-safe idempotency, typed routing, tests for tampering and duplicate delivery |
| [ledgerkit](https://github.com/themusashimaru/ledgerkit) | Double-entry ledger engine in strict TypeScript: balanced-by-construction entries, bigint money, idempotent posting, invariant-fuzzed |
| [ledgerkit-mcp](https://github.com/themusashimaru/ledgerkit-mcp) | An MCP server that gives AI agents a ledger they cannot unbalance. 7 tools, transport-level tests, restart-replay proof |
| [csv-reconcile](https://github.com/themusashimaru/csv-reconcile) | Transaction reconciliation in Python: Decimal money, return netting, hostile-CSV parsing |
| [env-doctor](https://github.com/themusashimaru/env-doctor) | Compares the environment your code expects against the one it actually has. Zero deps, one command |

## Stack

TypeScript · Next.js (App Router) · React · Postgres / Supabase · Stripe · Vercel · Python · Anthropic and OpenAI APIs · OWASP WSTG and CVSS 3.1 for assessment work

## Working with me

- **Security assessments** for SaaS, APIs, e-commerce, and AI/LLM applications, scoped and fixed-fee. Start with the sample report above, then [request an audit](https://marusystems.dev).
- **Security-first builds and reviews** for teams that want the thing built right the first time, or want a second set of eyes on what they already shipped. US Eastern hours.

Production client work lives in private repos. Happy to walk through code on a call or start with a paid test task. security@marusystems.dev
