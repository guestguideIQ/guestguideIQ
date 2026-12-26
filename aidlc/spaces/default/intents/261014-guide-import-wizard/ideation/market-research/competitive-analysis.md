# Competitive Analysis: Guide Import Wizard

Upstream: the intent statement (`../intent-capture/intent-statement.md`) and the confirmed answers in `market-research-questions.md` (Q1–Q7).

This is a survey of how comparable products solve the same job, not a market sizing: the feature lives inside an existing product, so the size of the market is not relevant here [Q4]. Evidence comes from Mobbin screens and flows and from the products' own public pages and help docs [Q3]. Every claim below carries a link. A claim that could not be confirmed from a page is marked **hypothesis**.

Research was done on 2026-10-13. Product pages change; anything here should be re-checked before it decides a design.

## 1. Guidebook Products for Short-Term-Rental Hosts

| Product | How existing content comes in | How the host reviews it | Private details (door codes, Wi-Fi) |
|---|---|---|---|
| Touch Stay | Host gives an Airbnb or Booking.com listing link; Touch Stay fetches it and maps name, address, photos, amenities and rules into its own sections. Anything that fits nowhere goes into a new "Added from [property]" section. Importing a PDF is listed as "Coming soon". Re-importing makes a new guidebook rather than updating one. [source](https://help.touchstay.com/en/articles/15873428-how-to-import-a-guidebook-from-airbnb-or-booking-com-new-hub) | A short wizard: review property details (with a warning that the location can import wrongly), choose a content option, wait for generation, fill any missing fields, then review the sections before inviting guests. No comparison with existing content. [source](https://help.touchstay.com/en/articles/15873428-how-to-import-a-guidebook-from-airbnb-or-booking-com-new-hub) | Sections can be hidden until the stay dates plus a lead time [source](https://help.touchstay.com/article/106-limited-and-unlimited-access-explained). Door codes and Wi-Fi passwords can sync in from a property-management tool [source](https://touchstay.com/integrations/guesty?hsLang=en) |
| Hostfully | Pulled from Hostfully's own property-management system. Local recommendations come from Google. No PDF or listing import found. [source](https://www.hostfully.com/property-management-software/features/guidebook-integration/), [source](https://www.hostfully.com/digital-guidebooks/) | Not documented | Whole guidebook or single cards (Wi-Fi, check-in) can be limited to guests with a secure link; check-in text can differ for secure and public viewers [source](https://help.hostfully.com/en/articles/3269280-restrict-access-to-your-guidebook) |
| Enso Connect | Listing data through a property-management connection; an AI prompt per section, and a places wizard that works from the address. No PDF or listing import found. [source](https://help.ensoconnect.com/en/articles/10275554-how-to-create-a-places-guidebook) | Not documented | Access codes shown only after guest verification, with an option to hide lock codes until a set time [source](https://help.ensoconnect.com/en/articles/11532320-why-is-the-access-code-missing-from-the-boarding-pass) |
| ProhostAI | Guidebook generated automatically when a listing is imported [source](https://prohost.ai/learn/guidebooks/guide/create-guidebook) | Edit each section, ask AI per section, preview as a guest (same page) | Nothing found on masking codes |
| WelcomeScreen | Migrates from another provider's guidebook link [source](https://welcomescreen.com/blogs/welcomescreen-guidebook---all-guest-info-in-one-place) | Preview only | Not documented |
| Chekin | Says guidebooks can be imported and exported; source and format not stated [source](https://support.chekin.com/en/guidebooks-optimize-your-guests-experience-chekin-help-center) | Not documented | Guests can be required to meet conditions before access (same page) |
| Duve, Breezeway, YourWelcome | Nothing found on import. Breezeway's guide is built from its own property profile (**hypothesis**, third-party listing only) | Not found | Not found |

**What this shows**
- **No guidebook product documented reading a PDF of an existing guide.** Touch Stay lists it as coming soon.
- **Listing import exists only by fetching a link** (Touch Stay, ProhostAI) or migrating from another provider's link (WelcomeScreen).
- **No product compares imported content item by item against a guide that already has content.**
- **Private details are protected at display time**, by hiding them until the stay or behind guest verification. No product was found that detects door codes inside imported text.

## 2. Property-Management Tools Hosts Use Alongside Airbnb and Vrbo

- Hostaway, Guesty, Lodgify and Hospitable bring listing content in through **Airbnb's official connection**, which is open only to approved software partners. [Hostaway](https://support.hostaway.com/hc/en-us/articles/360052008653-Airbnb-Import-Map-a-listing), [Guesty](https://help.guesty.com/hc/en-gb/articles/9358084353437), [Lodgify](https://help.lodgify.com/hc/en-us/articles/24202461227164), [Hospitable](https://help.hospitable.com/en/articles/17279491-how-to-connect-an-airbnb-account)
- Airbnb allows **one property-management connection per host account**. [Hostaway](https://support.hostaway.com/hc/en-us/articles/360033769574-Airbnb-Connect-to-Airbnb)
- They handle existing data explicitly: Hostaway asks whether to import as a new listing or map to an existing one, and warns re-import can overwrite photos; Guesty warns that Import on an existing listing duplicates it; Hospitable stops syncing a field once it has been edited in Hospitable.
- OwnerRez is reported to import once from the public listing link, without the official connection, and not to import rules or guest instructions. **Partly confirmed**: only a search summary of [its help article](https://www.ownerrez.com/support/articles/listing-content-importing-from-airbnb) could be read, and a [user thread](https://ownerrez.com/forums/general-help/importing-issue-in-airbnb) reports imports failing.

**What this shows:** the reliable route to listing content is the official connection, which a guide product cannot count on. Host-pasted text, the route you chose [Q9 of intent capture], is the realistic one (**hypothesis** drawn from these sources).

## 3. Apps That Turn a Document Into Data a Person Reviews

The pattern is well established outside travel. Seen on Mobbin:

| Pattern | Example | Link |
|---|---|---|
| Document on one side, extracted fields on the other | QuickBooks receipt to draft expense | [screen](https://mobbin.com/screens/4c8f5a77-aa76-44af-8fe7-ca228f1e860e) |
| PDF beside its extracted text, marked "ready for review" | Mistral AI | [screen](https://mobbin.com/screens/c1b3504b-90d4-444c-a5ff-5e681a49891a) |
| A review state before anything is saved | Airwallex | [screen](https://mobbin.com/screens/a24da0ad-cf42-48b8-85d2-33a16e2d37de) |
| A "Confirm details" list, each item editable, then one save | Expensify | [screen](https://mobbin.com/screens/df0930dd-8720-4cd0-8d24-34a77e7c9301) |
| One uncertain value highlighted for checking | GoPay | [screen](https://mobbin.com/screens/465e2773-660b-4a11-b7af-fb9747fef87e) |
| Add, delete or change each extracted item | Splitwise | [screen](https://mobbin.com/screens/ba220c78-9ede-4bd0-ba41-16c6476716fa) |
| Autofilled form with a banner asking for review | Workable | [screen](https://mobbin.com/screens/00d1704f-bc56-4ef5-b337-4da4fbda99cf) |
| Upload step that names the AI provider the data goes to | Remote | [screen](https://mobbin.com/screens/d8a30d6d-a843-4314-b063-f1b1652f0e77) |
| Reading fails, the manual form remains | Employment Hero | [screen](https://mobbin.com/screens/5ac47f72-b3d3-4871-9ad3-023b4f765ff7) |
| Import wizard: upload, map, review values, preview | Attio | [screen](https://mobbin.com/screens/743c9394-4846-4d21-a8ab-c9ac8729ce60) |
| AI import end to end: what will be read, progress, review results | Contractbook | [flow](https://mobbin.com/flows/6a2d0d25-54be-4912-ab73-5b4d77fdd41b) |
| A "don't overwrite" choice for existing values during import | HubSpot | [flow](https://mobbin.com/flows/76a881cf-e903-4eaf-bb60-f7a779cd06c2) |
| Two records side by side, choose a value per field | Salesforce | [screen](https://mobbin.com/screens/eb7abb1d-f6fe-432c-b6f9-495dfdb360af) |
| Merge preview with a per-field choice | Calendly | [screen](https://mobbin.com/screens/9b1906d3-3035-4a74-a7ff-c72606a8bde5) |
| Show only the conflicts, with a control to swap each | Front | [screen](https://mobbin.com/screens/0ecf2195-42d2-4db8-a7c4-46a176759c17) |
| Original and new text side by side, keep one | Semrush | [screen](https://mobbin.com/screens/ed82aafc-c4dc-442d-87fc-359f7347f940) |
| Secret values blurred, revealed on demand | Laravel Cloud, Family, StackAI | [1](https://mobbin.com/screens/01ac98d5-18eb-44e9-8cdf-c6a4a148c332), [2](https://mobbin.com/screens/2f033b35-f60f-4123-b725-d7a36175a042), [3](https://mobbin.com/screens/a7d6a9ce-bdb9-4284-9a06-9f6445749611) |

Mobbin returned no screens from a short-term-rental guidebook app, so the review patterns above are borrowed from other kinds of product.

## 4. Testing the Differentiation Hypothesis

You asked the research to test whether careful handling of private codes and matching to the local place catalogue set this apart [Q7].

| Hypothesis | What the research found | Verdict |
|---|---|---|
| Careful handling of private codes is a differentiator | Competitors protect codes when guests view them (hidden until the stay, behind verification). None was found that detects codes inside imported content and asks the host to confirm each one | **Supported, in the import step specifically.** Protecting codes at display time is table stakes |
| Matching recommendations to the local place catalogue is a differentiator | Hostfully pulls recommendations from Google; Enso generates places from the address. None was found that matches a host's own written recommendations to a curated local catalogue | **Supported, with a caveat:** listing text rarely contains recommendations, so this mostly applies to the PDF route (**hypothesis**) |
| (Not hypothesised) Reading a PDF of an existing guide | No guidebook product documents it; Touch Stay lists it as coming soon | **A likely differentiator for now**, and a window that may close |
| (Not hypothesised) Choosing per item when a guide already has content | No guidebook product was found doing it; property-management and CRM tools do (Hostaway, HubSpot, Salesforce) | **A differentiator in this category**, with well-tested patterns to borrow |

**Table stakes,** expected by anyone who has used a comparable import: a review step before anything goes live; each extracted item editable; a fallback to manual entry when reading fails; and private details hidden from guests until they need them.

## Assumptions & Open Questions

- Product capabilities were read from public help pages on one day. Products not documenting something may still do it. [assumption]
- The claim that hosts may reuse their own listing text rests on the platforms granting only a non-exclusive licence (see `market-trends.md`), not on an explicit statement. [assumption]
- Reuse of listing **photos** was not researched. [assumption]
