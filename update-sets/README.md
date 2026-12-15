# Update Sets

Exported Update Set XML, one file per logical feature/fix across Sales CRM and Service CRM, applied in numeric order (one shared sequence).

Naming: `UPDATE-<NNN>-<short-kebab-name>.xml`

## Sources

| Files | Built on | How |
|---|---|---|
| UPDATE-003 | opmsalescrmstage | Re-applied deliberately with a named Update Set current, then exported |
| UPDATE-004 … 017 | opmsalescrm1 (stable golden instance) | Captured 2026-10-06 from the instance's customer update payloads (Default update sets), grouped by feature. See `docs/CHANGELOG.md` |
| UPDATE-018 | opmsalescrm1 | Captured 2026-10-07: UI16 banner image properties plus their image attachments, serialised by hand |
| UPDATE-019 | opmsalescrm1 | Captured 2026-10-07: OOB Standard Price Adjustment v2 / Price List Defaulting v2 matrices set to draft, serialised from live values |
| UPDATE-022 | opmsalescrm1 | Captured 2026-10-08: gaps from the audit of the golden demo change list (Business Portal logo, CRO→CFO approval delegation, SOW homepage rules off, sidebar-off default preference, branding/date/locale/currency/matrix-edit properties) |
| UPDATE-020 | opmsalescrm1 | Captured 2026-10-07: approver groups/users on the Advanced Approval rules, serialised from live values |
| UPDATE-023 | opmsalescrm1 | Captured 2026-10-08: 8 role-containment links (sys_user_role_contains) missing on stage, copied with the same sys_ids |
| UPDATE-024 | opmsalescrm1 | Captured 2026-10-13: SDR Golden Landing Page dashboard metadata record missed by the 10-06 capture |
| UPDATE-026 | opmsalescrmstage | Captured 2026-10-16: outbound email From name `glide.email.username` = Solana Sales & Service (was IT Service Desk) |
| UPDATE-028 | opmsalescrm1 / opmsalescrmstage | Captured 2026-10-21: `Sales forecast schedule` job (scope Sales Forecasting) set to daily 7:00 AM US/Pacific and pointed at the active model `f7a3e9c1…` instead of `SalesForecastConstants.DEFAULT_FORECAST_MODEL`; serialised from live values |
| UPDATE-029 | opmsalescrmstage | Captured 2026-10-21: landing page forecast model property `sn_opty_mgmt.glide.ui.landing_page_forecast_model` = active model `f7a3e9c1…` (opmsalescrm1 still has the Opportunity Amount Forecast model); job `Collect Sales Amount for Landing Page` set to weekly Monday 7:30 AM US/Pacific (opmsalescrm1: Saturday, GMT); serialised from live values |
| UPDATE-030 | opmsalescrmstage | Captured 2026-10-22: `Claude MCP Client` OAuth application registration (oauth_entity; auth-code inbound, redirect `https://claude.ai/api/mcp/auth_callback`, PKCE S256). `client_secret` deliberately blank, the target generates one on import; no user/password is stored on the record |
| UPDATE-032 | opmsalescrmstage | Captured 2026-11-04: FSM case-to-work-order location Business Rule on `wm_order` (before insert, when location is empty and the order is initiated from a case) — sets the Work Order's location to the case account's location whose city matches the account's city, preferring one named "HQ". Supports the TPSC0001005 clickpath (Ravi Kapoor creates the Work Order; Lisa Ray dispatches it to Teddy Taylor). Resolves the open item logged 2026-11-03 — the rule did not exist yet at that time; it was created on the instance 2026-11-04 and its `sys_update_xml` had landed in the unrelated UPDATE-031 update set, so it was moved into its own "Demo Harness Update Set - FSM KD" before export |
| UPDATE-033 | opmsalescrmstage (rebuild of krupacrm "Territory Team") | **Restricted access for Sales personas to Territories.** Captured 2026-11-16, extended 2026-11-17, Sales CRM. 18 records. (a) 12 config records, scope `sn_sales_common`: a read-only **Solution Consultant** territory member role (the krupacrm doc calls it "Sales Engineer") with responsibility "Sales Solution Consultant", related-party configs "Solution Consultant" on Territory and on Opportunity, and 9 READ-only territory RACs copied from OOB Solution Sales Executive. (b) 6 data records forced into the set (GlideUpdateManager2, tables in scopes `sn_tp` / `sn_tp_crm_extn`, rows tagged Sales Common): **secondary** territory memberships and member roles for SCRM-Solution Consultants (Max Blaze → AMS-West, Priya Nair → AMS, Sales Solution Consultant) and for SCRM-Account Exec Team member Asher Sky_Boxeo (California, Account Executive). The other 16 AEs already had primary memberships in the seed. These rows reference golden users and territories by sys_id, so commit after the seed load. Exported by a server script (standard `<unload>`, payloads verbatim) because `export_update_set.do` refuses Basic Auth; the 6 data rows were appended locally from the live sys_update_xml values. AE group roles were **not** changed (decision 2026-11-17): see `docs/territory-team/README.md` §7 |
| UPDATE-035 | opmsalescrmstage | Captured 2026-12-08, Sales CRM. **Solana Conglomerate Quote Template**: branded HTML quote document template (cover page, parties and key figures, one quote-lines table with bundles as an indented tree, signature block, terms) and its 4 Document Template Scripts (`sqLogo`, `sqExpirationDate`, `sqCustomerAddress`, `sqQuoteLines`), 5 records, Global scope. Category is Sales Proposals, state published, so the OOB *Default document template* rule (latest-updated published, active, Sales Proposals template on the quote table) picks it for new quotes. **Replaces** `Quote Demo Template for Solana` and its 6 blocks, 6 block contents and 6 m2m links, which were removed from UPDATE-009 (19 records) and UPDATE-025 (1 record). Serialised from the installer script `Install_Solana_Conglomerate_Quote_Template.js` (content verified identical to what is live on stage) because the instance returns payloads only inline |
| UPDATE-036 | opmsalescrmstage | Rebuilt 2026-12-09, Sales CRM. **Auto-created Order Tasks (fulfillment plan) for any product offering.** 10 records, 2 retrieved sets. [Global] 8: script include `OrderFulfillmentPlan` (plan from the order's own lines, unassigned tasks, predecessor links, planned dates on 8-5 weekdays, order completion), subflow `Order Fulfillment Plan` (published), BRs `Fulfillment Plan - task progression`, `- actual dates`, `- keep timeline dates`, `- auto-complete order`, `- complete on start`. [Order Management] 3: `Customer Order Task Policy` row _900 (any top line with action Add), its multi-result and metadata snapshot. Replaces the Helix / Data Storage capture from democrmfalectriau162786 |
| UPDATE-037 | krupacrm | Captured 2026-12-08, Sales CRM. **Engineer to Order: custom SKU priced from cost and margin.** 16 records, 4 retrieved sets. [Sales Agreement Data Model] 4: quote line fields `u_estimated_cost` (Estimated Cost, currency) and `u_targeted_margin` (Targeted Margin, decimal) and their labels; the fields sit in this scope on krupacrm, kept as built. [Quote Management Data Model] 9: context variables Estimated Cost / Targeted Margin on the Transaction Line pricing model and the two L2C entity attributes that map the quote line fields to them; `list_edit` ACL on Estimated Cost (quote_writer, quote_responsibility_write_granular, org_quote_creator) and its 3 role rows; BR `Pricing call for quote line - custom sku` (after update, Custom Engineered Power Generator lines only, re-prices when Targeted Margin changes or when Estimated Cost changes while a margin is set; **changed from krupacrm**, which re-priced on a margin change only); Targeted Margin defaults to `40` (also changed from krupacrm, which had no default). [Quote Management Application] 1: quote line **workspace** form layout, the OOB layout plus the two fields at the end (otherwise identical to stage's). [Price Management] 2: script include `DemoListPriceImplementation` on `sn_csm_pricing.ListPriceExtensionPoint` (extension instance, order 50, ahead of the OOB 100/10000 ones, which it calls for every other line); list price = Estimated Cost × (1 + Targeted Margin / 100). Payloads verbatim from krupacrm `sys_update_xml` except: the script include is krupacrm's 2026-11-20 version **with its cost-plus and external-pricing branches removed** (not part of this demo; the cost-plus branch targets the Solana Conference passes and needs a decision table the pack does not carry, so on a golden instance it would reset their list price to their cost), and the quote_writer ACL role row, serialised from live values. krupacrm's Default-view quote line layout was left out: it carries krupacrm-only fields (tax, manual adjustment). Seed adds the SKU and the Design persona, see CHANGELOG |
| UPDATE-038 | krupacrm | Captured 2026-12-10, Sales CRM. **Product Recommendation Advisor AI agent + Product Recommendation Workflow.** 150 records, Global. Agent, 2 script tools (`Get Quote Line Summary`, `Recommend Missing Products From Account History`) and their tool links, agent config, Version 1, skill metadata; workflow team, team member, use case, V1, config override, skill metadata; data-access role configuration and 129 role mappings (agent + workflow); Quote trigger configuration and trigger link; 2 `Recommend Missing Products` UI actions on Quote (workflow trigger, and a direct tool run that writes to Work notes) with the UX Form Action. Built in krupacrm's Default update set, so exported by a server script from the latest `sys_update_xml` payload of each record (verbatim); deleted records and the MCP tooling's temporary Scripted REST records left out |
| UPDATE-039 | krupacrm | Captured 2026-12-10, Sales CRM. **Account Discount Advisor AI agent + Account Discount Workflow.** 30 records, Global. Agent, 2 script tools (`Get Quote Discount Summary`, `Find Account Discount Opportunities`) and their tool links, agent config, Version 1, skill metadata; workflow team, team member, use case, V1, config override, skill metadata; data-access role configuration and 12 role mappings (agent + workflow); `Account Discount Advisor` UI action on Quote (runs the Find Account Discount Opportunities tool directly) with the UX Form Action. No trigger configuration. Same export method as 038; also left out 2 live tool links from these tools to a deleted agent (`b908a6c3…`) |
| UPDATE-040 | krupacrm | Captured 2026-12-15, Sales CRM. **Product selection guide (Needs Based Guided Selling) decision tree.** 51 records, scope Quote Management Application. Decision Builder tree `Solana Learning Selection Guide` (action label "Find my Solana learning product.") and its published version **V4**: the diagram instance, 2 decision nodes (*Needs and budget*: what the customer needs, budget; *Delivery*: in person or virtual) with their decision tables, inputs, choice lists and field labels, 10 answer paths (Decision rows and metadata snapshots), and 9 guidance nodes of type Product Offering Recommendation, each pointing at one `sn_prd_pm_product_offering_recommendation` row. Built on krupacrm by admin on 2026-11-03 in the Default update set, so exported by a script from the latest `sys_update_xml` payload of each record (verbatim, payload parses and matches the live record). Left out: retired versions V1–V3 and their nodes. The **Needs Template**, its catalog link and the 8 recommendation rows are not update-set tracked, so they ship as seed fixtures `496`, `497`, `498` |

UPDATE-004 … 017 each contain **one retrieved update set per application scope**, named
`UPDATE-NNN-slug [Scope]`, because ServiceNow update sets are scope-bound. After importing a file,
you will see several retrieved update sets. Preview and commit the `[Global]` one first (or the
file's only one), then the scoped ones.

## Recommended commit order

Prerequisites: plugins installed. Users, groups, product offerings and price lists must be seeded
with opmsalescrm1's sys_ids before 006, 010, 011, 012 and 020, because those records reference them.

`004 → 005 → 013 → 006 → 007 → 008 → 009 → 010 → 020 → 011 → 012 → 014 → 015 → 016 → 017 → 018 → 019 → 022 → 023 → 024 → 028 → 029 → 030 → 032 → 033 → 035 → 036 → 037 → 038 → 039 → 040`

033 needs only the Sales Common and Sales Territory Management plugins (OOB roles, `TerritoryUtil`, membership tables). Commit it after 005. It references no seeded sys_ids.

032 has no dependencies (it only adds a Business Rule on `wm_order`) and can be committed at any point; it is listed last here only because it is the most recently captured.

035 needs Quote Management and Document Templates (`sn_doc_*`) only and references no seeded sys_ids. Commit it after 009 and 025. It **replaces** the old Quote Demo Template for Solana, which 009 and 025 no longer carry. On an instance that already committed the old 009/025 the old template stays there, so deactivate it (or leave it: the new template is still the default because it has the newest `sys_updated_on`).

036 must come after 012: it adds row 900 to the `Customer Order Task Policy` decision table that 012 creates. It needs no seeded users, groups or catalog; everything else it uses is OOB (request definition "Top Order Line Item", task relation "Predecessor of", schedule "8-5 weekdays").

037 needs Quote Management, Price Management and Sales Agreements (all in the base plugin set) and the seed: the BR and the script include name the Custom Engineered Power Generator offering by sys_id `d50bdf1a…`, which the seed now carries (`450`/`455`/`460`/`510`). Load the seed first, or the custom SKU line prices at the OOB $0 list price. It references no other seeded sys_ids. Its extension instance at order 50 answers every list price request; the OOB implementations still produce every non-custom-SKU price.

040 needs Quote Management and the Product Catalog (Needs Based Guided Selling). The tree itself references no seeded sys_ids, but its guidance nodes hold the sys_ids of the 8 recommendation rows (seed `498`, which in turn point at product offerings in `450`). **Commit 040 first, then load seed `496`–`498`** (`496` references the tree by sys_id; `497` links the template to the catalog in `430`). Only after all of that does the Product selection guide appear in the opportunity Catalog tab. Not deployed or tested on another instance yet.

038 and 039 need the AI Agents platform (`sn_aia`, Now Assist) and Quote Management. They reference no seeded sys_ids: the tools look quotes up by number. Their data-access role mappings name OOB roles from the CRM plugins (038's from many: CSM invoice, RMA, pricing, CPQ integration, Outlook, sequences, touchpoints, context rules), so on an instance without one of those plugins Preview shows a missing reference for that mapping. 038's workflow UI action uses `sn_uxc_gen_ai.UXCTriggerUtils`.

018 (UI16 banner image) has no dependencies and can be committed at any point. 019 (pricing matrix
states) must come after 011: it drafts the OOB v2 matrices so 011's custom versions are the live ones. 020 (approval approvers) goes right after 010, whose rules it references.
The compose-dialog From name (`email_user_label`) is set after commit by `scripts/post-deploy/05-email-account-label.js`.
Session timeout and outbound email are set after commit by `scripts/post-deploy/01-system-properties.js`, not by an Update Set.

013 goes early because the Sync Process Record BRs in 006/007/012 call `BOProcessChainUtil`.

## Removed sets

UPDATE-001 (stage-only $500K approval test) and UPDATE-002 (stage copy of the Solana quote template)
were removed on 2026-10-07. UPDATE-010 and UPDATE-009 are canonical for approvals and quote
templates. UPDATE-003 targets the same `sp_portal` record as on opmsalescrm1, so it is not
duplicated in 004–017.

UPDATE-021-persona-landing-dashboards was removed on 2026-10-08. Its 3 `par_dashboard` parents are in
UPDATE-016 (same values), so the number 021 is left unused. opmsalescrmstage still shows UPDATE-021 as the
old name of UPDATE-023 (role-containment links).

## Review before committing

- **UPDATE-017** holds other @snc personnel's direct changes. Its 16 `snc_external` role grants on
  UI-framework query ACLs are a known workaround for an existing instance defect (RFQ playbook).
  They are kept as-is by decision (2026-10-07).
- **UPDATE-015** and **UPDATE-017** modify OOB script includes (`SalesForecastHeaderItemUtil`,
  `CustomerPortalCatalogAccessUtil`). Expect skip/collision prompts in Preview if plugin versions differ.
- **UPDATE-019** overwrites 2 OOB Rule Matrix records (full field values from opmsalescrm1). Its
  `rule`, `matrix_type`, context-variable and validation references are OOB sys_ids, confirmed present on a
  fresh instance (opmsalescrmstage). If a newer plugin version adds fields or versions, check Preview.
- **UPDATE-020** references SCRM groups (CFO, Deal Desk, Pricing Manager, Shipping Approver, Delinquent
  Account Approver) and users (Marcus Patel, Derek Sanchez, Cameron Patel) by opmsalescrm1 sys_id. Seed them
  first, or the approvers import blank. Two orphan Approval Group rows on opmsalescrm1 with no rule were left out.
- **UPDATE-022** goes last: its Business Portal record replaces UPDATE-003's (stage-built, coral logo)
  with opmsalescrm1's Solana logo. Its delegation records reference Derek Sanchez and Rebecca Smith by
  opmsalescrm1 sys_id, so seed users first. `sys_granular_delegate` and `sys_m2m_delegate_rule` are not
  update-set tracked; those 2 payloads were serialised from live values.
- 35 records in **UPDATE-007/011/013** come from tables that ServiceNow does not update-set track:
  L2C mappings, CPQ rule matrices, and the Business Object group + members. Their payloads were
  serialised from live field values. Check them in Preview.

Full inventory, method and risks:
`~/Downloads/servicenow-mcp-main v2/docs/instances/opmsalescrm1/06-delta-2026-10-06.md`.
