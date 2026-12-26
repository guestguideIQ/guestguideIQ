# Build, Buy or Partner: Reading a Guide

Upstream: the intent statement (`../intent-capture/intent-statement.md`) and the confirmed answers in `market-research-questions.md`. You asked the research to compare options for the reading itself, turning a PDF or pasted listing text into guide sections, property details and recommendations, and to recommend one [Q5].

Prices are list prices read on 2026-10-13 and change often. Every figure carries a link or is marked **hypothesis**.

## What the App Has Today

The backend has a place for an AI service, used by the guest chat, but no real service is connected: it runs a placeholder that answers nothing. So any option here adds the first live AI service to the product. (Read from the backend source on 2026-10-13.)

## Options

### Option 1: An AI model reads the document directly

- **What it is:** send the PDF or the pasted text to a general AI model and ask it for structured guide content.
- **Handles scanned PDFs:** yes. Claude, for example, reads each page as text and as an image [source](https://platform.claude.com/docs/en/build-with-claude/pdf-support).
- **Limits:** 32 MB and 100 pages per request for Claude (same page).
- **Cost:** roughly 1,500–3,000 input tokens per page. A 20-page guide is about 50,000 input tokens: around $0.01 on the cheapest current Claude model, or around $0.10 on a mid-range one, plus output [pricing](https://platform.claude.com/docs/en/about-claude/pricing). The per-guide figures are estimates (**hypothesis**).
- **Privacy:** the whole document, codes included, reaches the provider. See `market-trends.md` §3.

### Option 2: A document-reading service, plus our own mapping

- **What it is:** a service extracts the text and layout; our own logic, or an AI model, then maps it into guide sections and details.
- **Services and list prices per 1,000 pages:**
  - AWS Textract: about $1.50 for plain text, $50 for forms [source](https://aws.amazon.com/textract/pricing/)
  - Google Document AI: $1.50 basic reading to $30 for custom extraction (from search summaries of [the pricing page](https://cloud.google.com/document-ai/pricing), which did not load)
  - Azure Document Intelligence: about $1.50 to $30, with 500 free pages a month (third-party figures, [1](https://learn.microsoft.com/en-us/answers/a/12439288), [2](https://erpresearch.com/erp-add-ons/ocr/azure-document-intelligence/pricing); the official page did not load)
- **Handles scanned PDFs:** yes, all three.
- **The catch:** these services find text and fields, not the meaning of a house guide. Something still has to decide which paragraph is "check-out" and which is a restaurant tip, which means an AI model or hand-written rules on top (**hypothesis**).

### Option 3: Free text extraction, then an AI model on the text

- **What it is:** a free library pulls the text out of the PDF, and an AI model reads only that text.
- **Libraries:** pdf.js (Apache-2.0) [source](https://npmjs.com/package/pdfjs-dist) and pdfplumber (MIT) read text-based PDFs only. Scanned PDFs need OCR such as Tesseract (Apache-2.0). PyMuPDF is AGPL or paid [source](https://pypi.org/project/PyMuPDF/1.19.6/).
- **Cost:** extraction is free; the AI model reads text only, so it costs less than Option 1 (**hypothesis**).
- **Privacy advantage:** because the text exists on our side first, door codes and passwords can be found and removed **before** anything is sent to the AI service. That fits the per-item confirmation you chose for codes [intent capture Q11] (**hypothesis**).
- **Weakness:** scanned or image-only PDFs need an OCR step, which adds work and is less accurate.

## Comparison

| | Option 1: AI reads the file | Option 2: Reading service + mapping | Option 3: Free extraction + AI on text |
|---|---|---|---|
| Scanned PDFs | Yes | Yes | Only with added OCR |
| Pasted listing text | Yes | Not needed: it is already text | Yes |
| Understands a house guide | Yes | Needs an AI model or rules on top | Yes |
| Codes can be removed before leaving our servers | No | Partly: the reading service still sees them | **Yes** |
| Rough cost per 20-page guide | ~$0.01–$0.10 | ~$0.03–$1.00, plus the mapping step | Under ~$0.05 (**hypothesis**) |
| New outside services | One | Two | One |

## Recommendation

**Option 3, with Option 1 as the fallback for scanned PDFs.** This is a recommendation for the requirements and design stages to confirm, not a decision.

- It is the only option where door codes and passwords can be removed before any text leaves the product. That supports your decision on codes [intent capture Q11] and narrows the open question about what is sent to an outside service.
- Pasted listing text, one of your two sources [intent capture Q9], is already text, so it fits Option 3 directly.
- It is the cheapest per guide, and keeps the product to one new outside service.
- Scanned PDFs are the weak point. Sending only those to Option 1 keeps them working, at the cost of the codes reaching the provider for that minority of guides. How common scanned guides are is unknown.
- Since the product's infrastructure already runs on AWS, a model reached through Amazon Bedrock may be the simplest to connect, and can be set to keep nothing (`market-trends.md` §3). This is for the design stages to weigh (**hypothesis**).

**Not recommended:** Option 2. It adds a second outside service and still needs an AI model to understand the guide, so it costs more for no gain in privacy or quality.

## Assumptions & Open Questions

- How many hosts' guides are scanned rather than text-based is unknown. It decides how much the fallback matters. [assumption]
- The per-guide costs are estimates from list prices and a 20-page guide; real guides were not measured. [assumption]
- How well each option reads real house guides was not tested. A small trial on a few real guides would settle it. [assumption]
