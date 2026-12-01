# DevilishDagon — Projects & experiments

DevilishDagon is an alias I use for privacy reasons.

**[Explore the portfolio](https://devilishdagon.github.io/portfolio/)** · [GitHub profile](https://github.com/DevilishDagon)

36 projects, including 10 detailed case studies. The directory covers 24 GitHub repositories plus local projects. Private application source stays private. Latest substantive source review: 2026-12-01.

Every gallery image has a type, date and caption. Real screenshots, fictional-data demonstrations, original artwork, diagrams and retained documentation previews are distinguished. See [image provenance](CAPTURES.md).

## Selected work

- [Metis](https://devilishdagon.github.io/portfolio/#project=metis) — A personal companion that carries context into everyday action.
- [Mnemosyne · The Long Way Home](https://devilishdagon.github.io/portfolio/#project=mnemosyne) — A persistent memory and operating system for a living campaign.
- [XBNL Performance Dashboard](https://devilishdagon.github.io/portfolio/#project=kpi-dashboard) — From scattered operational sources to a readable performance workspace.
- [SheetParcel · Price Sheets](https://devilishdagon.github.io/portfolio/#project=sheetparcel) — Customer prices, photo catalogues and order sheets from spreadsheet data.
- [SheetParcel · Collect](https://devilishdagon.github.io/portfolio/#project=sheetparcel-collect) — One client checklist for content, files and approval.
- [Contractstudio](https://devilishdagon.github.io/portfolio/#project=contractstudio) — Maintenance contracts, assembled with care.
- [Cerberus · Pico Desk Companion](https://devilishdagon.github.io/portfolio/#project=cerberus) — Three heads, a little personality, and no chores.
- [Pico OLED Companion](https://devilishdagon.github.io/portfolio/#project=pico-display) — A tiny display with a useful sense of time.
- [Pico Living World · Lite](https://devilishdagon.github.io/portfolio/#project=pico-living-world) — A small simulated world on a 128 × 64 OLED.
- [Hades Remote](https://devilishdagon.github.io/portfolio/#project=hades-remote) — A theatrical animation, delivered through a controlled device channel.

## Project directory

## Metis

Metis connects conversation, planning, personal memory and everyday follow-through in a native iPhone workspace. It combines reviewable actions, ongoing chats, opt-in check-ins and a Workshop for small creative experiments, with a Python service that preserves context and distinguishes confirmed results from pending work.

**Type:** Personal companion · native iOS + Python backend · **Technologies:** SwiftUI, Python, Flask, SQLite, HealthKit, EventKit

Source reviewed: 2026-11-25.

### The problem

Useful personal context is scattered across conversations, calendars, reminders and separate planning tools. Metis connects those pieces while keeping the owner in control of what becomes a saved fact, an agreed follow-up or an applied change. The companion also makes room for ordinary conversation: sharing a thought does not need to become a task, a coaching exercise or a question that demands an answer.

### A workspace for everyday life

Today presents a small selection of relevant items with distinct completion, snooze and hide actions. Plan connects appointments, people, commitments and projects. Ask keeps ongoing conversations; Care groups health and medication tools; Me brings together configurable cards and the feature library. The activity workspace exposes action receipts and pending approvals, while resumable plans and an offline queue make interrupted work visible instead of silently treating it as finished.

### Conversation that can continue

Chats remain available until dismissed or closed. Related alerts reuse a conversation for the same source, while greetings and observations stay separate from questions awaiting replies. Server alerts receive chat copies when due and allowed; local iPhone alerts are mirrored only after the app observes delivery or a tap. iOS may not expose an alert dismissed before the app sees it, so the system does not invent delivery from a schedule. Replying does not itself complete a reminder or record a dose: explicit requests still use the normal tool and receipt rules.

### Memory and follow-up by agreement

Short ongoing stories and their check-ins require agreement, with separate controls to inspect, correct, cancel or forget them. Tone preferences and shared jokes are reviewable; temporary context expires instead of becoming a lasting assumption. Casual messages respect quiet hours, opt-outs, activity safeguards and a shared daily budget. A genuine unanswered starter may receive one bounded follow-up in its original chat; bare greetings do not. Pausing casual check-ins does not silently disable task or medication reminders.

### A Workshop for curiosity

Workshop creates small ecosystems, cellular automata, fixed-answer mysteries and generated artwork through bounded engines. Generation produces validated experiment data rather than arbitrary executable code. Owners can create or revise an experiment from the interface or chat, preserve earlier versions and save play state. Independent daily exploration and sharing recent chat context are separate opt-ins, initially disabled. Daily build/image limits, cancellation checks, owner-scoped storage and explicit retry after uncertain failures bound the work. These are creative toys, not scientific models.

### Recognizing a stop on iPhone

With place recognition enabled, the phone can look up a likely venue after a stop. Saved places take priority. If nearby businesses are too close to distinguish, the phone can use a neighborhood or city. A separate sharing setting lets a location-dependent chat question use that name. An unsaved stop by itself creates no visit-history entry or notification.

### Implementation and current limits

SwiftUI connects to a Flask service backed by SQLite. Persistent request identifiers and revision checks protect retries and reviewed mutations. The November performance work moves EventKit work off the UI actor, shares overlapping refreshes, batches draft persistence and stops unnecessary polling and animation. The experimental SceneKit World was removed from the current iPhone app; Workshop remains. The 12 November release record reports 85 passing native simulator tests and an internal TestFlight build in Testing. That record and the native test renders do not establish physical-phone speed, current notification delivery or current account/service health. Health and Finance remain personal organizational tools.

**Capabilities**

- Today, Plan, Ask, Care and a customizable Me overview
- Persistent conversations with source-linked notification replies and explicit reply intent
- Permission-based stories, editable preferences and bounded casual check-ins
- Reviewable calendar/project actions, durable receipts and offline recovery
- Activity history, resumable plans and usage visibility
- Workshop experiments with validated data, opt-in exploration and daily limits
- HealthKit, medication and Finance workspaces with unavailable-data states

[Open project details](https://devilishdagon.github.io/portfolio/#project=metis)

Me, Workshop and Today are original native SwiftUI simulator renders from 12 November 2026, checked against the test attachment manifest. They show unpaired/default or starter fixtures and are not physical-phone captures. The retained Customize Me render keeps its 14 October date; the explanatory diagrams keep their 27 October creation dates. No retired World view is presented as current.

![Metis: Me overview from the 12 November simulator suite: Workshop is available and personal data is unavailable in the unpaired fixture.](assets/screenshots/metis-me-native-2026-11-12.png)

*Native UI test render · 2026-11-12. Me overview from the 12 November simulator suite: Workshop is available and personal data is unavailable in the unpaired fixture.*

![Metis: Workshop with the two labelled starter experiments in a native simulator fixture. No live generated or personal content.](assets/screenshots/metis-workshop-native-2026-11-12.png)

*Native UI test render · 2026-11-12. Workshop with the two labelled starter experiments in a native simulator fixture. No live generated or personal content.*

![Metis: Today in an unpaired simulator fixture, showing stale-data and unavailable-selection states rather than personal records.](assets/screenshots/metis-today-native-2026-11-12.png)

*Native UI test render · 2026-11-12. Today in an unpaired simulator fixture, showing stale-data and unavailable-selection states rather than personal records.*

![Metis: Core native app areas and the supporting service, diagrammed 27 October. Diagram, not an app screenshot.](assets/screenshots/metis-current.svg)

*Architecture diagram · 2026-10-27. Core native app areas and the supporting service, diagrammed 27 October. Diagram, not an app screenshot.*

![Metis: A proposed change passes through review, durable receipts and a guarded result. Diagram, not an app screenshot.](assets/screenshots/metis-actions.svg)

*Workflow diagram · 2026-10-27. A proposed change passes through review, durable receipts and a guarded result. Diagram, not an app screenshot.*

![Metis: Customize Me rendered by the native SwiftUI test suite with default layout settings. Historical simulator test render; no personal records are shown.](assets/screenshots/metis-customize-native-2026-10-14.png)

*Native UI test render · 2026-10-14. Customize Me rendered by the native SwiftUI test suite with default layout settings. Historical simulator test render; no personal records are shown.*

## Mnemosyne · The Long Way Home

Mnemosyne is the assistant-DM, archivist and railway bot behind The Long Way Home, an asynchronous Discord roleplaying campaign. It connects original scene evidence, a human-maintained Obsidian vault and persistent runtime state, while separating private preparation from player-facing information.

**Type:** Private application · **Technologies:** Python, Discord.py, SQLite

Source reviewed: 2026-11-09.

### The challenge

A long-running asynchronous campaign accumulates more than lore: there are conversations, character beliefs, unfinished scenes, travel constraints and private plans. Mnemosyne helps the DM recover the right context without flattening uncertainty or treating every statement as an objective fact. Original attribution and the distinction between evidence and suggestion are central to the design.

### A workspace for the DM

The private DM desk supports questions, scene preparation, recall and continuity checks. Ongoing writing projects can retain alternatives, accepted lines and revisions across restarts. A briefing surfaces a small set of material items, while an inbox holds drafts and suggestions for review. Approving a draft does not automatically publish roleplay, and generated ideas do not become canon on their own.

### Memory with boundaries

Discord ingestion follows the configured RP watchlist and keeps child threads as separate scenes. Reconciliation can recover missed messages, while source links preserve a route back to the original evidence. SQLite holds runtime state and the Obsidian vault remains the human-readable knowledge base. Player retrieval checks access, private thread evidence is excluded from public boards, and secret material stays outside player-facing outputs. Recent parser work accepts absent optional scene lists without dropping queued evidence, so incomplete analysis can still retain its source context for later processing.

### Beyond conversation

The same project runs deterministic campaign services: railway displays, a live-map overlay, travel context and the day/night cycle. This combination makes it a substantial systems project as well as a narrative tool. The image gallery includes the current map asset and an architecture diagram, not private Discord conversations or unreleased campaign secrets. The map is project artwork retained from September, reviewed again for this update.

### Reliable background work

Recent reliability work makes scheduled public cards quieter and safer to recover after a restart. Publication is serialized for each output, and recent bot-authored dated headings are checked before a card is sent. If that history cannot be checked, the post waits instead of risking a duplicate. Recovery considers only the current due cycle and disables mentions. AI tasks also share a bounded cooldown when provider credits are exhausted, leaving evidence queued for a later recovery probe. These are source-verified safeguards; this portfolio review does not certify current service health, account credit availability or successful publication of a particular post.

**Capabilities**

- Discord scene and thread archival with original evidence links
- Private research, preparation, recall and continuity checks
- Persistent creative projects, alternatives, revisions and editorial preferences
- Railway schedules, map overlays and day/night displays
- Approval queues for suggestions and NPC drafts
- Audience-aware retrieval and controlled vault synchronization
- Quiet scheduled cards with restart duplicate checks and bounded AI-credit recovery

[Open project details](https://devilishdagon.github.io/portfolio/#project=mnemosyne)

Original campaign railway artwork plus a public-safe architecture diagram. No private roleplay, player messages or DM secrets are shown.

![Mnemosyne · The Long Way Home: Current campaign railway map asset; original artwork dated 1 September 2026.](assets/screenshots/mnemosyne-map.png)

*Project artwork · 2026-09-01. Current campaign railway map asset; original artwork dated 1 September 2026.*

![Mnemosyne · The Long Way Home: Archive, private preparation and public outputs remain separate. Diagram, not a Discord screenshot.](assets/screenshots/mnemosyne-system.svg)

*Architecture diagram · 2026-10-27. Archive, private preparation and public outputs remain separate. Diagram, not a Discord screenshot.*

## XBNL Performance Dashboard

A private Xylem dashboard spanning ten business sectors, with source-backed maintenance, sales and project reporting. It combines XDM, Archie and Oracle Primavera Cloud workflows, record exploration, workbook intake and explicit coverage and freshness states in a responsive interface.

**Type:** Private operational dashboard · **Technologies:** JavaScript, Cloudflare Workers, D1 / SQLite, XDM, Archie

Source reviewed: 2026-12-01.

### The problem

Business reporting spans maintenance records, CRM activity, quotations and workbook definitions. A useful dashboard needs to make those sources easier to navigate without silently inventing missing measures or confusing a raw record count with a business outcome. The project therefore treats source scope, definitions and freshness as part of the product.

### The workspace

The interface has a sector sidebar, report tabs and a keyboard-accessible finder. Maintenance views combine scoped totals with an interactive status chart and a searchable record explorer. Related work covers sales activity, quotations, follow-ups, restwork and workbook-backed reporting. The project department now has dedicated Oracle Primavera Cloud lead-time and workload views, while earlier Archie reports remain reachable. Appearance settings and responsive layouts support desk and mobile use.

### Data integrity

Read-only XDM and Archie adapters feed stored snapshots. Maintenance totals use the defined managed-contract scope; records needing a responsibility review are kept separate from the headline KPI. Partial or failed refreshes do not replace the last complete snapshot. Missing inputs remain visible as unavailable. Filtering, sorting and export operate on the selected saved population, with CSV formula protection and context retained in exports.

### Reliable source refreshes

Large Archie archives advance through bounded serial batches and a complete verification pass before publication. Recent work groups compact project pages into bounded detail exports while retaining exact membership checks and atomic page checkpoints. Transport failures preserve completed staging work for a later retry; failed validation keeps the previous published snapshot. Active imports can continue without restarting simply because their initial start time is old. Report filters, pages and the active source view remain stable while background reads finish.

### Preparing workbook intake

The November source adds a dashboard-owned path for report workbooks arriving through Outlook. A Microsoft Graph adapter selects messages by configured sender and subject, checks attachment names and stages matching Excel files in private storage. Protected status, synchronization and attachment endpoints expose progress without changing existing KPI values. Bounded reads, a shared synchronization lock and content hashes support controlled intake. This is a prepared integration: it remains disabled until its application identity, mailbox filters and storage are configured. Workbook-to-KPI mapping and a host timer are still required before unattended reporting is complete. The existing fictional-data screenshots show the reporting interface, not an active mailbox connection.

### Project timing and workload

The current project workflow separates scheduled lead time from actual delivery time. Both start from the agreed order date; the actual series additionally requires a completed delivery activity and a valid actual-finish date. Each graph has its own sample size and exclusions, and an empty actual series stays unavailable. Monthly workload includes current projects across their overlapping months and repeats the full contract amount in each active month. That is a workload view, not monthly revenue; historical months are explicitly reconstructed from current project state. Ambiguous or missing dates remain in review rather than becoming invented values.

### Values and workbook boundaries

Restwork can show linked whole-report values, counting each report once across open and completed-only groups. These values are not task-specific costs or confirmed revenue, and missing amounts make the affected aggregate unavailable. A separate admin-only intake panel reads an explicitly selected local workbook, including a OneDrive-synced copy, or accepts a manual download. It retains a private copy for later mapping and stops rereads after errors. This does not establish direct Teams cloud access or a completed KPI importer. The retained fictional-data screenshots predate these new views; no production records or connector sessions were used to refresh this portfolio.

### Keeping the current report during a call

A shared display can rotate through selected reports. When a selected colleague appears busy or on a call in the queue data, the availability view shows who else can take a call. It counts each available person once across reporting queues. Stale queues carry a freshness notice. The display waits for distinct fresh readings before it clears an interruption, then resumes the report that was on screen. Detection depends on the status changes the phone system exposes.

**Capabilities**

- Ten sectors with report tabs and a keyboard-accessible finder
- Scoped maintenance totals with interactive status exploration
- Quotation, sales, follow-up and lead-time views
- Search, filters, pagination and formula-safe CSV exports
- Complete-snapshot publication and source freshness states
- Responsive navigation, dark mode and a separate fictional-data demo
- Fair source refresh scheduling and retained lead-time filters, pages and active views
- Protected Outlook workbook intake with explicit configuration and mapping prerequisites
- Separate scheduled and actual project lead times with independent coverage
- Monthly project workload with explicit reconstructed-history and valuation rules
- Restwork report values counted once, with missing-value coverage
- Admin-only local workbook intake for synced or manually downloaded Teams files
- Report rotation with a phone queue availability view

[Open project details](https://devilishdagon.github.io/portfolio/#project=kpi-dashboard)

The maintenance and report-finder captures retain their 27 October 2026 dates; the lead-time view retains 2 November. All use isolated fictional fixtures with employee names and internal links removed. They illustrate the earlier reporting interface and do not show the November OPC, linked-value or Teams-intake views. Current screenshots of those newer views are not yet available. The December availability capture uses an isolated fixture with fictional queues and no service connection.

![XBNL Performance Dashboard: Maintenance interface captured 27 October with fictional totals and no live connectors.](assets/screenshots/xbnl-current-1.jpg)

*Application screenshot · 2026-10-27. Maintenance interface captured 27 October with fictional totals and no live connectors.*

![XBNL Performance Dashboard: Report finder captured 27 October; isolated fictional fixture representing the report set at that date.](assets/screenshots/xbnl-current-2.jpg)

*Application screenshot · 2026-10-27. Report finder captured 27 October; isolated fictional fixture representing the report set at that date.*

![XBNL Performance Dashboard: Project lead-time report from the 29 October frontend, captured locally with fictional project dates and totals. No source accounts or live records are connected.](assets/screenshots/xbnl-lead-times-2026-11-02.jpg)

*Application screenshot · 2026-11-02. Project lead-time report from the 29 October frontend, captured locally with fictional project dates and totals. No source accounts or live records are connected.*

![XBNL Performance Dashboard: Queue availability rendered from the dashboard interface on 1 December with two fictional queues and four example agents.](assets/screenshots/xbnl-availability-2026-12-01.jpg)

*Application screenshot · 2026-12-01. Queue availability rendered from the dashboard interface on 1 December with two fictional queues and four example agents.*

## SheetParcel · Price Sheets

SheetParcel Price Sheets turns Excel and CSV data into branded customer PDFs, photo catalogues and printable or fillable order sheets. It supports prepared rows or separate product and customer lists, applies supplied pricing rules, and processes the documents locally in the browser or its downloadable offline edition.

**Type:** Released offline utility + public demo · **Technologies:** JavaScript, SheetJS, jsPDF

Source reviewed: 2026-11-09.

### The job it replaces

Suppliers already keep product information and customer prices in spreadsheets, but turning those records into separate, presentable documents often means repeating the same formatting work. Price Sheets focuses on that handoff: a customer receives a clear branded document containing the products and prices intended for them. The same data can now produce a photo catalogue or an order sheet, reducing the need to maintain a second document when the catalogue changes.

### Two import workflows

Users can start with prepared customer/product rows or import separate product and customer tables. The catalogue workflow joins exact product codes and customer identifiers; an optional assignment table selects products and supplies per-product discount overrides or fixed net prices. The interface makes column mapping explicit and checks missing identifiers, duplicate keys and ambiguous inputs before export. The fictional example demonstrates several customers and pricing rules so users can inspect the result before supplying their own files.

### From catalogue to order sheet

Local PNG or JPEG files are matched to product codes by filename, resized on the device and placed into the PDF. A net-only layout omits the list-price and discount columns when only the customer price should be visible. Order sheets can contain blank quantity boxes for handwriting or fillable PDF fields for typing in a compatible reader. The fillable fields are independent entries: they do not calculate totals, check stock, submit an order or send a message. Users save the completed PDF and return it through their usual workflow.

### A local document pipeline

Spreadsheet parsing, validation, pricing, image preparation and PDF generation run on the device. The purchased edition is a standalone HTML application; using it requires no server account. Branding and column setup can be saved for the next import without storing customer rows or product photos. The public demo previews the example customers and exports the first customer with a demo footer, while the paid edition packages the full batch as named PDFs in a ZIP.

### Current scope

The November 1.1–1.3 work expands the original price-sheet utility into catalogue and quantity-form workflows. A separate free maker handles simpler price lists, and the public site includes fictional examples and preparation guidance. Price Sheets still does not calculate VAT, issue invoices, synchronize stock or provide an online ordering backend. SheetParcel Collect, presented separately, is a hosted client-content service; its storage and account model should not be confused with this offline document tool.

**Capabilities**

- Prepared-row import or separate product, customer and optional assignment lists
- Exact customer/SKU matching with discounts, per-product overrides and fixed net prices
- Saved branding and column setup without retaining imported rows or product photos
- SKU-matched local photos and net-only customer layouts
- Printable quantity boxes or fillable PDF fields without automatic totals or submission
- English/Dutch layouts, customer preview and complete-batch ZIP export
- Public fictional-data demo and a separate free price-list maker

[Open project details](https://devilishdagon.github.io/portfolio/#project=sheetparcel) · [Visit project](https://sheetparcel.com)

Original 4 November 2026 assets: the working public demo with fictional separate-list data, a rendered sample photo order sheet, and a saved fillable PDF example. PDF previews are document output, not application or device screenshots. These retained captures keep their original dates.

![SheetParcel · Price Sheets: Public demo showing the separate product/customer-list workflow with bundled fictional records.](assets/screenshots/sheetparcel-catalog-demo-2026-11-04.png)

*Application screenshot · 2026-11-04. Public demo showing the separate product/customer-list workflow with bundled fictional records.*

![SheetParcel · Price Sheets: Original rendered example PDF with fictional supplier, product artwork, net prices and printable quantity boxes.](assets/screenshots/sheetparcel-photo-order-2026-11-04.png)

*PDF output preview · 2026-11-04. Original rendered example PDF with fictional supplier, product artwork, net prices and printable quantity boxes.*

![SheetParcel · Price Sheets: Retained saved-PDF example with typed quantities 12 and 24. This is document output, not an ordering service.](assets/screenshots/sheetparcel-fillable-order-2026-11-04.png)

*PDF output preview · 2026-11-04. Retained saved-PDF example with typed quantities 12 and 24. This is document output, not an ordering service.*

## SheetParcel · Collect

Collect is a hosted workspace for freelancers and small studios waiting on client content. Owners organize requests for text, files and links, share a private client checklist, review each submission and track what still needs attention. Clients can save drafts and return without creating an account.

**Type:** Hosted product + public fictional walkthrough · **Technologies:** React, TypeScript, Cloudflare Workers, D1 / SQLite, Object storage

Source reviewed: 2026-11-09.

### The problem

Website and brand projects often stall while copy, logos, photos and feedback arrive across email threads and shared folders. Collect gives that waiting work a visible structure. Each request has instructions, an answer type and a status, so a client can see the next useful action and a studio can distinguish missing content from content that is ready for review.

### The client and studio workflow

The owner starts from a built-in checklist or a saved template, arranges the requests and shares a private project link. Clients use that link without signing up, save text drafts, upload files or provide shared links, and submit items individually. The studio approves each item or returns it with a review note. Saved templates reuse only the request definitions and order; customer details, answers and files are excluded. Requests containing client work cannot be silently rewritten as if they were empty.

### How it is built

A React interface connects to server-side routes for owner and guest operations. Relational records track projects, request items, review history, entitlements and email jobs; object storage holds uploaded files. Owner access is scoped to the signed-in workspace, while client links use project-specific tokens that the owner can replace. Input, file-size and file-type checks bound what the service accepts. Archiving closes the client link, while deletion and export remain separate actions.

### Follow-up with limits

The reminder workflow considers missing drafts and items returned for changes, excluding submitted work waiting for the studio and approved items. Its three-day spacing and five-reminder limit keep follow-up bounded; clients can pause project emails. A claimed delivery job records an acknowledgement before it is treated as sent. An uncertain provider result is held for review rather than automatically resent. These are source-verified behavior and safeguards, not a claim that a particular customer email was delivered during this portfolio review.

### Current scope

Collect is a hosted subscription product with an owner workspace and a public fictional walkthrough. The walkthrough demonstrates submission and review locally in the page, without uploading client content or sending mail. Live projects store content on the service, so the offline privacy model of Price Sheets does not apply. Anyone holding a client link can use it, and shared-folder permissions remain the responsibility of the external storage service. The portfolio images show the public landing page and original launch artwork; they do not expose an owner workspace or customer project.

**Capabilities**

- Text, file and shared-link requests with saved client drafts
- Item-by-item submission, approval and changes requested
- Reusable checklist templates that exclude client replies and files
- Replaceable private client links, archiving, exports and deletion controls
- Bounded reminders for missing or returned work, with client pause controls
- Delivery tracking and explicit uncertainty handling for email jobs

[Open project details](https://devilishdagon.github.io/portfolio/#project=sheetparcel-collect) · [Visit project](https://sheetparcel.com/collect)

Original assets dated 4 November 2026. The landing-page screenshot contains a deliberately illustrative fictional client checklist. The launch graphic incorporates that same website capture and is labelled promotional artwork. Neither image is a capture of a live customer workspace.

![SheetParcel · Collect: Public Collect landing page; the checklist inside the page is an illustrative fictional example.](assets/screenshots/sheetparcel-collect-website-2026-11-04.png)

*Website screenshot · 2026-11-04. Public Collect landing page; the checklist inside the page is an illustrative fictional example.*

![SheetParcel · Collect: Original promotional graphic incorporating the public landing-page capture. Artwork, not a client-workspace screenshot.](assets/screenshots/sheetparcel-collect-launch-2026-11-04.jpg)

*Original launch artwork · 2026-11-04. Original promotional graphic incorporating the public landing-page capture. Artwork, not a client-workspace screenshot.*

## Contractstudio

Contractstudio is a guided Dutch workspace for assembling maintenance agreements. Five steps connect customer details, maintenance scope, optional services, pricing and review to the same paginated document model used for the live preview and PDF export.

**Type:** Browser prototype · fictional examples · **Technologies:** JavaScript, PDF-lib, HTML/CSS

Source reviewed: 2026-10-27.

### A document workflow with rules

A maintenance agreement is more than a collection of form fields. The selected maintenance work, service coverage, quantities and conditions must agree with the wording and prices in the final document. Contractstudio makes that assembly process visible through a guided editor and a page-by-page preview.

### What the user controls

The five-step flow moves from customer and project information to maintenance, a service menu, prices and a final review. Optional services cover cleaning, connectivity, breakdown arrangements, supervision, response terms and planned overhaul. Services can be priced individually or covered by an annual package, with schedules and coverage requirements recorded alongside them.

### One model for preview and export

A normalized contract object feeds a shared document drawing model. The browser renders that model as SVG for the live preview and as a vector PDF with embedded fonts for export. Conditional content follows the selected scope, and integer-cent calculations keep the document totals consistent with the editor. Missing prices are not silently treated as zero.

### Honest prototype boundaries

Incomplete service terms produce an explicitly marked concept with open points and no signature block. The prototype uses fictional customer data, stores entries only in page memory and has no live business-record integration. Portfolio captures also substitute invented tariffs. Final source ownership, approved pricing rules, persistence and access control remain requirements for a production rollout.

**Capabilities**

- Five-step customer, maintenance, service, pricing and review workflow
- Optional service menu with schedules and coverage requirements
- Separate service pricing or a fixed annual package
- Shared drawing model for SVG preview and vector PDF export
- Conditional clauses, NEN scope and installation terms
- Concept documents with explicit open points when terms are incomplete

[Open project details](https://devilishdagon.github.io/portfolio/#project=contractstudio)

Current local prototype captured 27 October 2026. Fictional customer information and invented tariffs were used in the capture copy. The production source was not modified.

![Contractstudio: Customer editor and live PDF preview with fictional customer data and invented tariffs.](assets/screenshots/contractstudio-current-1.jpg)

*Application screenshot · 2026-10-27. Customer editor and live PDF preview with fictional customer data and invented tariffs.*

![Contractstudio: The current service-menu workflow in the isolated prototype.](assets/screenshots/contractstudio-current-2.jpg)

*Application screenshot · 2026-10-27. The current service-menu workflow in the isolated prototype.*

## Cerberus · Pico Desk Companion

A procedural three-headed pixel companion for the Pico OLED. A small Windows helper sends coarse local activity states over USB, allowing the firmware to react with curiosity, play, rest and occasional surprises without recording what the person is doing.

**Type:** Packaged prototype · hardware validation pending · **Technologies:** MicroPython, Python, USB serial, SSD1309 OLED

Source reviewed: 2026-10-27.

### The idea

Cerberus turns the existing Pico display into a small desk companion. The three heads have different reactions, but there is no feeding system, streak, health bar or obligation to look after it. The experience is intended to be enjoyable background company rather than another task to maintain.

### Procedural character

The 1.0.0 package combines 48 behaviors and events with three leading heads and four reaction styles, yielding 576 choreographed variants. Episodes have an arrival, reaction and resolution. Random quiet gaps, cooldowns and recent-action avoidance keep the display from repeating one animation on a rigid timer. Sleep narrows the repertoire, and returning from a break can trigger a greeting.

### Privacy by construction

A local Windows helper uses idle-time information to estimate broad active and resting states, then sends a small mood/focus message over the existing USB serial connection. It does not transmit typed text, application names, screenshots, URLs or browsing history. Reading or watching a meeting can resemble inactivity, so this is a coarse interaction cue rather than productivity measurement.

### Current state

The latest available package and original animation assets are version 1.0.0 from 21 October 2026. The host rendering and package work were validated separately from physical hardware. The gallery contains the actual behavior sheet and firmware-rendered animation; it does not imply that a Pico was connected or updated during this portfolio refresh.

**Capabilities**

- 48 behaviors × 3 leading heads × 4 reaction styles
- Coarse local activity and break awareness
- Random quiet gaps and recent-action avoidance
- Sleep and return greetings without persistent care tasks
- Local-only pet mode with no app names, keystrokes or browsing history

[Open project details](https://devilishdagon.github.io/portfolio/#project=cerberus)

Original 1.0.0 behavior sheet and firmware-rendered GIF, produced 21 October 2026 and reviewed 27 October. These are rendered assets, not device photographs.

![Cerberus · Pico Desk Companion: Behavior sheet from the original 1.0.0 package.](assets/screenshots/cerberus-behaviors.png)

*Firmware-rendered artwork · 2026-10-21. Behavior sheet from the original 1.0.0 package.*

[View animation](assets/screenshots/cerberus-animation.gif)

*Firmware animation · 2026-10-21. Original procedural animation preview. Motion can be enabled in the gallery.*

## Pico OLED Companion

A Raspberry Pi Pico 2 W and monochrome OLED project that makes small pieces of desktop information visible on a dedicated physical display. The firmware combines quota/status pages, a local clock and solar information with USB-assisted recovery and explicit stale or unavailable states.

**Type:** Hardware project · **Technologies:** MicroPython, Pico 2 W, OLED

Source reviewed: 2026-11-09.

### A glanceable physical interface

The aim is to put compact, useful information on a small desk display without turning it into another full application window. MicroPython firmware drives a 128 × 64 monochrome OLED, balancing large readable values with secondary context. Different pages serve quota/status, time and solar information.

### Resilience on constrained hardware

The project includes USB helper and recovery workflows alongside standalone network behavior. Missing or expired data is treated as unavailable or stale instead of becoming a false zero. Firmware packages are staged and verified during installation, and saved device configuration needs to survive updates. The compact monochrome layout prioritizes the current value and its freshness, with secondary information placed on separate pages.

### A growing hardware platform

Later work builds on the same Pico and OLED setup for a local activity-reactive Cerberus companion, presented as its own project in this portfolio. That makes the original display a platform for both practical telemetry and playful interaction. The two projects have different data paths: a local pet mode does not imply that every quota-display mode is offline. Pico Living World extends this hardware family with an autonomous ecosystem and its own performance-focused firmware, also presented separately.

### What the pictures prove

The retained display images were rendered by the firmware tooling on 30 September 2026. They show the original page designs and are labelled historical firmware previews. They are not new device photographs, evidence of today’s account allowance, or proof that the latest package has been installed on connected hardware.

**Capabilities**

- Allowance telemetry with unavailable-data states
- Solar and clock display layouts
- Local setup and USB recovery tools

[Open project details](https://devilishdagon.github.io/portfolio/#project=pico-display)

Historical firmware-rendered previews from 30 September 2026, reviewed for this update. No recent physical-device photograph is available. See Cerberus for the newer companion artwork.

![Pico OLED Companion: Firmware-rendered preview · not a device photograph](assets/screenshots/pico-display-1.png)

*Firmware preview · 2026-09-30. Firmware-rendered preview · not a device photograph*

![Pico OLED Companion: Firmware-rendered preview · not a device photograph](assets/screenshots/pico-display-2.png)

*Firmware preview · 2026-09-30. Firmware-rendered preview · not a device photograph*

## Pico Living World · Lite

An autonomous people-and-animal simulation for the Pico 2 W, built around survival, local trade, shelters, farming, roads and bridges. The 2.4.1 Lite package reduces expensive background work and fixes movement continuity while retaining compatibility with existing world saves.

**Type:** Packaged firmware · physical-device validation pending · **Technologies:** MicroPython, Pico 2 W, SSD1309 OLED, Python

Source reviewed: 2026-11-09.

### A world that keeps moving

Living World uses the same small Pico and OLED platform for a different purpose: an autonomous landscape rather than a status display or a single pet. People and animals pursue needs, interact locally and change the environment through construction, farming and travel. A moving camera gives a small viewport into the larger world, with carried items and construction stages represented by compact monochrome sprites.

### Making the workload fit

The Lite branch reduces the amount of work performed between display updates. Simulation advances in slices for the environment, civic maintenance and individual creatures, allowing the main loop to service the display and USB between slices. Full work planning is limited per tick and pathfinding has a bounded search budget. The tradeoff is explicit: long detours can fail, and optional culture, advanced technology, expeditions, automatic city planning and new distant missions are removed from the active simulation.

### Movement and persistence

Version 2.4.1 fixes a backward-jumping regression by moving each character from its last displayed position rather than replaying an old tile whenever the shared animation phase wraps. The bounded position cache affects rendering only and stays out of saved simulation state. Existing map dimensions, people, structures and inventories remain compatible. Two alternating checksummed save slots and recovery tools are retained, while periodic automatic checkpoints are removed to avoid recurring flash pauses.

### Current package and limits

The 4 November package includes installation, status, preview, explicit-save and recovery tools. Users must save before disconnecting power or accept returning to the last checkpoint; a manual save can still pause the simulation. Host tests and cross-compilation are documented for this package, but Pico heap usage and frame timing still require physical-device checks. The gallery was rendered on 9 November from an isolated unmodified firmware copy and a fresh seeded world. It shows actual rendering output, not a connected display or a performance benchmark.

**Capabilities**

- Persistent people, animals, needs, local social activity and trading
- Shelters, farming, mining, roads, bridges and visible construction stages
- Sliced simulation work with bounded planning and pathfinding
- Continuous displayed movement across simulation slices
- Manual checkpoints with two checksummed recovery slots
- Desktop preview and packaged installation, status and recovery tools

[Open project details](https://devilishdagon.github.io/portfolio/#project=pico-living-world)

Offscreen renders made 9 November 2026 from the original 2.4.1 Lite firmware and a fresh seed-42 world, at ticks 500 and 1600. Native 128 × 64 output is enlarged with nearest-neighbour sampling. No personal saved world, account or physical device was used.

![Pico Living World · Lite: Seed-42 world at tick 500, rendered by the 2.4.1 Lite drawing code. Not a device photograph.](assets/screenshots/pico-living-world-500-2026-11-09.png)

*Firmware render · 2026-11-09. Seed-42 world at tick 500, rendered by the 2.4.1 Lite drawing code. Not a device photograph.*

![Pico Living World · Lite: The same seeded world at tick 1600 with the firmware camera and movement renderer. Not a hardware timing test.](assets/screenshots/pico-living-world-1600-2026-11-09.png)

*Firmware render · 2026-11-09. The same seeded world at tick 1600 with the firmware camera and movement renderer. Not a hardware timing test.*

## WK-RC05 Auto Trainer

A public extension of Rob Kaltenbach’s MIT-licensed IR Remote Trainer for Flipper Zero. DevilishDagon’s WK-RC05 branch adds a timed scan, manual response marking, effect review, progress persistence and CSV/remote export. The operator observes the appliance; the app does not automatically detect its response.

**Type:** Public fork extension · hardware validation unverified · **Technologies:** C, Flipper Zero, Infrared, SD storage

Source reviewed: 2026-11-16.

### The contribution

The upstream trainer provides IR-file parsing, transmission and saved-remote handling. This branch adds a dedicated scan/review workflow for trying codes, marking a visible response and collecting the useful signals. The main branch still contains the upstream application; the portfolio link opens the contribution branch so its authorship and current scope remain clear.

### Workflow and limits

A timer advances the scan while the operator watches the target device. Marked signals can be retransmitted and labelled during review, then exported as a CSV and a normal IR remote. Progress is written periodically, when marks change and on exit. Resume checks the signal count rather than a database fingerprint, so it assumes the same source file. Build workflow changes are present, but this review does not verify an installed Flipper, appliance response, firmware compatibility or successful physical transmission.

**Capabilities**

- Timed scan through a selected IR database at three-second intervals
- Pause/resume, retransmit and manually mark observed responses
- Review marked codes and assign effect labels before export
- Persist scan position and marks; Back writes progress and exits
- Export an effect CSV and a standard Flipper IR remote

[Open project details](https://devilishdagon.github.io/portfolio/#project=wkrc05-auto-trainer) · [View the WK-RC05 branch](https://github.com/DevilishDagon/flipper-ir-remote-trainer/tree/wkrc05-autotrainer)

Source-grounded explanatory diagrams created 16 November 2026 for the public WK-RC05 branch. These are not Flipper UI screenshots, firmware renders or device photographs. No appliance was operated and no successful transmission is implied.

![WK-RC05 Auto Trainer: Selected IR database → timed scan → human response marking → review and export. Diagram, not a device screen.](assets/screenshots/wkrc05-workflow-2026-11-16.svg)

*Workflow diagram · 2026-11-16. Selected IR database → timed scan → human response marking → review and export. Diagram, not a device screen.*

![WK-RC05 Auto Trainer: Progress and output files, with the same-database resume limitation. Diagram, not captured hardware.](assets/screenshots/wkrc05-persistence-2026-11-16.svg)

*Persistence diagram · 2026-11-16. Progress and output files, with the same-database resume limitation. Diagram, not captured hardware.*

## Hades Remote

A Windows animation client and owner-controlled relay for playing a fixed Hades visual on enrolled devices. The project combines installation packaging, a per-device command channel, a phone-oriented control surface and visible acknowledgement states.

**Type:** Windows client and controller · **Technologies:** PowerShell, Python, Windows, HTTPS relay

Source reviewed: 2026-10-27.

### The experience

Hades Remote is a small theatrical interaction: an owner can request a fixed animation on an enrolled Windows PC. The visual is the point of the application. The client is intentionally limited to its bundled playback and its own removal rather than providing an arbitrary remote shell or a personal-file transfer tool.

### The system

A Windows client contacts an HTTPS relay for its permitted commands. A separate controller manages playback requests and device status. The phone-oriented interface supports individual or grouped actions and shows queued or acknowledged results, so issuing a request is distinct from proving that the destination has performed it.

### Packaging and boundaries

The normal installer uses Windows components already present on supported desktops, while an optional Python package supports explicit scripted setup. Device tokens are encrypted for the installing account, and device credentials do not grant controller privileges. Removal has a confirmation flow and tracks acknowledgement; offline devices can remain pending. The project’s trust boundary depends on authorized enrollment, owner identity and the security of the devices and relay.

### Portfolio presentation

The current local distribution includes the 1.2.2 Windows installer. This portfolio shows the original animation artwork and a simplified system diagram. It deliberately omits the private controller address, device list, tokens and actual control screens. No installation, enrollment, broadcast or remote removal was performed to create this case study.

**Capabilities**

- Fixed bundled animation with local Escape dismissal
- Per-device enrollment and encrypted device tokens
- Owner-authenticated phone control
- Playback acknowledgement and removal status
- Windows installer plus optional Python integration

[Open project details](https://devilishdagon.github.io/portfolio/#project=hades-remote)

Original animation artwork and a public-safe system diagram reviewed 27 October 2026. No enrolled device identities, controller addresses or credentials are shown.

![Hades Remote: Original bundled Hades visual; reviewed 27 October 2026.](assets/screenshots/hades-art.png)

*Project artwork · 2026-10-20. Original bundled Hades visual; reviewed 27 October 2026.*

![Hades Remote: Owner control, relay and enrolled client. No real endpoints or device identifiers.](assets/screenshots/hades-system.svg)

*Architecture diagram · 2026-10-27. Owner control, relay and enrolled client. No real endpoints or device identifiers.*

## Zagreus · Local AI

A self-hosted personal workspace with local model inference, chat history, memory review, evaluations and a Today view. Reviewed corrections can inform a separate preference-ranking model, with explicit promotion and rollback.

**Type:** Private application · **Technologies:** Python, SQLite, llama.cpp, JavaScript

**Capabilities**

- Local inference and persistent conversations
- Tasks, priorities and in-app reminders
- Reviewed feedback and controlled model changes

[Open project details](https://devilishdagon.github.io/portfolio/#project=zagreus-local)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Zagreus · Local AI: Application capture · isolated empty data](assets/screenshots/zagreus-local-1.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

![Zagreus · Local AI: Application capture · isolated empty data](assets/screenshots/zagreus-local-2.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

## Night Shift

A minimalist browser game that starts at one occupied desk and branches into Order, Control or Irregularity. Each route changes the mechanics, events and long-term progression, with local saves and offline progress.

**Type:** Browser game · **Technologies:** JavaScript, HTML/CSS

Source reviewed: 2026-10-27.

**Capabilities**

- Three mechanically distinct doctrine routes
- Route-aware upgrades and prestige
- Local autosave and offline progression

[Open project details](https://devilishdagon.github.io/portfolio/#project=night-shift)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Night Shift: Application capture · fresh local playthrough](assets/screenshots/night-shift-1.jpg)

*Application screenshot · 2026-10-05. Application capture · fresh local playthrough*

![Night Shift: Application capture · fresh local playthrough](assets/screenshots/night-shift-2.jpg)

*Application screenshot · 2026-10-05. Application capture · fresh local playthrough*

## Expedition Ledger

A browser dashboard for a tabletop expedition. It tracks remaining distance, rations and backpack capacity, and applies the different costs and distances of normal and haste travel.

**Type:** Web application · **Technologies:** Python, Flask, JavaScript

**Capabilities**

- Travel actions with explicit ration costs
- Distance and inventory tracking
- Persistent local expedition state

[Open project details](https://devilishdagon.github.io/portfolio/#project=dnd-tracker)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Expedition Ledger: Application capture · default sample state](assets/screenshots/dnd-tracker-1.jpg)

*Application screenshot · 2026-10-05. Application capture · default sample state*

![Expedition Ledger: Application capture · default sample state](assets/screenshots/dnd-tracker-2.jpg)

*Application screenshot · 2026-10-05. Application capture · default sample state*

## Xylem Kortingsregeling

A Windows application that reads an approved customer export and discount template, then produces a customer PDF, Excel copy and audit record. It validates daily data refreshes and handles ambiguous customer matches explicitly.

**Type:** Desktop application · **Technologies:** Python, Windows, Excel automation

**Capabilities**

- Validated customer lookup and scheme selection
- Branded PDF and Excel output
- Per-document audit trail

[Open project details](https://devilishdagon.github.io/portfolio/#project=discount-tool)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Xylem Kortingsregeling: Documentation capture · public-safe project notes](assets/screenshots/discount-tool-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Xylem Kortingsregeling: Documentation capture · public-safe project notes](assets/screenshots/discount-tool-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Hermes

A compact recording workflow with a touchscreen-oriented interface. Hermes transcribes audio, produces summaries and can deliver recaps to Discord, with visible processing progress and temporary-file cleanup.

**Type:** Desktop application · **Technologies:** Python, Tkinter, Whisper, Raspberry Pi

Source reviewed: 2026-10-27.

**Capabilities**

- Record or import meeting audio
- Transcription and summary pipeline
- Compact interface for small displays

[Open project details](https://devilishdagon.github.io/portfolio/#project=hermes)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Hermes: Documentation capture · public-safe project notes](assets/screenshots/hermes-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Hermes: Documentation capture · public-safe project notes](assets/screenshots/hermes-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Charon

A focused archival service that stores records, applies a retention gate and retrieves relevant material with identifiers and confidence information. PostgreSQL, vector search and raw object storage support durable recall.

**Type:** Backend service · **Technologies:** Python, FastAPI, PostgreSQL, pgvector

Source reviewed: 2026-10-27.

**Capabilities**

- Structured archival with retention filtering
- Ranked semantic retrieval
- Soft deletion with deliberate purge

[Open project details](https://devilishdagon.github.io/portfolio/#project=charon)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Charon: Documentation capture · public-safe project notes](assets/screenshots/charon-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Charon: Documentation capture · public-safe project notes](assets/screenshots/charon-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Ananke

An experimental forecasting service that extracts structured features from events and models project risk, workload and routine trends. Forecasts carry a horizon, contributing factors and scenario information; this is a software experiment, not a validated clinical model.

**Type:** Experimental service · **Technologies:** Python, SQLite, Forecasting

**Capabilities**

- Deterministic feature extraction
- Probabilistic forecasts and contributing factors
- Recomputable snapshots from stored evidence

[Open project details](https://devilishdagon.github.io/portfolio/#project=ananke)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Ananke: Documentation capture · public-safe project notes](assets/screenshots/ananke-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Ananke: Documentation capture · public-safe project notes](assets/screenshots/ananke-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Athena

The strategy layer of Pantheon. Athena takes Ananke forecast snapshots and creates a limited weekly intervention plan, preserving plan history and optionally storing readable plans in Charon.

**Type:** Backend prototype · **Technologies:** Python, SQLite, REST API

**Capabilities**

- Weekly planning from forecast snapshots
- Plan and intervention history
- Optional memory and notification integrations

[Open project details](https://devilishdagon.github.io/portfolio/#project=athena)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Athena: Documentation capture · public-safe project notes](assets/screenshots/athena-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Athena: Documentation capture · public-safe project notes](assets/screenshots/athena-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Hypnos

A sleep-data ingestion tool that normalizes sessions from configurable providers, including SleepCloud, and passes records to Charon. Deduplication and stored state help avoid importing the same session repeatedly.

**Type:** Data integration · **Technologies:** Python, REST APIs, Charon

**Capabilities**

- Provider-based sleep session ingestion
- Normalized duration and quality fields
- Persistent deduplication state

[Open project details](https://devilishdagon.github.io/portfolio/#project=hypnos)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Hypnos: Documentation capture · public-safe project notes](assets/screenshots/hypnos-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Hypnos: Documentation capture · public-safe project notes](assets/screenshots/hypnos-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Helios

A FastAPI and HTMX dashboard that receives service heartbeats and displays health states. It gives the Pantheon ecosystem a common place to inspect online, offline and degraded services.

**Type:** Monitoring service · **Technologies:** Python, FastAPI, HTMX, SQLAlchemy

Source reviewed: 2026-10-27.

**Capabilities**

- Service heartbeat collection
- Status summaries and health endpoints
- Lightweight operational dashboard

[Open project details](https://devilishdagon.github.io/portfolio/#project=helios)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Helios: Application capture · isolated empty data](assets/screenshots/helios-1.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

![Helios: Application capture · isolated empty data](assets/screenshots/helios-2.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

## Clio

A small tool that gathers GitHub activity for a date and turns it into a Markdown report. It separates provider access, configuration and report generation so a daily development summary is easy to produce.

**Type:** Developer utility · **Technologies:** Python, GitHub API, Markdown

Source reviewed: 2026-10-27.

**Capabilities**

- Date-based Git activity collection
- Readable Markdown reports
- Configurable reporting pipeline

[Open project details](https://devilishdagon.github.io/portfolio/#project=clio)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Clio: Documentation capture · public-safe project notes](assets/screenshots/clio-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Clio: Documentation capture · public-safe project notes](assets/screenshots/clio-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Prometheus

A self-hosted Discord bot for managing NPCs, locations and loose plot hooks. Slash commands and a lightweight dashboard help a game master organize narrative information stored in local JSON files.

**Type:** Private application · **Technologies:** Python, Discord.py, FastAPI, JSON

Source reviewed: 2026-10-27.

**Capabilities**

- NPC and location records
- Plot-hook tracking through Discord
- Lightweight management dashboard

[Open project details](https://devilishdagon.github.io/portfolio/#project=prometheus)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Prometheus: Application capture · isolated empty data](assets/screenshots/prometheus-1.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

![Prometheus: Application capture · isolated empty data](assets/screenshots/prometheus-2.jpg)

*Application screenshot · 2026-10-05. Application capture · isolated empty data*

## Pantheon Mobile

A native Android app with an all-bots overview and individual service tabs. It polls status endpoints and exposes configurable actions, with confirmation dialogs and response previews.

**Type:** Android application · **Technologies:** Kotlin, Android, Jetpack Compose

Source reviewed: 2026-10-27.

**Capabilities**

- All-bots dashboard and per-bot tabs
- Configurable status checks
- Confirmed actions and response previews

[Open project details](https://devilishdagon.github.io/portfolio/#project=pantheon-mobile)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Pantheon Mobile: Documentation capture · public-safe project notes](assets/screenshots/pantheon-mobile-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Pantheon Mobile: Documentation capture · public-safe project notes](assets/screenshots/pantheon-mobile-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Pantheon Core

A small Python package that centralizes the common pieces used by Pantheon bots: heartbeat integration, configuration loading, logging and shared status types.

**Type:** Developer library · **Technologies:** Python, Shared library

**Capabilities**

- Common heartbeat client
- Shared configuration and logging helpers
- Consistent service status types

[Open project details](https://devilishdagon.github.io/portfolio/#project=pantheon-core)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Pantheon Core: Documentation capture · public-safe project notes](assets/screenshots/pantheon-core-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Pantheon Core: Documentation capture · public-safe project notes](assets/screenshots/pantheon-core-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Face Locker

A face-recognition module for the DaVinci smart locker project. It combines camera input, facial encodings, user management and locker control with a Python desktop interface.

**Type:** Hardware application · **Technologies:** Python, OpenCV, Tkinter

**Capabilities**

- Face encoding and identity matching
- Camera and desktop interface integration
- User and locker management

[Open project details](https://devilishdagon.github.io/portfolio/#project=face-locker)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Face Locker: Documentation capture · public-safe project notes](assets/screenshots/face-locker-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Face Locker: Documentation capture · public-safe project notes](assets/screenshots/face-locker-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Exchange Grid Autopilot

An automated trading prototype with a paper mode, persistent positions and configurable exposure limits. It implements a mean-reversion grid and records events in SQLite. No performance or profitability claims are made.

**Type:** Experimental utility · **Technologies:** Python, SQLite, CCXT

Source reviewed: 2026-10-27.

**Capabilities**

- Paper-mode experimentation
- Persistent open and closed positions
- Exposure, cooldown and loss limits

[Open project details](https://devilishdagon.github.io/portfolio/#project=grid-autopilot)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Exchange Grid Autopilot: Documentation capture · public-safe project notes](assets/screenshots/grid-autopilot-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Exchange Grid Autopilot: Documentation capture · public-safe project notes](assets/screenshots/grid-autopilot-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Discord AI Bot Template

A compact Python template that responds to Discord mentions and keeps the last ten messages per channel as short-term context. It is a starting point for further bot development.

**Type:** Starter template · **Technologies:** Python, Discord.py, OpenAI

Source reviewed: 2026-10-27.

**Capabilities**

- Mention-triggered responses
- Per-channel short-term context
- Small, readable project structure

[Open project details](https://devilishdagon.github.io/portfolio/#project=discord-template)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Discord AI Bot Template: Documentation capture · public-safe project notes](assets/screenshots/discord-template-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Discord AI Bot Template: Documentation capture · public-safe project notes](assets/screenshots/discord-template-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Zagreus · Discord

The earlier Zagreus agent connects a conversational core to calendar, weather and Discord adapters. A separate heartbeat integration reports service lifecycle and health to Helios.

**Type:** Earlier project · **Technologies:** Python, Discord, Calendar API

Source reviewed: 2026-10-27.

**Capabilities**

- Conversational core with tool adapters
- Calendar and weather integrations
- Helios heartbeat reporting

[Open project details](https://devilishdagon.github.io/portfolio/#project=zagreus-bot)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Zagreus · Discord: Documentation capture · public-safe project notes](assets/screenshots/zagreus-bot-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Zagreus · Discord: Documentation capture · public-safe project notes](assets/screenshots/zagreus-bot-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Metis Public Site

A compact public site explaining how Metis turns plans from conversations into reviewable appointments. It also provides the project's privacy information and contact route.

**Type:** Public website · **Technologies:** HTML, CSS

**Capabilities**

- Product explanation and appointment flow
- Privacy information
- Responsive, lightweight presentation

[Open project details](https://devilishdagon.github.io/portfolio/#project=metis-public-site)

Retained from the 5 October portfolio review. The date is shown so this is not mistaken for a newly captured interface.

![Metis Public Site: Website capture](assets/screenshots/metis-public-site-1.jpg)

*Application screenshot · 2026-10-05. Website capture*

![Metis Public Site: Website capture](assets/screenshots/metis-public-site-2.jpg)

*Application screenshot · 2026-10-05. Website capture*

## Network Configuration Automation

A Python automation tool for a device-management workflow. It reads an equipment list, checks prerequisites, applies configuration steps and records per-device outcomes in Excel.

**Type:** Internal automation · **Technologies:** Python, Selenium, OpenPyXL

**Capabilities**

- Spreadsheet-driven device processing
- Precondition checks and recovery steps
- Immediate per-device outcome logging

[Open project details](https://devilishdagon.github.io/portfolio/#project=xylem-ip)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Network Configuration Automation: Documentation capture · public-safe project notes](assets/screenshots/xylem-ip-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Network Configuration Automation: Documentation capture · public-safe project notes](assets/screenshots/xylem-ip-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Modbus Configuration Uploader

A device-configuration utility that reuses an authenticated browser session to upload a CSV configuration and apply it. Results are recorded in CSV and, when configured, in the source tracking workbook.

**Type:** Internal automation · **Technologies:** Python, Selenium, Requests

**Capabilities**

- Batch configuration upload and apply
- Session-aware request handling
- CSV and Excel outcome tracking

[Open project details](https://devilishdagon.github.io/portfolio/#project=xylem-modbus)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Modbus Configuration Uploader: Documentation capture · public-safe project notes](assets/screenshots/xylem-modbus-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Modbus Configuration Uploader: Documentation capture · public-safe project notes](assets/screenshots/xylem-modbus-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Advantech Firmware Updater

A Python maintenance utility for processing a list of industrial routers, navigating their management interface and recording firmware-update outcomes. It is presented without device addresses or credentials.

**Type:** Internal utility · **Technologies:** Python, Selenium, Excel

**Capabilities**

- Spreadsheet-driven device selection
- Firmware upload workflow
- Per-device progress and result logging

[Open project details](https://devilishdagon.github.io/portfolio/#project=firmware-updater)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Advantech Firmware Updater: Documentation capture · public-safe project notes](assets/screenshots/firmware-updater-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Advantech Firmware Updater: Documentation capture · public-safe project notes](assets/screenshots/firmware-updater-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Advantech Reboot Tool

A batch utility that reads devices from Excel or CSV, handles management-interface login and performs a reboot workflow with time limits and per-device results.

**Type:** Internal utility · **Technologies:** Python, Selenium, CSV

**Capabilities**

- Excel and CSV input
- Per-device timeout handling
- Logged reboot outcomes

[Open project details](https://devilishdagon.github.io/portfolio/#project=router-reboot)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Advantech Reboot Tool: Documentation capture · public-safe project notes](assets/screenshots/router-reboot-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Advantech Reboot Tool: Documentation capture · public-safe project notes](assets/screenshots/router-reboot-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## Equipment List Reconciler

A PySide6 desktop tool for working with equipment spreadsheets. It uses configurable keys, including IP-address columns, and a table-based interface for reviewing and reconciling records.

**Type:** Desktop utility · **Technologies:** Python, PySide6, pandas

**Capabilities**

- Spreadsheet-based input
- Configurable record-matching keys
- Table views and progress reporting

[Open project details](https://devilishdagon.github.io/portfolio/#project=spreadsheet-reconcile)

Public-safe documentation previews prepared on 5 October 2026. These are not screenshots of a running application.

![Equipment List Reconciler: Documentation capture · public-safe project notes](assets/screenshots/spreadsheet-reconcile-1.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

![Equipment List Reconciler: Documentation capture · public-safe project notes](assets/screenshots/spreadsheet-reconcile-2.jpg)

*Documentation preview · 2026-10-05. Documentation capture · public-safe project notes*

## This Portfolio

A static portfolio collecting software, hardware and automation projects in one searchable gallery. Project descriptions, technology notes and clearly labelled captures are published independently of private application source code.

**Type:** Public website · **Technologies:** HTML, CSS, JavaScript, GitHub Pages

Source reviewed: 2026-10-27.

**Capabilities**

- Category filters and project search
- Project detail and screenshot galleries
- Static publishing on GitHub Pages

[Open project details](https://devilishdagon.github.io/portfolio/#project=portfolio)

Current portfolio captured locally on 27 October 2026, including the expanded case-study section.

![This Portfolio: The current portfolio introduction.](assets/screenshots/portfolio-current-1.jpg)

*Website screenshot · 2026-10-27. The current portfolio introduction.*

![This Portfolio: The expanded selected-work section and featured case studies.](assets/screenshots/portfolio-current-2.jpg)

*Website screenshot · 2026-10-27. The expanded selected-work section and featured case studies.*

## Maintenance

Edit `projects.json`, then run `node scripts/build-directory.mjs` and `node scripts/check.mjs`. The site uses plain HTML, CSS and JavaScript. GitHub Pages publishes the root of `main`. Read [maintenance guidance](MAINTENANCE.md) before publishing.
