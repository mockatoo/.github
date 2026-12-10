<p align="center">
  <img src="mockatoo-logo.png" alt="Mockatoo" width="128" height="128">
</p>

<h1 align="center">Mockatoo</h1>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="readme-headline-dark.svg">
    <img src="readme-headline-light.svg" alt="Test Google, Microsoft, GitHub, Apple, Discord, LinkedIn, X and Facebook sign-in in CI, without getting blocked. One free OAuth provider for agentic development, E2E tests, and CI. No app registration, no bot checks, no fragile workarounds." width="880">
  </picture>
</p>

<p align="center">
  <a href="https://mockatoo.globalunderdog.com">Website</a> ·
  <a href="https://mockatoo.globalunderdog.com/docs">Documentation</a> ·
  <a href="https://github.com/mockatoo/connectors">Connectors</a> ·
  <a href="https://app.mockatoo.globalunderdog.com">Create a free test account</a>
</p>

## OAuth testing without the friction

Mockatoo replaces live social providers outside production while keeping your app's normal OAuth flow. Build and test sign-in without app registration, CAPTCHA, bot checks, or fragile browser workarounds.

- **Headless-browser friendly** for Playwright, CI, and automated tests.
- **Stable test flows** with semantic HTML and generous rate limits.
- **Agent-friendly development** without MFA, proof-of-work, or automated bot detection.
- **Simple integration** with Better Auth, Auth.js, and existing OAuth flows.

## Add Mockatoo to your app

### With your agent

Give your agent this prompt:

```text
Install the Mockatoo skill by running
`npx skills add mockatoo/connectors --skill mockatoo`. Then run
`npx -y @mockatoo/mockatoo@latest init` in this app's directory and follow the
skill to set up OAuth for local development and E2E tests. Verify sign-in and
consent denial end to end.
```

### Manual setup

Run in your app's directory:

```sh
npx -y @mockatoo/mockatoo@latest init
```

Installs your connector and saves test credentials to `.env.local`.

## Start here

- [Mockatoo connectors](https://github.com/mockatoo/connectors) — open-source Better Auth and Auth.js connectors, examples, and docs.
- [Documentation](https://mockatoo.globalunderdog.com/docs) — account flows, providers, and setup.
- [Hosted OAuth server](https://app.mockatoo.globalunderdog.com) — create a test account and start developing.
