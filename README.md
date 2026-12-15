# Web Handoff QA

A Codex skill for final acceptance testing of websites and web apps before launch or client handoff. It checks critical user journeys and creates a client-ready report with what passed, what needs fixing, and what still needs verification.

## Install

Clone this repository into your Codex skills directory. In PowerShell, run the following from a GitHub account with access to the repository.

```powershell
$codexRoot = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skillsDirectory = Join-Path $codexRoot 'skills'
New-Item -ItemType Directory -Force -Path $skillsDirectory | Out-Null
git clone https://github.com/brayan-fernand-o/web-handoff-qa.git (Join-Path $skillsDirectory 'web-handoff-qa')
```

If the skill is already installed, use that installation or update its `SKILL.md` from this repository.

## Use it in Codex

Open the website project in Codex or give Codex the repository path and a preview URL. Then try:

> Use $web-handoff-qa on our staging site. Check desktop and mobile navigation, the contact form, and the main signup or booking flow. Fix any handoff blockers, retest the affected flows, and write a report I can send to the client.

Use staging and test data for submissions, bookings, or payments. Share any launch requirements or known coverage needs, such as a specific browser or user role.

## Client report

The report starts with a handoff recommendation of **Ready**, **Fixes required**, or **Verification pending**. It records the build and test coverage, verified results, prioritized issues, and any checks still pending.

- [Skill instructions](SKILL.md)
- [Reusable client QA report template](client-handoff-qa-report.md)
