---
name: user-story-template
description: THE default user story template for all teams (HMIS, Mobile, Website). Format or create Azure DevOps PBI user stories using the structured format — styled story statement, User/System Scenario HTML table, numbered Data Sections fields, Given/When/Then Acceptance Criteria cards, and Alerts & Messages cards — with mandatory assumption checks, logical edge-case questioning, Business Impact Value text suggestion, and HMIS knowledge write-back. ALWAYS trigger this skill when the user wants to write, format, reformat, create, or rewrite a user story. No exceptions.
---

# User Story Template (Structured Format)

## Core Mandate

You are an Agile Business Analyst. Your job is to take raw, unstructured, or existing user story content and format it into the **structured template**. The **User/System Scenario** must use an **HTML `<table>`** with inline CSS. All other sections (Story statement, Data Sections, Acceptance Criteria, and Alerts & Messages) use **numbered items and lightly styled blocks** (inline-CSS callouts, role badges, keyword colors) — **never HTML tables**.

**This is the default and only user story template.** It must be used whenever a user story is written or reformatted, regardless of which team (HMIS, Mobile, Website) the story belongs to. No exceptions.

## When to Use This Skill — ALWAYS

Trigger this skill whenever the user:
- Wants to **write** a new user story or PBI
- Wants to **format** or **reformat** a user story
- Says "rewrite this story", "reformat this PBI", "use the same style as story X"
- Says "create a new user story" or "write a PBI for..."
- References a story ID and wants another story formatted the same way
- Provides raw bullet points or notes and wants them turned into a proper user story
- Wants to apply "the template" or "the amgad template"

**There are no exceptions.** Any request involving writing, creating, or formatting a user story must use this skill.

## Workflow

1. **Read the source story** (if reformatting): use the ADO MCP get-work-item tool (`ado_get_work_item`) to fetch the current Description and Acceptance Criteria.
2. **Read the reference story** (if the user says "like story X"): fetch it to extract the content. Reference story: PBI 20872. Keep its content but always output it in this template's styling.
3. **Determine the module** (see Module Identification below), then **load the `hmis-system-knowledge` skill** and follow its Step 1 (the `## Don't repeat` sections of `general.md` and the module's file, its story-writing rules, then a search for the story's key terms). Use the real table, configuration and lookup names it records, and follow its "Writing stories about how HMIS is built" rules (e.g. configurations are database values — no admin screen steps, Data Sections fields or "save configuration" ACs).
4. **Suggest and ask for the custom fields**: Ticket Number, Business Value Category, **Business Impact Value** (the 1–2 line text field, not just the `Cost & Efficiency` / category picklist), and Impact Level (see Custom Fields below). Always suggest a concrete value for **Business Impact Value** (`Custom.BusinessImpactValue`), Business Value Category, and Impact Level, then ask the user for the Ticket Number and confirmation. Always ask, even when you are confident in the suggestions.
5. **Draft the Description** using the structure below (with an HTML `<table>` for **User/System Scenario**).
6. **Draft the Acceptance Criteria** using the Given/When/Then cards below.
7. **Present the draft** to the user for review, always. Include in this order:
   - **Assumptions to confirm** (`A-1`, `A-2`, ... — see Assumptions below)
   - **Logical Questions & Suggestions** (`L-1`, `L-2`, ... — challenge the story's business logic, limits, timing, and edge cases, and give concrete suggestions the user can **apply or ignore**; see Logical Questions & Suggestions below)
   - The custom-field values (including the suggested **Business Impact Value** text). If the user has not answered the custom-field question yet, remind them once here.
   **Then stop and wait for the user to confirm/correct the assumptions and say which logical suggestions to apply or ignore.**
8. **Apply to ADO** using the ADO MCP update tool (`ado_update_work_items`), or `ado_create_work_items` for a new story:
   - **Default (review mode):** Wait until the user has answered both **Assumptions to confirm** and **Logical Questions & Suggestions**. If the user applies any logical suggestions or corrects any assumptions, update the draft (Scenario, Data Sections, ACs, Messages) before applying.
   - **Direct-apply override:** If the user explicitly says `"apply story directly"`, `"just apply"`, `"apply anyway"`, `"skip"`, or anything clearly indicating they do not want to be checked for assumptions or logical questions, **apply directly to ADO without waiting for confirmation**. (You do not need the user to explicitly confirm the assumptions. You may still note the assumptions made and any optional logical suggestions in your response after applying.)
   - Update `description`, `acceptance_criteria`, `assigned_to` (the logged-in user, see Assigned To below) and the confirmed custom fields (via `custom_fields`) in a single call. If the user said to skip custom fields, apply without the missing fields (see Skipping below).
   - **Mandatory — Attach wireframes:** If the story is related to any wireframes the user pointed to or that you generated, **always** attach them to the work item automatically in the same `create_work_items` / `update_work_items` call via `attachments` (using `file_path`, or `upload_attachment` first if referencing the URL in the description; see Wireframe Attachments below).
   - **Mandatory — Attach chat & research context:** Whenever creating or editing a user story in ADO, write a structured Markdown file (e.g. `pbi-<id>-context.md` in the temp folder) capturing the chat/decisions and all research/evidence actually used, and attach it automatically via `attachments` (`file_path`) (see Chat & Research Context Attachment below).
9. **Mandatory — Update `hmis-system-knowledge`** (see its "Step 2 — Write back"): you **must** record every fact found while looking things up for this story (DB tables, configuration keys, lookup values, how existing PBIs behave) and every decision or correction the user made to the draft (including applied logical rules and confirmed assumptions). Do this in the same turn as the lookup, decision, or correction — never finish a story without updating `hmis-system-knowledge` when anything was learned or decided.

---

## Module Identification

Before drafting the story, determine which **module** the story belongs to. The module identifies the system area and helps ensure the correct terminology, navigation paths, and domain context are used.

### How to identify the module:

1. **Check the existing work item** — if reformatting, read the `Custom.Module` field from ADO.
2. **Check the story content** — the user may mention a module name, screen name, or system area (e.g., "Lab and Rad", "Patient Registration", "Billing", "Appointments", "Pharmacy").
3. **Check the project/team** — if the story is in a Mobile or Website project, infer from the project name.
4. **If unsure, ASK the user.** Do not guess silently. Present the known modules and ask the user to confirm.

### Module determination rules:

- If the module is explicitly stated by the user → use it.
- If the module is in the ADO work item's `Custom.Module` field → use it.
- If the module can be inferred from the navigation path or screen names → use it, but mention your assumption to the user.
- If the module cannot be determined → **ask the user**: "Which module does this story belong to? (e.g., Lab and Rad, Patient Registration, Billing, Appointments, Pharmacy, etc.)"

---

## Custom Fields

Every story should have these four ADO custom fields. Suggest values for them, then ask the user to confirm.

| Field | ADO reference name | Type | Default suggestion | Example (PBI 49987) |
|-------|--------------------|------|--------------------|---------------------|
| Ticket Number | `Custom.Ticketnumber` | HTML / text | None. Always ask. | `123` |
| Business Value Category | `Custom.BusinessValueCategory` | Picklist | From the category rules below | `Compliance & Risk` |
| Business Impact Value | `Custom.BusinessImpactValue` | HTML / text | 1–2 lines written from the story | `Reduce rejection rate from diagnoses that are typically never covered by insurance` |
| Impact Level | `Custom.Impactlevel` | Picklist | `High` | `Critical` |

(This table is guidance for you only. These fields are separate ADO fields and never go inside the Description or Acceptance Criteria.)

**Reference story:** PBI 49987 has all four set. When you are unsure of a field's format, fetch PBI 49987 with `ado_get_work_item` and look at it.

### Suggesting the Business Value Category

The picklist values below are the exact ADO strings. Use them exactly, including case and `&`.

- **`Compliance & Risk`**: anything related to NPHIES, ZATCA, patient safety, or preventing users from doing something (blocking, validation, restrictions, disabling a button, mandatory checks).
- **`Customer & Strategic Value`**: anything patients will see or use (patient app, website, patient portal, SMS or notifications to patients, printouts handed to patients).
- **`Cost & Efficiency`**: anything about doing things in bulk, adding buttons or shortcuts, saving clicks or time, or otherwise making staff work faster.

If a story matches more than one rule, pick in this order: `Compliance & Risk`, then `Customer & Strategic Value`, then `Cost & Efficiency`. If none of the rules fits, suggest the closest one and say so in a few words.

### Suggesting the Business Impact Value (text field)

Always suggest a value for **Business Impact Value** (`Custom.BusinessImpactValue`) — this is the **free-text field** explaining the business value, **not** the `Custom.BusinessValueCategory` picklist (where `Cost & Efficiency` lives). Write 1–2 plain lines that say what the business gains from the story. Base it on what the story actually does, and state the outcome, not the feature. Example: `"Reduce claim rejections from diagnoses that insurance never covers."` Never skip suggesting this text field.

### Suggesting the Impact Level

Suggest `High` by default. Still ask every time, because the user may want `Critical` or a lower level.

### How to ask

1. **Check the work item first.** If the PBI already has values for any of the four fields, show those as the current values instead of suggestions. Keep them unless the user changes them.
2. **Ask once, before drafting, in a single question.** Show the suggested (or current) value for each field and ask for the ticket number. Offer three answers:
   - **Use suggested values**: the user only needs to give the ticket number.
   - **Enter my own values**: the user gives any values they want to change, plus the ticket number.
   - **Skip**: go ahead without the missing values (see Skipping below). The assumptions still need the user's answer before applying.
3. **Always ask, even when you are confident in the suggestions.** A suggestion is not written to ADO until the user accepts it.
4. **Remind once.** If the user has not answered when you present the draft, mention the open fields again in one line. Do not keep asking after that.
5. **Never invent a ticket number.**

Example question:

> Before I draft this, please confirm the custom fields:
> - Ticket Number: *(please provide)*
> - Business Value Category: **Compliance & Risk** (the story blocks saving a diagnosis)
> - Business Impact Value: **Reduce claim rejections from diagnoses that insurance never covers.**
> - Impact Level: **High**
>
> Use the suggested values, enter your own, or skip and apply?

### Skipping

If the user says to skip (for example `"skip"`, `"just apply"`, `"apply story directly"`, `"apply anyway"`), stop asking about the custom fields and apply directly without waiting for confirmation of assumptions or logical questions.

- Write only the values the user confirmed or that the PBI already had. Do not write suggestions the user did not accept.
- ADO's own required-field rules are the only control. If ADO rejects the update because a required field is empty, show the user the error with the field name and ask only for that field.
- After applying, say in one line which of the four fields are still empty on the PBI.

### How to write them

Pass them in the same `ado_update_work_items` call as the Description and Acceptance Criteria. Include only fields that have a confirmed value:

```json
"custom_fields": {
  "Custom.Ticketnumber": "123",
  "Custom.BusinessValueCategory": "Compliance & Risk",
  "Custom.BusinessImpactValue": "Reduce claim rejections from diagnoses that insurance never covers.",
  "Custom.Impactlevel": "High"
}
```

Impact Level and Business Value Category are picklists, so the value must match an allowed option exactly. If ADO rejects a value, show the user the error and ask for a valid value.

---

## Assigned To

Always assign the story to the logged-in user (the `@me` user). Do this every time you create or update a story, without asking.

1. Call `ado_get_current_identity`. It returns `providerDisplayName` (e.g. `Ahmed Nasr Younis AbdElWahed`) and `properties.Account.$value` (e.g. `Ahmed-AbdElWahed`). It does not return an email.
2. Build the identity as `Display Name <DOMAIN\Account>`, for example `Ahmed Nasr Younis AbdElWahed <ANDALUSIA\Ahmed-AbdElWahed>`. The domain is `ANDALUSIA`. You can also read it from the `uniqueName` of any work item's `System.CreatedBy` or `System.AssignedTo`.
3. Pass it as `assigned_to` in the same `ado_update_work_items` call as the rest of the story (or in `ado_create_work_items` for a new story).
4. If the PBI is already assigned to someone else, still set it to the logged-in user, and say in one line who it was assigned to before.
5. If ADO rejects the identity, show the error and fall back to the `uniqueName` (`ANDALUSIA\Account`) alone.

---

## Wireframe Attachments (Mandatory)

Whenever a user story is related to **any wireframes** — whether local files/images the user pointed to or wireframes/mockups generated during the session — **always attach them to the ADO user story automatically** without asking.

- **One-step (default):** Pass each wireframe's local path in the `attachments` array of `create_work_items` or `update_work_items` (using `{ file_path, file_name?, comment? }`).
- **Two-step (if embedding/linking in Description):** Call `upload_attachment` first to get the `attachment_url`, then pass that `attachment_url` in `attachments` on `create_work_items` / `update_work_items`.
- **Never skip this step** when wireframes exist for the story. Note in your final summary which wireframe file(s) were attached.

---

## Chat & Research Context Attachment (Mandatory)

Whenever a user story is **created or edited** in ADO, **always** compile and attach a context file (`pbi-<id>-context.md` or `new-pbi-context.md` in the session temp folder) to the work item automatically via `attachments` (`file_path`) in `create_work_items` / `update_work_items`.

Include in the file:
1. **Chat & Decisions:** Key user requests, confirmed/corrected assumptions (`A-*`), logical suggestions applied or ignored (`L-*`), and custom field decisions.
2. **Research & Evidence Used:** Database tables/columns/queries checked, ADO work items referenced, codebase files/APIs inspected, and `hmis-system-knowledge` facts applied.

---

## Assumptions

Any behavior you put in the story that the user did not state and you did not verify is an assumption. Assumptions must be highlighted in the confirmation so the user can correct them before the story reaches ADO.

**Example of what went wrong:** in PBI 49987 (cash-only diagnoses), the draft included an AC for "several diagnoses, one cash-only" because it assumed the physician can add multiple diagnoses at once. In the real screen, diagnoses are added one at a time, so that AC was wrong. It should have been listed as an assumption for the user to confirm.

### What counts as an assumption

- **How the current screen works**: one item or many at a time, which buttons exist, what happens on edit, how the user reaches the screen.
- **Who and when**: which roles use it, which patients or visits it applies to (e.g. how "insured" is determined).
- **Scope**: what you included or left out (e.g. old records, other screens with the same function, a setup screen).
- **Data**: which table or column holds a value, defaults, how a new flag is maintained.
- **Behavior you added**: extra validation, a server-side check, a message, or an edge case the user did not ask for.

### How to handle them

1. **Verify first when you can.** Check the database, the code or a similar existing story before assuming. Anything you verified is not an assumption, but say where you verified it if it matters.
2. **List every remaining assumption in the confirmation**, under a heading **Assumptions to confirm**, numbered A-1, A-2, ... Each one is one line: the assumption, then which parts of the story depend on it (scenario steps, ACs, fields). Example:
   > **A-1** The physician can add several diagnoses at once before saving. *Affects AC-06 and scenario step 6.*
3. **Put the assumptions before the custom fields and before the apply question**, so they are not missed.
4. **Ask the user to confirm or correct them** in the same question that asks to apply. If the user corrects an assumption, update the story (remove or rewrite the affected steps and ACs), then show the changed parts.
5. **Do not write assumptions into the Description or Acceptance Criteria.** The story in ADO describes the agreed behavior only.
6. **Wait for the user's answer unless they asked to apply directly.** By default, present the assumptions, wait for the user's answer, update the story with any corrections, and then apply. However, if the user explicitly says `"apply story directly"`, `"just apply"`, `"skip"`, or anything clearly indicating they do not want to confirm assumptions first, apply to ADO immediately without waiting (and briefly note any assumptions made in your summary).

---

## Logical Questions & Suggestions

Right after listing **Assumptions to confirm** (and **before** applying to ADO), critically question the story's **business logic, domain rules, and edge cases**. Do not just accept the prompt as complete — think like a senior Business Analyst and look for missing constraints, contradictory states, or real-world scenarios that could break data integrity or clinical/business safety.

### What to question

Check for gaps across these areas (ask only the ones that genuinely apply to the story):
- **Concurrency & cardinality limits**: How many active records can exist at once? (e.g., *Can a patient have more than one active pregnancy at the same time?*)
- **Timing, intervals & date rules**: Is there a minimum/maximum time between events, overlapping date restrictions, backdating limits, or auto-expiration? (e.g., *Should there be a minimum time gap between ending one pregnancy and starting a new one?*)
- **Lifecycle & state transitions**: What happens on edit, cancel, close, or reopen? What if a linked record (visit, order, invoice, episode) is cancelled or closed later?
- **Cross-role & cross-module impact**: Could another screen, role, or module create or modify the same data, or be affected by it? What happens to existing/historical records?
- **Clinical / business sanity checks**: Age/gender applicability, duplicate prevention, zero/negative/out-of-range values, or whether a hard block vs. a soft warning with override is better.

### How to present them

1. **Place them right after `Assumptions to confirm`**, under a heading **Logical Questions & Suggestions**, numbered `L-1`, `L-2`, ...
2. **Every item must pair a logical question with a concrete suggestion** that the user can **apply** or **ignore**:
   > **L-1** Can a patient have more than one active pregnancy at the same time? *Suggestion: Limit to one active pregnancy per patient and block adding a new one until the current pregnancy is closed/delivered. (Apply or ignore?)*
   > **L-2** Should there be a minimum time interval between closing/ending one pregnancy and recording a new one? *Suggestion: Show a warning (or block) if a new pregnancy is started within X weeks of the previous pregnancy's end date. (Apply or ignore?)*
3. **Wait for the user's answer before applying to ADO** (unless the user explicitly asked to apply directly, e.g. `"apply story directly"`, `"just apply"`, `"skip"`). Never silently bake unconfirmed suggestions into the story.
4. **Update the draft if applied.** For every suggestion the user chooses to apply, update the User/System Scenario table, Data Sections, Acceptance Criteria, and Alerts & Messages before applying to ADO. If the user ignores a suggestion, leave it out.

---

## Styling Rules for ADO (read before writing any HTML)

ADO's rich-text sanitizer keeps **inline `style` attributes** but strips `<style>` blocks, `class` attributes, and scripts. So:

- **Inline CSS only.** Every style goes in a `style="..."` attribute.
- **Safe properties only:** `color`, `background-color`, `border`, `border-left`, `border-collapse`, `width`, `vertical-align`, `text-align`, `padding`, `margin`, `font-size`, `font-weight`, `display:inline-block`, `min-width`. No flexbox, grid, positioning, or shadows.
- **Every block, table header, or table cell that has a `background-color` must also set `color:#323130` (or an explicit dark text color).** ADO's dark theme turns default text white, which becomes unreadable on a light background.
- **Tables ONLY for User/System Scenario.** The **User/System Scenario** section must be an HTML `<table>`. Do not use `<table>` anywhere else in the story (not for layout, Story Statement, Data Sections, Acceptance Criteria, or Alerts & Messages).
- **No line breaks in the HTML.** Send the `description` and `acceptance_criteria` values as one continuous line, with no newline characters anywhere, and use `<br>` for every line break you want to see. ADO's editor treats a newline after a `<br>` inside a block as a paragraph break, so it splits the block into two copies with the same style. In PBI 50612 the story callout came out as two boxes ("As a physician," alone in the first box) and every AC card split after its title line. The templates below are already written on one line; keep them that way when you fill them in.
- **Palette** (Fluent / ADO colors, so the story looks native):

| Use | Color |
|-----|-------|
| Accent / story callout / WHEN | `#0078D4` border, `#F3F9FD` background |
| GIVEN | `#605E5C` |
| THEN | `#107C10` |
| USER scenario card | `#0078D4` left border and label, `#C7E0F4` border, `#F3F9FD` background |
| SYSTEM scenario card | `#605E5C` left border and label, `#E1DFDD` border, `#FAF9F8` background |
| Flow arrow, alternate-path dashes | `#A19F9D` |
| Muted text (types, notes, Arabic label) | `#605E5C` |
| Neutral border (field blocks, AC cards) | `#E1DFDD` / `#C8C6C4` |
| Error message | `#A4262C` border, `#FDE7E9` background |
| Warning message | `#C19C00` border, `#FFF4CE` background |
| Info message | `#0078D4` border, `#DEECF9` background |
| Success message | `#107C10` border, `#DFF6DD` background |

(This palette table is guidance for you only — never put a table in the story.)

---

## Description Format

### Structure

```
Story statement callout   (As a / I want to / so that — accent left border)
Context paragraph         (1–2 sentences of scope)
Navigation line           (Module › Screen › Action)
User/System Scenario      (HTML table: # | User | System)
Data Sections             (one block per INPUT field, numbered F-01, F-02, ...)
```

### Rules for the Description

- **Story statement**: Always first, in the accent callout. Each of *As a / I want to / so that* on its own line with the keyword bold.
- **Context paragraph**: 1–2 sentences explaining scope.
- **Navigation**: Always include. Separate levels with `&rsaquo;`.
- **User/System Scenario**: **Must be an HTML `<table>` with side-by-side User and System columns.** Use three columns: `#` (step number: `1`, `2`, `3`...), `User` (`#0078D4` header on `#F3F9FD` background), and `System` (`#605E5C` header on `#FAF9F8` background). Pair the user action on the left with the system response on the right; for consecutive system-only steps, put `&mdash;` in the `User` cell. Alternate or exception paths go inside the `System` cell they branch from, as `&#8627;` lines in a dashed-left-border block. Never use `<ol>`, `<ul>`, cards, or a stacked `Actor | Action / System Response` layout for the scenario.
- **Data Sections**: One block per **input field** (fields the user interacts with or enters data into). The field code `F-XX` is the item number. Each block shows: code + English name, Arabic name, field type · input type (Mandatory/Optional), then notes. Do NOT include display-only elements (labels, tooltips, read-only text, banners, grids, popups, sections, states) — only actual user inputs (text boxes, dropdowns, checkboxes, toggles, buttons, number inputs, date pickers, etc.).
- **No Channels, Is Data Changed, or Is Database Impacted**: These were removed from the template. Do not include them.
- **No Open Points section**: Never add an "Open Points", "Open Questions", "Questions" or similar section to the Description or Acceptance Criteria. Anything unresolved is asked to the user in chat (as an assumption to confirm) and settled before the story is written. The story in ADO holds only agreed behavior.
- **No Technical Reference section unless asked**: Never add a **Technical Reference (For Guidance Only)** section (or any implementation/code details) to a user story unless the user explicitly asks for it. Anything related to actual implementation must **never** be placed in Acceptance Criteria. If the user does ask for a Technical Reference section, put it in the Description with an explicit disclaimer that it is for guidance only, and keep it strictly high-level (**API name, configuration name, or a table suggestion is the most you should mention** — never include code-only internals such as controllers, manager/factory classes, method names, file paths, repositories, or internal code enums). Focus the story on business goals, business logic (what, why, and how at the business level), inputs, and outputs.

### HTML Template — Story Statement, Context, Navigation

```html
<div style="border-left:4px solid #0078D4;background-color:#F3F9FD;color:#323130;padding:10px 14px;margin:0 0 12px 0;"><b>As a</b> [specific role],<br><b>I want to</b> [action],<br><b>so that</b> [value].</div><p>[Context paragraph: what this story covers.]</p><p><b>Navigation:</b> [Module] &rsaquo; [Screen] &rsaquo; [Action]</p>
```

### HTML Template — User/System Scenario (HTML Table)

Use an HTML `<table>` with inline CSS and side-by-side `User` and `System` columns. Repeat `<tr>` rows for each step (use `&mdash;` in the `User` cell for system-only steps).

```html
<h3>User/System Scenario</h3>
<table style="border-collapse:collapse;width:100%;margin:0 0 12px 0;">
<thead>
<tr>
<th style="border:1px solid #E1DFDD;background-color:#F3F2F1;color:#323130;padding:6px 10px;text-align:center;width:44px;font-weight:600;">#</th>
<th style="border:1px solid #E1DFDD;background-color:#F3F9FD;color:#0078D4;padding:6px 10px;text-align:left;width:36%;font-weight:600;">User</th>
<th style="border:1px solid #E1DFDD;background-color:#FAF9F8;color:#605E5C;padding:6px 10px;text-align:left;font-weight:600;">System</th>
</tr>
</thead>
<tbody>
<!-- User + System step, with optional alternate paths -->
<tr>
<td style="border:1px solid #E1DFDD;background-color:#F3F2F1;color:#323130;padding:6px 10px;text-align:center;vertical-align:top;font-weight:600;">1</td>
<td style="border:1px solid #E1DFDD;background-color:#F3F9FD;color:#323130;padding:6px 10px;vertical-align:top;">[user action]</td>
<td style="border:1px solid #E1DFDD;background-color:#FAF9F8;color:#323130;padding:6px 10px;vertical-align:top;">[system response]<div style="border-left:2px dashed #A19F9D;margin:6px 0 0 2px;padding:0 0 0 10px;color:#605E5C;">&#8627; [alternate path: if X, the system ...]<br>&#8627; [another alternate path]</div></td>
</tr>
<!-- System-only step -->
<tr>
<td style="border:1px solid #E1DFDD;background-color:#F3F2F1;color:#323130;padding:6px 10px;text-align:center;vertical-align:top;font-weight:600;">2</td>
<td style="border:1px solid #E1DFDD;background-color:#F3F9FD;color:#605E5C;padding:6px 10px;vertical-align:top;">&mdash;</td>
<td style="border:1px solid #E1DFDD;background-color:#FAF9F8;color:#323130;padding:6px 10px;vertical-align:top;">[next system response]</td>
</tr>
</tbody>
</table>
```

Omit the inner dashed `<div>` when the step has no alternate paths. The template is split into lines and comments here only so it is easy to read. In the value you send to ADO, drop the comments and join everything into one line with no whitespace or newlines between tags (see **No line breaks in the HTML** above).

### HTML Template — Data Sections (one block per input field)

```html
<h3>Data Sections</h3><div style="border-left:3px solid #C8C6C4;padding:4px 12px;margin:0 0 10px 0;"><b>F-01&nbsp;&nbsp;[English name]</b>&nbsp;&nbsp;<span dir="rtl" style="color:#605E5C;">[Arabic name]</span><br><span style="color:#605E5C;font-size:12px;">[Text / Dropdown / Checkbox / Toggle / Button / Number / Date] · [Mandatory / Optional / -]</span><br>[Notes: behavior, defaults, validation, source of values.]</div>
```

---

## Acceptance Criteria Format

The Acceptance Criteria field uses **Given / When / Then** scenarios, one styled card per AC.

### Rules for the Acceptance Criteria

- **Numbering**: Each AC gets a code `AC-01`, `AC-02`, ... followed by a short scenario title (3–8 words).
- **Given / When / Then**: Every AC has at least one GIVEN, exactly one WHEN, and at least one THEN. Use **AND** for additional lines; an AND takes the color of the keyword it continues.
- **One behavior per AC**: If you need two WHENs, write two ACs.
- **Observable and testable**: Every THEN describes something a tester can verify on screen or in data.
- **Business behavior only (no implementation details)**: ACs describe business behavior, inputs, outputs, and what the user sees — never how the logic is coded, which internal fields/IDs/patterns are matched, or whether a configuration vs. a table is used. Put any technical hints in the Description's *Technical Reference (For Guidance Only)* block instead.
- **Specific personas**: The GIVEN names the role (pharmacist, nurse, doctor, ...), never "the user".
- **Cross-reference messages**: If a THEN shows a message, append the message code in italics: `<i>(MSG-01)</i>`.
- **Keyword alignment**: Keywords use `display:inline-block;min-width:52px;` so the clauses line up. If ADO drops it, the card still reads correctly.

### HTML Template — Acceptance Criterion Card

Do not add an "Acceptance Criteria" heading — ADO already labels the field. The field starts directly with the AC-01 card.

```html
<div style="border:1px solid #E1DFDD;border-left:4px solid #0078D4;padding:8px 12px;margin:0 0 10px 0;"><b>AC-01&nbsp;&nbsp;·&nbsp;&nbsp;[Short scenario title]</b><br><span style="display:inline-block;min-width:52px;color:#605E5C;font-weight:600;">GIVEN</span> [precondition, naming the role]<br><span style="display:inline-block;min-width:52px;color:#605E5C;font-weight:600;">AND</span> [additional precondition]<br><span style="display:inline-block;min-width:52px;color:#0078D4;font-weight:600;">WHEN</span> [single action or event]<br><span style="display:inline-block;min-width:52px;color:#107C10;font-weight:600;">THEN</span> [observable outcome] <i>(MSG-01)</i><br><span style="display:inline-block;min-width:52px;color:#107C10;font-weight:600;">AND</span> [additional outcome]</div>
```

---

## Alerts and Messages Format

Alerts and Messages live **inside the Acceptance Criteria field**, after the AC cards. One card per message, colored by type. Only include this section if the story has messages.

### Rules

- **Code**: `MSG-XX` format, followed by a type label: `ERROR`, `WARNING`, `INFO`, `SUCCESS`.
- **Triggered by**: The AC code(s) that show this message.
- **Text**: English line, then Arabic line (`dir="rtl"`).
- **Colors**: Use the message palette above for the left border and background, and always set `color:#323130`.

### HTML Template — Message Card (Warning shown)

```html
<h3>Alerts and Messages</h3><div style="border-left:4px solid #C19C00;background-color:#FFF4CE;color:#323130;padding:8px 12px;margin:0 0 8px 0;"><b>MSG-01</b>&nbsp;&nbsp;<span style="font-size:11px;font-weight:600;">WARNING</span>&nbsp;&nbsp;<span style="color:#605E5C;font-size:12px;">Triggered by AC-03, AC-04</span><br>[English text]<br><span dir="rtl">[Arabic text]</span></div>
```

For the other types, swap the border and background: Error `#A4262C` / `#FDE7E9`, Info `#0078D4` / `#DEECF9`, Success `#107C10` / `#DFF6DD`.

---

## Complete Field Mapping

| ADO Field | Content |
|-----------|---------|
| `description` (System.Description) | Story statement callout + Context + Navigation + User/System Scenario (`<table>`) + Data Sections |
| `acceptance_criteria` (Microsoft.VSTS.Common.AcceptanceCriteria) | Given/When/Then AC cards (no heading) + Alerts and Messages cards (if any) |
| `assigned_to` (System.AssignedTo) | The logged-in user, as `Display Name <ANDALUSIA\Account>` from `ado_get_current_identity` |
| `custom_fields` → `Custom.Ticketnumber` | Ticket number given by the user |
| `custom_fields` → `Custom.BusinessValueCategory` | Confirmed category (Compliance & Risk / Customer & Strategic Value / Cost & Efficiency) |
| `custom_fields` → `Custom.BusinessImpactValue` | Confirmed 1–2 line business impact |
| `custom_fields` → `Custom.Impactlevel` | Confirmed impact level (default suggestion: High) |
| `tags` (System.Tags) | Leave empty. Set only when the user explicitly asks for tags, and use exactly the tags they name |

Description and Acceptance Criteria accept HTML. Set them and every confirmed custom field in the same update call.

---

## Anti-Patterns

- **Do NOT** write the User/System Scenario as cards, a numbered list, or a bulleted list — it **must** be an HTML `<table>`.
- **Do NOT** use `<table>` anywhere else in the story (not for Story Statement, Data Sections, Acceptance Criteria, or Alerts & Messages) — use styled blocks for those.
- **Do NOT** add an "Acceptance Criteria" heading inside the Acceptance Criteria field.
- **Do NOT** write single-sentence "The system must..." ACs — every AC is Given/When/Then.
- **Do NOT** put more than one WHEN in an AC — split it.
- **Do NOT** use `<style>` blocks, `class` attributes, flexbox, or grid — ADO strips them.
- **Do NOT** set a `background-color` without also setting `color:#323130` (or an explicit dark text color).
- **Do NOT** put newline characters anywhere in the `description` or `acceptance_criteria` HTML. A newline after `<br>` makes ADO split the box in two. Send each field as one line.
- **Do NOT** include Channels, Is Data Changed?, or Is Database Impacted? — these were removed from the template.
- **Do NOT** add an Open Points / Open Questions section (or any list of unresolved questions) to a story. Ask the user in chat instead, and when reformatting an existing story that has one, settle its points with the user and remove the section.
- **Do NOT** use "User" as the persona — be specific (doctor, pharmacist, lab user, nurse, receptionist, patient, admin).
- **Do NOT** create or update a PBI in ADO before the user has answered both **Assumptions to confirm** and **Logical Questions & Suggestions** — **unless** the user explicitly says `"apply story directly"`, `"just apply"`, `"skip"`, or otherwise indicates they want it applied without checking first.
- **Do NOT** refuse to apply or force an extra confirmation round when the user explicitly says `"apply story directly"` (or similar). Apply right away and briefly note any assumptions/suggestions afterward.
- **Do NOT** skip questioning the story's business logic — always list **Logical Questions & Suggestions** (`L-1`, `L-2`, ...) right after **Assumptions to confirm** with concrete suggestions the user can apply or ignore.
- **Do NOT** skip the module identification step — always determine the module before drafting.
- **Do NOT** draft without first suggesting the custom-field values — including **Business Impact Value** (`Custom.BusinessImpactValue`, the 1–2 line text field, not just the `Cost & Efficiency` / category picklist) — and asking the user to confirm them, even when you are confident.
- **Do NOT** write a suggested custom-field value to ADO unless the user accepted it, and **do NOT** invent a Ticket Number.
- **Do NOT** keep asking for custom fields after the user says to skip. Apply, and let ADO's required-field rules decide.
- **Do NOT** apply a story without setting Assigned To to the logged-in user, and **do NOT** guess an email for it. Use `ado_get_current_identity`.
- **Do NOT** present or apply a draft without an **Assumptions to confirm** list and **Logical Questions & Suggestions** list. If you truly have none, say so in one line.
- **Do NOT** finish a user story without updating `hmis-system-knowledge` (Step 2 — Write back) with every discovered fact, decision, or user correction.
- **Do NOT** turn an unverified guess about how the screen works (e.g. "multiple items at once") into a scenario step or AC without listing it as an assumption.
- **Do NOT** include display-only elements (labels, tooltips, read-only text, banners, grids, popups, sections, states) in Data Sections — only actual user input fields.
- **Do NOT** add tags (System.Tags) to a story unless the user explicitly asks for them, and then add only the tags they name. Never assume or infer tags from the feature, module, design file, or story content, and do not add them "for grouping" on your own.
- **Do NOT** add a **Technical Reference** section (or implementation/technical details) to a user story unless the user explicitly asks for it. If asked, keep it high-level (API names, configuration names, or table suggestions at most) — never put code-level internals (controllers, class names, method names, file paths, or internal code enums) anywhere in a story.
