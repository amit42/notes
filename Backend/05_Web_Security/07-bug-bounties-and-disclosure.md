# 5.7 — Bug Bounty Programs and Responsible Disclosure

> When (not if) a security researcher finds a bug in your system, you want them to tell *you* — not Twitter, not journalists, not other attackers. **Bug bounty programs** and **responsible disclosure** policies are the mechanisms that channel external security research into productive defense.

## Why this matters

Security researchers are constantly poking at systems. Some are paid (penetration testers). Some are hobbyists. Some are skilled, well-intentioned, and find bugs that your internal team missed.

Without a clear way to report bugs, well-meaning researchers:

- Get ignored when they email random addresses.
- Get threatened with legal action when they email "we found this bug".
- Eventually publish their findings publicly — sometimes with working exploits.

A clear program turns external research into a force multiplier for your security.

## What's in a bug bounty program

A typical program has these elements:

1. **Scope** — which assets are in scope, which aren't.
2. **Rewards** — payment per severity tier.
3. **Rules** — what's allowed / forbidden.
4. **Hall of Fame** — public recognition for researchers.
5. **Safe harbor** — legal commitment not to sue researchers acting in good faith.
6. **Response SLAs** — how quickly you'll acknowledge / fix / pay.

### Scope

Be specific. Example:

> **In scope**: `*.example.com`, mobile apps (iOS / Android), the official browser extension.
>
> **Out of scope**: `legacy.example.com`, third-party services we use (report directly to them), social engineering of employees, physical attacks.
>
> **Specifically excluded**: clickjacking on non-sensitive pages, missing security headers without proof of impact, brute-force / DOS.

### Severity tiers

Severity bands and payout examples:

| Severity | Description | Typical payout |
|---|---|---|
| **Critical** | Remote code execution, full account takeover, full data exposure | $5,000-$50,000+ |
| **High** | Privilege escalation, significant data exposure, auth bypass | $1,000-$10,000 |
| **Medium** | XSS, CSRF on sensitive endpoints, information leak | $250-$2,000 |
| **Low** | Subtle info leak, misconfigured headers with impact | $50-$500 |

Big-tech programs pay much more — Google's max is $151,515 (a reference to a Pi joke); Apple's max for some categories is $1M+.

For a startup: start small ($100-$500 ranges), increase as you can. Even small payouts respect researchers' time.

### Rules — what's allowed

```
Do:
- Test only your own accounts.
- Use minimal disruption (don't break production for users).
- Report findings privately first.

Don't:
- DoS the system.
- Access other users' data beyond what's necessary to prove a finding.
- Run automated scanners that generate massive traffic.
- Disclose publicly before we've had time to fix.
```

### Safe harbor

The legal-protection clause is critical. Researchers fear that "I poked at their site" can result in CFAA charges. A safe-harbor clause says: "if you act in good faith within these rules, we won't sue."

Without safe harbor, you'll get fewer reports. Researchers are not stupid.

Use the **EFF's Safe Harbor template** or **disclose.io's standard policies** as starting points.

## Where to run a program

Three options:

### 1. Public bug bounty platform

| Platform | Notes |
|---|---|
| **HackerOne** | The biggest; well-curated researcher community |
| **Bugcrowd** | Solid alternative |
| **Intigriti** | EU-focused |
| **YesWeHack** | EU-focused |

The platform handles:
- Researcher onboarding.
- Submission triage (filter out spam / known issues).
- Communication.
- Payments.

You pay them a fee, plus the bounty amounts.

### 2. Self-hosted disclosure program

If a paid platform is too much, just publish a `/security` page with your policy and contact email.

You handle triage yourself. More work, but doable for small companies.

### 3. Hybrid

Public security.txt + private bug bounty (invite-only on HackerOne). Combines accessibility with selectivity.

## security.txt — the easy first step

The simplest commitment: publish `/.well-known/security.txt`:

```
Contact: mailto:security@example.com
Contact: https://example.com/security
Expires: 2026-12-31T23:59:59Z
Encryption: https://example.com/pgp-key.txt
Acknowledgments: https://example.com/hall-of-fame
Policy: https://example.com/security-policy
Preferred-Languages: en, es
Canonical: https://example.com/.well-known/security.txt
```

Make it easy for researchers to find you. Set it up even if you don't run a bounty.

## Triage and response

When a report comes in:

1. **Acknowledge within 24 hours**. Just "we got it; investigating."
2. **Verify the finding**. Reproduce it; understand the impact.
3. **Communicate**. Tell the reporter what severity you're assigning, when you'll fix.
4. **Fix**. The actual fix.
5. **Verify the fix**. Re-test with the reporter if helpful.
6. **Pay**. Promptly.
7. **Public credit** (with reporter's permission).

### What good and bad responses look like

❌ Bad:
- Ignoring the report for weeks.
- Disputing the severity to lowball payout.
- Threatening legal action.
- Fixing silently with no acknowledgment.

✅ Good:
- Quick acknowledgment.
- Honest severity discussion.
- Transparent timeline.
- Prompt payment.
- Public credit.

The bug bounty community is small. Word gets around about which companies handle reports well; they get more (and better) submissions.

## Dealing with researchers

Researchers vary in tone and approach.

### The skilled professional

- Sends a detailed, reproducible report.
- Engages constructively.
- Respects responsible disclosure timelines.

Most reports look like this. Treat them well.

### The amateur

- Reports something low-impact or already-known.
- Doesn't understand the system fully.
- Asks for excessive payment.

Be patient. Educate. Sometimes they grow into excellent researchers.

### The malicious

- Demands payment before disclosing details.
- Threatens to publicly disclose if not paid.

This is extortion. Don't pay. Engage law enforcement if necessary.

The line between an aggressive researcher and an extortionist: a researcher discloses what they found and lets you fix it; an extortionist withholds details and demands money to avoid public release.

## When not to start a bounty program

Bug bounty programs are not for everyone. They cost real engineering time.

**Don't run one if**:

- Your team can't respond to reports within 24-48 hours.
- You don't have an internal security review process.
- Your product has so many obvious holes that you'd be drowning in reports.

The "obvious holes" point matters: fix the easy stuff first. A bug bounty isn't a substitute for internal security work — it's a complement.

The recommended order:

1. **Internal security review** — fix the obvious stuff.
2. **security.txt + private disclosure** — open the door.
3. **Invite-only bounty** — start with a few trusted researchers.
4. **Public bounty** — when you're ready.

Skipping steps gets you overwhelmed.

## What to expect

Concrete expectations for a new bug bounty program:

- First week: lots of low-quality reports. Spam, duplicates, "your site has no HSTS" (set it!), etc.
- First month: maybe one genuine finding.
- First year: 5-20 genuine findings. Steady cost of $10k-$100k+ depending on size.
- The big-tech ratio: ~10% of reports are valid; the rest are noise. Triage is real work.

Pay attention to **report quality and engagement quality**, not just volume. A handful of skilled researchers reporting genuine high-severity issues is much more valuable than a flood of noise.

## A small program checklist

For a startup setting up its first program:

- [ ] **security.txt** published.
- [ ] **Public security page** with scope, rewards, rules, safe harbor.
- [ ] **Dedicated security mailbox** (security@example.com) monitored daily.
- [ ] **Triage process** documented internally.
- [ ] **Bounty budget** allocated (start small).
- [ ] **Internal owner** of the program.
- [ ] **SLA commitment** (e.g., 24h acknowledgment, 30d fix for high-severity).

Once running, the program becomes part of your security posture forever. Treat it well.

## The big-picture lesson

External security research is one of the most cost-effective security investments you can make. Internal pen testers and security engineers are expensive and few. Bug bounty programs are essentially **on-demand security research** at the price of "rewards for findings."

The cost: you must take it seriously — fast response, real fixes, fair payment. Programs that don't do this get bad reputation and atrophy.

This concludes the Web Security chapter — and the entire Backend book. Security is a discipline that touches every layer: networking (TLS), architecture (zero-trust), application (input validation, auth), operations (patching, monitoring). Master each layer's defenses and you're ahead of most production systems out there.

Next steps (see the Index):

- Apply this knowledge to a real system.
- Read the original sources for depth where this synthesis was brief.
- Run a security audit of an existing project to see how many of these patterns are actually in place.
