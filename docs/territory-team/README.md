# Restricted access for Sales personas to Territories — UPDATE-033

(Formerly "Territory Team - Solution Consultant access"; renamed and extended 2026-11-17, see §7.)

Domain: Sales CRM · Built and tested on **opmsalescrmstage**, 2026-11-16 · Source: krupacrm "Territory Team"

The demo shows that access to a Quote or Opportunity follows the user's persona and territory. An
Account Executive edits Quotes and Opportunities in their territory. A Solution Consultant in the same
territory sees the Quote header and lines read-only. An AE in another territory can't see them.

Inputs:

- `~/Downloads/TerritoryTeam.xml`, the krupacrm "Territory Team" update set. It held only the header
  (see §1).
- `~/Downloads/TerritoryTeam 1.xml`, the full export of the same set (2026-12-07), supplied later. It is
  archived here as `krupacrm-TerritoryTeam-full-2026-12-07.xml` with its unrelated records removed
  (see §1a). It replaces the header-only copy.
- `~/Downloads/Territory_Related_Party_Setup_and_Demo.docx`, the setup and demo notes, written against
  krupacrm. This file calls it "the doc".

---

## 1. Analysis of the supplied update set

**The XML is empty.** It contains only the `sys_update_set` header record and **0 `sys_update_xml`
change records**:

| Field | Value | Meaning |
|---|---|---|
| `name` | Territory Team | |
| `application` | Sales Common (`542ef857…`) | Sales Common scope |
| `is_default` | **true** | This is krupacrm's *Default* update set for Sales Common, renamed |
| `description` | "Automatically created by the system" | Confirms it is the Default set |
| `state` / `completed_on` | complete / 2026-11-16 18:59 | |
| `sys_created_by` | alekhya.oruganti@snc (2026-11-06) | |

It was most likely exported from the list or record context menu (**Export → XML**), which unloads only
the header row. The other way is **Export Update Set to XML** on the form of a completed set (or a
retrieved set's "Export to XML"), which unloads the header plus every change. Importing this file would
create an empty retrieved set and change nothing.

- The set (sys_id `f123e40b…`) does not exist on opmsalescrmstage, opmsalescrmgd or salescrmgdlatest.
- opmsalescrm1 refused authentication on 2026-11-16, so it couldn't be checked.
- krupacrm is not connected.

The doc's "Reference records" links all point at `krupacrm.service-now.com`. The links show what the
set was meant to carry: a **Sales Engineer responsibility definition** (`7770b20b…`), its **Quote
responsibility access configuration** (`8b8143c3…`), and the related-party configuration. The link to
the out-of-box Account Executive responsibility (`cf533e9e…`) is the same sys_id the golden demo
already uses, which shows krupacrm is a sibling of the golden demo.

**Decision (2026-11-16, user):** rebuild the content on opmsalescrmstage in a properly named update set
and export it fully. That set is **UPDATE-033**. Do not import the krupacrm file.

### 1a. The full export (2026-12-07)

`TerritoryTeam 1.xml` is the same set (remote sys_id `f123e40b…`) exported with its changes: 19
`sys_update_xml`. It confirms the rebuild covers the territory-access scope. **UPDATE-033 stays the
deployable set; this file is a reference only. Do not import it.**

| Records | What | Kept in the archive |
|---|---|---|
| 1 | Responsibility definition **Sales Engineer** (`7770b20b…`), type `sys_user` | Yes. UPDATE-033 has it as *Sales Solution Consultant* |
| 2 | Related-party configs **Sales Engineer** on `sn_opty_mgmt_core_opportunity` (`88b29b43…`) and `sn_tp_territory` (`d0e508d7…`) | Yes. UPDATE-033 has them as *Solution Consultant* |
| 10 | OOB **Solution Sales Executive** RACs (role `sales_restricted_agent`, READ) on account, contact, consumer, account team, account address, via territory and via opportunity team | Yes. Field values match opmsalescrmstage OOB (`sys_mod_count` 0 there), so they were re-saved, not changed |
| 1 | Script include `ReferenceQualifierUtilImpl` (Sales Common) | Yes. Matches the stage OOB script, a re-save. Importing it would only mark the OOB record customised |
| 3 | `sn_docusign_spoke_envelopes` data rows on a krupacrm account | **Removed**, unrelated data |
| 1 | `sys_ux_macroponent` "enosix copy" (486 KB) | **Removed**, unrelated UI |
| 1 | `sys_db_object` Contract Document Revision (Contracts Core) | **Removed**, unrelated table change |

The **Quote RAC for Sales Engineer** (`8b8143c3…`) that the doc links to is **not** in the full export
either. The read-only Quote access is in UPDATE-033's own RACs (§3).

---

## 2. Reconciliation: krupacrm doc → golden demo

### Personas and users

| Doc (krupacrm) | Golden demo equivalent | Test user created on stage | Why |
|---|---|---|---|
| **Asher Skye**, Sales Rep, West | **Asher Sky** — `asher.sky`, *Asher Sky_AMS_WEST_CA_TECH_L5*, Account Executive, member of **California** | `territory.test.asher`, *Asher Sky (Territory Test)* | Spelling differs ("Skye" in the doc). The golden persona sits on the California leaf under AMS-West. |
| **Max Blaze**, Solution Consultant acting as Sales Engineer, West | **Max Blaze** — `max.blaze`, *Max Blaze_SC_TECH_AMS_WEST*, **Solution Consultant** | `territory.test.max`, *Max Blaze (Territory Test)* | The golden demo calls this persona **Solution Consultant (SC)**. The doc's "Sales Engineer" related-party config, member role and responsibility become **Solution Consultant** here. |
| **Ethan Brooks**, Sales Rep, Enterprise East | **Ethan Brooks** — `ethan.brooks`, *Ethan Brooks_AMS_EAST_NY_TECH_L5*, Account Executive, member of **New York** | `territory.test.ethan`, *Ethan Brooks (Territory Test)* | The doc's own screenshot shows *Ethan Brooks_AMS_EAST_NY_TECH_L5* on territory New York, the same golden user. |
| "Sales Rep / Account Executive" persona | OOB **Account Executive**: related-party config `9228dacd…` (Territory), responsibility `cf533e9e…` | (reused) | Same OOB records in both. No change. |
| "Sales Engineer" persona | **Solution Consultant** related-party configs (new), responsibility **Sales Solution Consultant** (new) | — | See "Naming" below |

**Why dedicated test users (decision 2026-11-16, user).** Doc step 6 says to remove `sales_agent`,
`quote_writer`, `quote_viewer`, `quote_admin`, `sales_manager`, `sales_ops_specialist` and
`sales_order_specialist`, plus any role that inherits them. The golden personas get those roles through
their SCRM- groups: asher.sky has about 200 roles, including `sales_agent`, `quote_admin` and
`quote_writer`. Stripping them would change every other golden clickpath for those users. The doc itself
says to "validate the demo by impersonating **dedicated** demo users". The three test users hold only
`sn_sales_common.sales_restricted_agent` (1 direct + 67 inherited roles; none excluded).

### Naming

| Record | Doc (krupacrm) | Golden demo (UPDATE-033) | Note |
|---|---|---|---|
| Related-party config, applies to Territory | Sales Engineer | **Solution Consultant** (`a7ad37da…`) | The member-role label users see on a territory membership |
| Related-party config, applies to Opportunity | Sales Engineer | **Solution Consultant** (`73ad37da…`) | Doc: "applicability to Territory and Opportunity" |
| Responsibility definition | Sales Engineer (`7770b20b…`) | **Sales Solution Consultant** (`028dff9a…`) | Not plain "Solution Consultant": stage already has an unrelated *Customer Success Management* responsibility named **Solution Consultant** (`3f3a44c3…`, CSM account teams). Reusing the name would put two identical entries in every responsibility picker. |
| Responsibility access configs | Sales Engineer RAC for Quote via territory (`8b8143c3…`), others | 9 READ-only RACs, listed below | |

### Territories, accounts, opportunities, quotes

| Doc | Golden demo | Note |
|---|---|---|
| Territory model: activate OOB *Sales Territory Model*; set `sn_sales_territory.default_sales_model` | **Already done.** *Sales Territory Model* (`d7edc96b…`) is active; Field_Service_Territories is inactive | Doc step 4: "if both exist, reuse" — reused |
| Territory **West** | **California** (leaf, `290f4217…`) for the AE; **AMS-West** (region, `5ffec65b…`) for the SC | Hierarchy: TECH › AMS › AMS-West › California / Oregon-Washington. Access uses the record's `territory_path` (`TerritoryUtil.getTerritoryPath`), so a membership on AMS-West also covers California records. Putting Max on AMS-West matches his golden persona name and shows region coverage. |
| Territory **Enterprise East** | **New York** (leaf, `fd0e4ba1…`) under AMS-East | No "Enterprise East" territory exists in the golden demo |
| **Solana** account in West | There is **no Solana account.** In the golden demo **Solana** is the *seller* ("Solana Sales & Service"). West accounts are Boxeo, Gatelynx AI, Progantic, Redwood Cloud (all California) | |
| East account | **Hudson Yards Analytics** (New York); Liberty Lands is also New York | |
| "Solana Quote in West" | **QT0001065**, *Gatelynx AI - Aura Copilot & Learning Expansion*: Draft, source opportunity OPTY0001092 (California), 4 lines. **Existing golden record, unchanged** | Boxeo's draft quotes have **no `source_opportunity`**, so territory access can't reach them (see the next section) |
| "East Quote" | **QT0001175**, *Territory Access Test - East (Hudson Yards)*: Draft, source opportunity OPTY0001097 (New York), 1 line QTL0001169. **Created for this test** | Hudson Yards had only Completed quotes; completed state blocks edits independently of territory |
| Step 5.1 account territories | Already set (Boxeo/Gatelynx → California, Hudson Yards → New York) | No change |
| Step 5.2 opportunity territory | Already set on every opportunity checked | No change |
| Membership dates: From today, To 2026-12-31 | From **2026-11-16**, To **2029-12-31** | The golden memberships run to 2029–2030. The doc's end date is six weeks away and the doc says to extend it if needed. |

### How the access is evaluated (verified on stage, from the code)

- Territory RACs are `association_type = ADVANCED` on `sn_tp_crm_extn_territory_membership_responsibility`.
  `relationship_field = territory_membership.territory.number` and the filter is user = me, active,
  from ≤ now ≤ to. The field-values script returns `getTerritoryPath(<record's territory>)`.
- **Quote**: `quote.source_opportunity.territory`, **not** the quote's account. A quote with no source
  opportunity is invisible through territory, and that is the doc's step 5.3 ("check the association").
- Opportunity: `territory`. Account and Consumer: `primary_sales_territory`. Contact, Account Address
  and Account Team Member: `account.primary_sales_territory`. Opportunity Allocation:
  `opportunity.territory`. Lead: `territory`.
- **Quote lines** have no RAC of their own. Their ACLs call
  `sn_sales_common.CommonUtil().checkReferenceAccessForResponsibility(current, "quote", read|write)`,
  which checks the parent quote. See the caching note in section 5.
- Read versus write is decided by the responsibility's `access_levels`. The granular roles in
  `sales_restricted_agent` only make the user eligible, as the doc says.

---

## 3. What was built (UPDATE-033, Sales Common scope)

File: `update-sets/UPDATE-033-restricted-access-sales-personas-territories.xml`. It holds 18 records:
the 12 below (scope `sn_sales_common`) plus the 6 persona membership records in §7. sha256 `8803eefc…bbe6ab3`.
On stage the set is **UPDATE-033 Restricted access for Sales personas to Territories [Sales Common]**
(`357df3de…`), state complete.

| # | Table | Record |
|---|---|---|
| 1 | `sn_customerservice_responsibility_def` | **Sales Solution Consultant** (`028dff9a3b6c5790916b37f726e45a37`), type User |
| 2 | `sn_customerservice_related_party_configuration` | **Solution Consultant**, entity User, applies to `sn_tp_territory`, default responsibility #1 (`a7ad37da3b6c5790916b37f726e45ac6`) |
| 3 | `sn_customerservice_related_party_configuration` | **Solution Consultant**, entity User, applies to `sn_opty_mgmt_core_opportunity`, default responsibility #1 (`73ad37da3b6c5790916b37f726e45adf`) |
| 4–12 | `sn_customerservice_responsibility_access_config` | 9 RACs for responsibility #1, **access_levels = READ**, role `sn_sales_common.sales_restricted_agent`. Each is a field-for-field copy of the OOB *Solution Sales Executive* territory RAC, with only the level changed: Quote (OOB was R/W/C/F), Opportunity (OOB R/W/C/F), Lead (OOB R/W/C/F), Opportunity Allocation, Account, Contact, Account Address, Account Team Member, Consumer (OOB already READ) |

**Why not reuse OOB Solution Sales Executive?** Its territory RACs for Quote, Opportunity and Lead grant
**Read/Write/Create/Full**. The doc requires the SC to be read-only, so the persona needs its own
responsibility. That is why the krupacrm set existed in the first place.

**Not built (follow the doc):** no Opportunity-team RACs for Solution Consultant. The doc only asks for
access through territory membership. The Opportunity related-party config (#3) lets an SC be added to
an opportunity team, but grants nothing until team-member RACs are added.

**Dependencies:** plugins `com.sn_l2c_sales_common` and `com.sn_sales_territory`, which provide the OOB
roles, tables and `TerritoryUtil`. No seed data is required. Commit it after UPDATE-005.

How it was captured: admin's current application was set to Sales Common, and a named update set was
created and made current through the `updateSetForScope<scope>` and `sys_update_set` preferences. The
records were inserted with the Table API, the set was marked complete, and admin's preferences were
restored to global / `b8ed3216…`. Export: a server script built the standard `<unload>` (one
`sys_remote_update_set` plus 12 `sys_update_xml` with payloads verbatim) and attached it to the set;
the tool then downloaded it. `export_update_set.do` refuses Basic Auth.

---

## 4. Doc steps 3–7 as performed on opmsalescrmstage

| Doc step | Done | Result |
|---|---|---|
| 3. AE responsibility: keep OOB Quote access rows (R/W/C/F) | Verified, not changed | OOB AE Quote via territory `ba53d5e1…`: READ,WRITE,CREATE,FULL, active |
| 3. SE (SC) responsibility + RACs | UPDATE-033 #1, #4–12 | READ only |
| 4. Territory model | Reused | Already active |
| 4.3 Memberships (`sn_tp_territory_membership_override`) | 3 created | asher test → California `2e0ebf12…`; max test → AMS-West `ee0e7f12…`; ethan test → New York `fe0ebf12…`. Active, 2026-11-16 → 2029-12-31. **membershiptype = secondary**, see section 5 |
| 4. Member role (`sn_tp_crm_extn_territory_membership_responsibility`) | 3 created | AE, Solution Consultant, AE. **Responsibility filled in automatically from the member role**, as the doc says |
| 5. Link records | Already linked, plus one new East quote | See section 2 |
| 5. "Do not run Run Assignments" | Not run | |
| 6. Roles | `sn_sales_common.sales_restricted_agent` only | Direct and inherited roles checked: none of the excluded roles |
| 7. Validate | Done | See below |

### Step 7: acceptance matrix (PASS)

Method: a `snow_execute` script that impersonates each test user (`GlideImpersonate`) and asks the ACL
engine via `GlideRecordSecure`: `get`/`canRead`, `canWrite` plus field `canWrite`, and line query and
`canWrite`. **Each user was run in a separate transaction**; see section 5 for why.

| User (persona, territory) | West quote QT0001065 header | West lines (4) | East quote QT0001175 header | East line (1) | West OPTY0001092 | East OPTY0001097 |
|---|---|---|---|---|---|---|
| Asher test (AE, California) | **view + edit** ✅ | visible, editable ✅ | not visible ✅ | not visible ✅ | read + write | not visible |
| Max test (SC, AMS-West) | **view only** ✅ | visible, **read-only** ✅ | not visible ✅ | not visible ✅ | read only | not visible |
| Ethan test (AE, New York) | not visible ✅ | not visible ✅ | **view + edit** ✅ | visible, editable ✅ | not visible | read + write |

This matches the doc's matrix exactly, header and lines.

Not verified: the workspace UI itself. Signing in as the test users over REST returned 401 twice per
user (passwords reset once, alphanumeric). The cause wasn't found, and attempts stopped at 2/6 to avoid
a lockout. The UI demo sequence below has not been clicked through.

### Demo sequence (UI) on stage

1. As admin: open territory **California**, **AMS-West** and **New York** → *Territory Memberships* and
   *Territory Member Roles* related lists. Show the test users and their member roles (Account Executive
   / Solution Consultant).
2. Responsibility Definitions → **Account Executive** and **Sales Solution Consultant**. Open the Quote
   access configs and compare R/W/C/F with READ.
3. Impersonate **Asher Sky (Territory Test)** and edit QT0001065. Impersonate **Max Blaze (Territory
   Test)**: QT0001065 opens read-only, lines included. Impersonate **Ethan Brooks (Territory Test)**:
   QT0001065 can't be found, QT0001175 is editable.

---

## 5. Side effects and gotchas found (read before repeating this anywhere)

### A primary territory membership rewrites `sales_owner` on every account in that territory

UPDATE-005's business rule **"Sync Sales Owner from Territory Membership"** (after insert/update on
`sn_tp_territory_membership_override`, `membershiptype = primary`, active) sets `sales_owner` on
**every** account whose `primary_sales_territory` is that territory. The OOB
`TerritoryUtil.syncSalesOwnerToAccountTeamMember` then adds an *Account Executive* account-team member
for the new owner, and UPDATE-007 quote defaulting assigns new quotes to the account sales owner.

What happened on stage at 00:11 UTC: creating the 3 test memberships as `primary`:

- moved **Boxeo, Gatelynx AI, Progantic, Redwood Cloud** to Asher (Territory Test), and **Hudson Yards,
  Liberty Lands** to Ethan (Territory Test);
- created **6 account-team-member rows** for the test users;
- made the new East quote default its `assigned_to` and `internal_signer` to the test Ethan.

Fixed:

- the memberships were set to `secondary`, which the business rule ignores and the RACs don't filter on;
- the 6 `sales_owner` values were restored from `sys_audit` (asher.sky / ethan.brooks);
- QT0001175 was reassigned to ethan.brooks;
- the 6 account-team-member rows were set `active = false`. Deleting them needed a confirmation prompt
  that wasn't reachable; they're listed in OPEN-ITEMS.

**Rule for the golden demo:** a demo or test user's territory membership must be **secondary**, unless
that user really is meant to own every account in the territory.

### The quote-line access check is cached across users within one transaction

`checkReferenceAccessForResponsibility` caches its answer in `GlideAppCache` under
`reference_access_<table>_<quote sys_id>_<read|write>`. **The key doesn't include the user.**

- When all three users were checked in one script, the first user's answer leaked to the next ones:
  Ethan "saw" West lines, and Max "could edit" them.
- When each user ran in their own transaction, the results were correct. The cache didn't carry over
  between runs minutes apart.

`GlideAppCache` isn't in the published API reference; the community thread asking for docs is
unanswered. So "per transaction" is an observation, not a documented contract. Normal UI use (one user
per request) is unaffected. **Any automated test must check one user per transaction.** This is likely
what the doc means by "check … cached configurations".

### Other things found

- Boxeo's 9 draft quotes have **no source opportunity**, so territory membership can't reach them. Only
  role-based access does. To demo on Boxeo, set `source_opportunity` first.
- Impersonating `territory.test.max` once flipped admin's current application to *Google Drive Spoke*
  and auto-created an empty **Default** update set for that scope (`0031482a…`). Admin's preferences were
  restored. The empty Default set is harmless and was left.
- A first attempt at the update set was created while admin's current app was still global. It is empty,
  renamed **ZZ-UNUSED created in error (empty, Global) - see UPDATE-033 [Sales Common]**, and set to
  state *Ignore* (`466d73de…`).
- Admin now has an `updateSetForScope542ef857…` preference pointing at the completed UPDATE-033. A
  completed set isn't used for new changes, so the platform falls back to the scope's Default.

---

## 6. State left on opmsalescrmstage (data, not in the update set)

| Record | sys_id |
|---|---|
| sys_user `territory.test.asher` / `.max` / `.ethan` | `cbedbfda…acf` / `e7edbfda…afd` / `27edb712…cdc` |
| sys_user_has_role (sales_restricted_agent) | `eefdf712…c07`, `53fdbb12…c39`, `7bfd731e…a34` |
| Memberships (secondary) | `2e0ebf12…c54`, `ee0e7f12…c7c`, `fe0ebf12…c95` |
| Member roles | `d81eff12…c6e`, `541eff12…c8f`, `141e3312…c3a` |
| Quote QT0001175 + line QTL0001169 | `6d2e3b1e…ad1`, `84408466…ce1` |
| Inactive ATM rows (to delete) | `2a0ebf12…c6e`, `2e0ebf12…c63`, `6a0ebf12…c75`, `760ebf12…caa`, `e60ebf12…c7c`, `f20ebf12…cb2` |

The test users are **not** in `seed/`. To ship this demo on a fresh instance: commit UPDATE-033, then
add the users, roles, memberships (secondary) and member roles as seed fixtures, and add a West quote
with a source opportunity.

**Forecasting risk while the test memberships exist:** the golden forecast model (UPDATE-015) takes
rollup owners from `sn_tp_crm_extn_territory_membership_responsibility` (`territory_membership.user`).
The daily 07:00 PT forecast job may therefore list the test users as owners under California, AMS-West
and New York. Deactivate the 3 memberships when you aren't demoing this.

---

## 7. All SCRM Sales personas (2026-11-17)

Request: every user in **SCRM-Account Exec Team** (AEs) and **SCRM-Solution Consultants** (SCs) should have
their responsibility through a territory member role, with access scoped to their territory. Tested on a
worldwide sample.

### What each persona had, and what was added

| Group | Users | Before | Added to UPDATE-033 |
|---|---|---|---|
| SCRM-Account Exec Team | 16 regional AEs: Asher Sky (California), Riley Cole (Oregon-Washington), Ethan Brooks (New York), Maurice Atkins (North Carolina), Alejandro Torres (Mexico), Bruno Costa (Brazil), Martina Gomez (Argentina), Oliver Hughes (UK), Lena Fischer (Germany), Camille Dubois (France), Youssef Haddad (UAE), Layla Al-Rashid (Saudi Arabia), Ananya Rao (India), Haruto Sato (Japan), Grace Lim (Singapore), Jack Turner (Australia) | Primary membership + member role **Account Executive** (responsibility Account Executive) | Nothing needed |
| SCRM-Account Exec Team | Asher Sky_Boxeo | No membership | **Secondary** membership on California (`b0acefae…cdb`) + member role Account Executive (`f4acefae…cdc`) |
| SCRM-Solution Consultants | Max Blaze_SC_TECH_AMS_WEST | No membership | **Secondary** membership on AMS-West (`38acefae…c99`) + member role Solution Consultant → **Sales Solution Consultant** (`f0acefae…cac`) |
| SCRM-Solution Consultants | Priya Nair_SCM_TECH_AMS | No membership | **Secondary** membership on AMS (`bcacefae…cd0`) + member role Solution Consultant → **Sales Solution Consultant** (`f0acefae…cd2`) |

The memberships are secondary so UPDATE-005's sales-owner sync doesn't fire (§5). Verified: there were no
`sales_owner` audit rows and no new account-team rows after the inserts. Dates run 2026-11-17 → 2029-12-31.

**How the 6 data rows were captured.** `GlideUpdateManager2.saveRecord()` wrote them to admin's current set,
which was UPDATE-031. They were moved to UPDATE-033: the set was reopened because the platform won't move rows
into a complete set, the rows were tagged Sales Common, and the set was completed again. UPDATE-031 kept none
of them. The rows reference golden users and territories by sys_id, so **commit UPDATE-033 after the seed load**.

### Why the AEs are not territory-scoped (decision 2026-11-17: roles unchanged)

The SCRM-Solution Consultants group grants only `sn_sales_common.sales_restricted_agent`, so SCs get
access only through responsibilities. SCRM-Account Exec Team also grants roles whose inheritance trees contain
record-wide access. These were checked by walking `sys_user_role_contains` recursively:

| AE group role | Contains (record-wide) |
|---|---|
| `sn_sales_common.sales_agent` | quote_writer, quote_viewer, opportunity_writer, opportunity_viewer, opportunity_allocation_writer, lead_agent, customer_data_viewer |
| `sn_qut_sum_skill.quote_ai` | **quote_admin**, quote_writer, opportunity_writer, opportunity_viewer, customer_data_viewer |
| `sn_ind_tmt_orm.order_agent` | quote_writer, quote_viewer, sn_customerservice_agent, customer_data_viewer (via order_case.agent, order_creator) |
| `sn_l2c_cockpit.sales_process_manager` | quote_viewer, opportunity_viewer, customer_data_viewer |

The other group roles are clean: crm_outlook_user, mcp_client/server viewer, outlook_addin_setup,
approval_request_writer, now_assist_panel_user, forecast viewer/submission/adjustment writer, sales_ai_user and
sales_restricted_agent.

**To restrict AEs fully, if decided later:** remove the four roles above and re-add only the clean sub-roles of
`sales_agent`/`order_agent`: sales_territory_viewer, agent_schedule_user, quota_owner, sn_doc.reader,
contract_fulfiller, rfq_writer, platform_ml_di.extraction_agent, sn_l2c_core.viewer, snc_internal and
sn_customer_menu_viewer. The rest are already in `sales_restricted_agent`. **Don't** re-add
`sales_agreement_writer` (→ quote_viewer) or `buying_group_writer` (→ opportunity_viewer). AEs would lose the
Now Assist quote summary, order and order-case creation, the L2C cockpit, sales agreements and buying groups.
Every golden AE clickpath would then need re-testing.

### Test results (impersonation + `GlideRecordSecure`, opmsalescrmstage, 2026-11-17)

Sample: every opportunity with a territory (41, 11 territories), the first account per territory (13), and
every quote with a source opportunity (9, in California / Oregon-Washington / New York, the only territories
that have such quotes), with up to 2 lines each. R = read only, RW = read + write, — = not visible.

| Persona (territory) | AMS records (CA, OR-WA, NY, AMS) | Mexico | Brazil / Argentina | UK / Germany | Japan / Singapore / Australia | Quotes + lines |
|---|---|---|---|---|---|---|
| **Priya Nair**, SC (AMS) — own run | R (all 31 opps, 4 accounts) | — | — | — | — | CA, OR-WA, NY: R, lines R |
| **Max Blaze**, SC (AMS-West) — own run | CA, OR-WA: R. NY, AMS: **RW** on OPTY0001089 / OPTY0001095 (opp team) | **RW** on OPTY0001082 (opp team); account R | — | — | — | CA, OR-WA: R, lines R. NY: — |
| Haruto Sato, AE (Japan) | RW | RW | RW | RW | RW | RW |
| Lena Fischer, AE (Germany) | RW | RW | RW | RW | RW | RW |
| Bruno Costa, AE (Brazil) | RW | RW | RW | RW | RW | RW |
| Grace Lim, AE (Singapore) | RW | RW | RW | RW | RW | RW |
| Asher Sky_Boxeo, AE (California) | RW | RW | RW | RW | RW | RW |

- **SCs: territory-scoped and read-only, PASS.** Priya on AMS covers AMS-West and AMS-East through
  `territory_path`, and nothing outside the Americas. Mexico is under LATAM, not AMS.
- **Max's write access outside AMS-West isn't from territory.** He is on the opportunity teams of OPTY0001082,
  0001089 and 0001095 as **Solution Sales Executive** (R/W on the opportunity, R/W/C/F on its quotes). Those
  team rows are `active = false`, but the OOB team RACs filter only `member = me`, so inactive rows still grant
  access. The Mexico and New York account reads come from the same team RACs (`opportunity.account`).
- **AEs: access is global, as expected while the four roles stay** (see above). Their territory
  responsibility is configured identically to `territory.test.asher` / `.ethan`, which hold only
  `sales_restricted_agent` and passed the territory matrix in §4. That proves the AE responsibility itself
  scopes correctly once the broad roles are gone.
- `GlideRecordSecure.getRowCount()` returned the full table count (29 quotes, 48 opportunities) even for
  Priya, while per-record `get()` was correctly denied. A row count from a secure query isn't an access test;
  only per-record checks are used above.
- The AE sample ran in one transaction. That's safe here because their access comes from roles, not from the
  cached quote-line responsibility check (§5). Each SC ran in its own transaction.

