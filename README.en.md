[RU](./README.md) · **EN**

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/layers-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/layers-en-light.svg">
  <img src="./assets/layers-en-light.svg" width="100%" alt="Web and API security">
</picture>
</p>

I'm **Daniil**, an independent developer and information security student in Almaty, Kazakhstan. I review websites and APIs within a scope agreed in writing. I document what I can reproduce and help developers decide what to fix first.

[Portfolio](https://bess1lie.github.io/) · [Lab reports](https://bess1lie.github.io/security-cases/#en) · [Web studio](https://developer-portfolio-six-theta.vercel.app/)

[Telegram](https://t.me/bessiliehh) · [bess1liework@gmail.com](mailto:bess1liework@gmail.com)

## 01 · Webhook tests

[**mutvera**](https://github.com/bess1lie/mutvera-public) is an early prototype I built to see whether Python tests catch broken security checks in FastAPI webhooks.
It introduces controlled defects in isolated copies of a local project, runs the existing tests and shows which defects slipped through.

## 02 · Lab reports

These reports use **training applications with fictional data**. Each explains what I verified, why it matters and how to fix it.

- **REST API** · [Admin data visible without signing in](https://bess1lie.github.io/security-cases/cases/01-api-security-review/report.html#en)
- **GraphQL** · [User list visible without signing in](https://bess1lie.github.io/security-cases/cases/02-graphql-dvga/report.html#en)

## 03 · Open-source tools

- [**apihunter**](https://github.com/bess1lie/apihunter) documents REST API behaviour and exports evidence for manual review.
- [**gqlhunter**](https://github.com/bess1lie/gqlhunter) highlights GraphQL fields that warrant a closer look at access rules.
- [**bounthunt**](https://github.com/bess1lie/bounthunt) tracks changes to web assets within an approved scope.
