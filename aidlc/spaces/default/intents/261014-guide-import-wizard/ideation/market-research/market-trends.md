# Market Trends and Rules: Guide Import Wizard

Upstream: the intent statement (`../intent-capture/intent-statement.md`) and the confirmed answers in `market-research-questions.md`. Research done on 2026-10-13; every claim carries a link or is marked **hypothesis**.

## 1. Trends

- **AI-generated guidebooks are now common in this category.** Touch Stay generates a guidebook from a listing [source](https://help.touchstay.com/en/articles/15292790-how-to-create-an-ai-generated-guidebook-from-your-airbnb-listing-after-sign-up); ProhostAI generates one on listing import [source](https://prohost.ai/learn/guidebooks/guide/create-guidebook); Enso Connect offers AI per section and an AI places wizard [source](https://help.ensoconnect.com/en/articles/10275554-how-to-create-a-places-guidebook). Starting from a blank guide is becoming the exception.
- **Importing an existing PDF guide is not yet offered,** but is announced: Touch Stay lists it as coming soon [source](https://help.touchstay.com/en/articles/15873428-how-to-import-a-guidebook-from-airbnb-or-booking-com-new-hub).
- **Access codes are moving behind verification and timing.** Hostfully's secure links [source](https://help.hostfully.com/en/articles/3269280-restrict-access-to-your-guidebook), Enso's verified access codes [source](https://help.ensoconnect.com/en/articles/11532320-why-is-the-access-code-missing-from-the-boarding-pass), and Touch Stay's limited-access sections [source](https://help.touchstay.com/article/106-limited-and-unlimited-access-explained) all keep codes from the public view.
- **Telling people which AI service their document goes to** is appearing in upload screens outside travel [Mobbin: Remote](https://mobbin.com/screens/d8a30d6d-a843-4314-b063-f1b1652f0e77).

## 2. Airbnb and Vrbo Terms

You asked whether hosts may copy their own listing text into another product [Q6].

**Airbnb** [terms](https://www.airbnb.com/help/article/2908)
- Hosts are responsible for their content and grant Airbnb a **non-exclusive** licence to it. Because the licence is non-exclusive, a host can very likely reuse their own text elsewhere. The terms do not say so explicitly, so this is an inference (**hypothesis**).
- Automated access is prohibited: the terms say not to use "bots, crawlers, scrapers".

**Vrbo**: read from a third-party copy, [tostracker](https://tostracker.app/document/vrbo), because Vrbo's own page refused the request. **To be checked against vrbo.com before it is relied on.**
- Automated means of reading the site are prohibited.
- Vrbo takes a non-exclusive licence to submitted content and claims no ownership of it.

**What this means for the design:** a host pasting their own listing text falls outside both platforms' scraping clauses, and is very likely permitted given the non-exclusive licences. Fetching listing pages from a link, which you have already ruled out, would conflict with both. Photos were not researched.

## 3. Sending Guide Text to an Outside AI Service

You asked what sending a host's guide text, which may hold door codes, to an outside AI service means for privacy and retention [Q6].

| Provider | Kept by default | Used for training | Zero-retention option | Source |
|---|---|---|---|---|
| Anthropic (Claude API) | Deleted within 30 days; flagged content up to 2 years for policy enforcement | No, without permission | By approval per organisation; newer models require 30-day retention | [1](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention), [2](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data), [3](https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models) |
| OpenAI API | Abuse-monitoring logs up to 30 days | No since March 2023, unless opted in | By approval; not every endpoint | [source](https://developers.openai.com/api/docs/guides/your-data) |
| Amazon Bedrock | Not stored or logged by default; some models may keep data up to 30 days for safety checks unless set to keep nothing | No | Yes, configurable | [1](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html), [2](https://aws.amazon.com/blogs/security/enforce-zero-data-retention-on-amazon-bedrock-with-bedrock-projects-and-service-control-policies/) |
| Google Vertex AI | Caching up to 24 hours unless disabled; abuse logging unless exempted | No, without permission | By approval | [source](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/vertex-ai-zero-data-retention) |

**What this means:**
- In each provider's default setup, a door code sent for reading can sit in the provider's logs for up to about 30 days (**hypothesis** drawn from the policies above).
- Two ways to reduce that: a provider set up to keep nothing, and removing codes from the text before it is sent. The second also fits your decision that codes are confirmed by the host one by one [intent capture Q11] (**hypothesis**).
- Your decision to discard the uploaded PDF [intent capture Q15] covers only the file. The same question applies to pasted text and to what is sent to the AI service; it was raised at the intent review and remains open.

## Assumptions & Open Questions

- Provider policies were read on 2026-10-13 and change often. [assumption]
- Vrbo's terms were read from a third-party copy and need checking against the official page. [assumption]
- Whether the codes in a guide count as personal data under any privacy law that applies to your hosts was not researched. [assumption]
