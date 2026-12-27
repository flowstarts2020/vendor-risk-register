# Vendor Risk Register

**Build #6b** in my build-in-public series. It's the sister build to [#6a Personal Vulnerability Register](https://github.com/flowstarts2020/personal-vulnerability-register), applying the same register to third-party vendors.

> Your vendor's weakness is your breach. Map the dependency, contain the blast radius, keep the evidence.

**Live:** https://flowstarts2020.github.io/vendor-risk-register/

## Why this build

Many of the breaches in my [#5 Singapore Cyber Incidents Tracker](https://flowstarts2020.github.io/sg-cyber-incidents/) were traced to a vendor rather than the organisation itself. This register starts from those cases. Each sample entry turns one disclosed incident pattern into the controls that would have reduced it.

| Case in the tracker | Vendor pattern | Control it points to |
|---|---|---|
| Robinsons, Beyond The Vines, IKEA via Yotpo | One SaaS breach reached several merchants | Concentration risk: map which vendors many firms share |
| Koufu (EAT app) | Archived backup at a **former** IT vendor | Offboarding: data return and a deletion certificate |
| Chan Brothers | Third-party booking server held passport details | Data minimisation, and encryption at rest |
| Singapore Airlines via Amadeus | Shared industry platform | Notification clause covering platform-wide incidents |
| SATS via Tappee | Vendor-built customer app | Security testing before go-live, plus a patching SLA |
| Swee Lee | Provider confirmed the download days later | Notification timelines written into the contract |
| Parking.sg | Misconfigured third-party login service | Configuration review of every integration |

Cases are as publicly disclosed and listed in the tracker. The ratings and controls in the samples are illustrative, not assessments of the named organisations.

## What it does

- **Register:** each vendor gets an ID (V-01, V-02...), what it holds or runs for you, an optional case or contract reference, exposure and data impact from 1 to 3, controls, evidence, and a status: New, Assessing, Controls in place, or Resilient.
- **Risk rating:** exposure × data impact. 6 and above is High, 3 to 4 is Medium, 1 to 2 is Low.
- **Heat map:** a 3×3 grid of data impact against exposure.
- **Lesson to control:** shows the latest resilient vendor, from vendor to control to what makes it resilient.
- **Next review date**, a status filter, and print or save as PDF.
- **Export and import** as JSON, plus a downloadable offline copy.

### Rating guide

| Score | Exposure (likelihood) | Data impact |
|---|---|---|
| **1** | Internal or single-tenant, little internet exposure | No personal data |
| **2** | Internet-facing service | Contact details (names, emails, phone numbers) |
| **3** | Shared multi-tenant platform, or past incidents | NRIC, passport, financial or health data |

## Review schedule

Review by risk tier, and review again whenever something changes.

<p align="center">
  <img src="images/review-schedule.svg" width="460" alt="Review by risk tier: High, quarterly, with evidence refreshed yearly. Medium, yearly. Low, every 2 years.">
</p>

<p align="center">
  <img src="images/review-now.svg" width="460" alt="Review now, whatever the tier, when: 1. the vendor discloses an incident. 2. a contract is up for renewal. 3. new data or scope is shared. 4. a vendor is offboarded, to confirm deletion.">
</p>

| Tier | Review | What to check |
|---|---|---|
| **High** | Quarterly | Access list, incident notices, open findings. Refresh SOC 2 or ISO 27001 evidence yearly |
| **Medium** | Yearly | Evidence still current, data shared still needed |
| **Low** | Every 2 years | Still in use? Still low exposure? |
| **Any tier** | On an event | Vendor incident, renewal, new data shared, offboarding |

### Status path

<p align="center">
  <img src="images/status-path.svg" width="460" alt="Status path: New. When due diligence has started, Assessing. When controls are agreed and evidenced, Controls in place. When tested with current evidence, Resilient. After an incident or lapsed evidence at Controls in place, go back to Assessing.">
</p>

## The weekly breach agent

The review schedule says to review a vendor when it discloses an incident. An AI agent (Claude) helps me notice when that happens. Every Monday, from 28 December 2026, it checks Microsoft, Google, AWS, Cloudflare and Okta for new incidents and sends me a short alert with sources.

- **It suggests a review, and I decide the rating.** It cannot see or change the register.
- **It runs for me only.** The app has no AI inside, and visitors do not get alerts.
- **You can set up your own.** The full instructions are in [agents/weekly-vendor-breach-agent.md](agents/weekly-vendor-breach-agent.md).

## Make it your own copy

Every visitor already gets a private register that lives only in their own browser.

<p align="center">
  <img src="images/own-copy.svg" width="460" alt="Four ways to keep your own copy: 1. Live page, saved in your browser. 2. Download, works offline. 3. Export and import, to back up or move. 4. Fork, to host your own.">
</p>

| Option | Best for | Steps |
|---|---|---|
| **1. Use the live page** | Trying it out | Open the [live link](https://flowstarts2020.github.io/vendor-risk-register/), click **Clear samples and start my own**, then add your vendors. |
| **2. Download the app** | Offline use, extra privacy | In **Your data**, click **Download the app (works offline)** and open the saved `.html` file. Keep using the same file each time. |
| **3. Export and import** | Backups, switching devices | **Export register (JSON)**, then **Import register** on the other device. |
| **4. Fork or template** | Customising it for a team | **Fork** (or **Use this template**), then **Settings → Pages**, deploy from `main` / root. |

### Good to know

- **Each browser is a separate register.** Use Export and Import to move it.
- **Clearing browser data deletes the register.** Export first.
- **Never commit an exported register to a public repo.** Vendor names, contract terms and findings are usually confidential.
- **For real company vendors,** follow your organisation's policy on where vendor risk data may be kept. Option 2 on a managed device is the safest choice here.

## Privacy

Everything is saved only in your browser (localStorage). Nothing is sent anywhere. The page has a strict Content Security Policy with no outside scripts, fonts or network requests, and all text you enter is rendered as plain text.

## The series

- **#1** [I Ching Clock](https://github.com/flowstarts2020/iching-clock)
- **#2** [Bible Scripture Clock](https://github.com/flowstarts2020/scripture-clock)
- **#3** [Probation Clock](https://github.com/flowstarts2020/probation-clock)
- **#4** [Rise Again Clock](https://github.com/flowstarts2020/rise-again-clock)
- **#5** [Singapore Cyber Incidents Tracker](https://github.com/flowstarts2020/sg-cyber-incidents)
- **#6a** [Personal Vulnerability Register](https://github.com/flowstarts2020/personal-vulnerability-register)
- **#6b** Vendor Risk Register (this build)
- **#7** [Heightened Alert Readiness Check](https://github.com/flowstarts2020/heightened-alert-check)
- **#8a** [Action Sprint](https://github.com/flowstarts2020/action-sprint)
- **#8b** [Advice Audit Register](https://github.com/flowstarts2020/advice-audit-register)

## Note

This is a learning and planning tool, not a vendor assessment, audit opinion or legal advice.

*Fearless in goals, shameless in authenticity.*
