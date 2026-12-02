# Russian storefront legal review for Codex

English · [Русский](README.ru.md)

Review a storefront that sells to consumers in Russia. This Agent Skill follows a buyer through the product page, delivery form, checkout and confirmation. It helps the agent draft a public offer and privacy notices for the actual seller, check when separate consent is needed, and observe what cookies or analytics do when the buyer declines.

## Install

From the storefront project, run

```sh
npx skills add Sti11ness/ru-storefront-legal-skill --agent codex --copy -y
```

Codex can then use `$ru-storefront-legal`. The installed files are in `.agents/skills/ru-storefront-legal/`. [Skill instructions](skills/ru-storefront-legal/SKILL.md)

## Try it on your storefront

> Use $ru-storefront-legal to review our delivery form and checkout before launch. Show where the buyer sees the seller's terms, who receives the delivery phone number, and whether analytics starts before the buyer makes a choice. Draft the missing copy and list the facts you need from the owner.

Give the agent the storefront or source code, the seller's confirmed details and the services that actually receive customer data. With browser access it can inspect storage and network traffic before consent, after acceptance or refusal, and after withdrawal.

For each finding, the review identifies the page or file, the observed behavior, the applicable provision and a concrete correction. It distinguishes facts visible on the site from contracts, filings and business decisions the owner must confirm. The source guide includes Russian consumer and personal-data legislation, regulator guidance and a review date. [Legal sources](skills/ru-storefront-legal/references/russian-rules.md)

## License

Copyright © 2026 Sti11ness. Keep the copyright and license notice when redistributing copies or substantial portions. [MIT License](LICENSE)
