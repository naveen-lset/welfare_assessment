# Welfare Assessment Module

A standalone, mobile-first prototype for a **Welfare Assessment** module. It lets users
create welfare assessment templates, configure sections/questions/checklists, version them,
assign them to entities + users, and schedule assessments.

This is a **separate project** — it does not depend on any existing module's source. It only
**borrows the visual language** from [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md) (the Antz / Apple-Health
design system) so it feels like a natural extension of the existing Assessment module.

## Stack

Single self-contained file — **everything is inlined in `index.html`** (CSS in `<style>`, data + app in `<script>`). No build, no separate files. Just `open index.html`.

The visual language and interaction patterns are aligned to the **reference screens** in `Ref_Screens/` (the existing Assessment module): dark-teal stat header, Types|Templates tabs, mint-filled form fields, the chip+checkbox+expandable-footer selector, navy segmented stat card on detail, bottom-sheet drill-downs, green FAB.

## Data model

- **Template** owns `sections: [{ name, cat, items }]`. Each **section** maps to a welfare domain
  category (Physical Health / Behaviour / Nutrition / Environment / Mental Wellbeing) for color,
  or is custom. Each **item** is configured inline: `{ name, desc, rt (response type), required, +unit/min/max/options }`.
  Plus `checklist`, `entityType`, `entityIds`, `userIds`, `schedule {enabled,start,due,frequency,reminders}`,
  `version`, `status`, `assignments`.
- **Response types (7):** Text, Numeric Value, Rating Scale, Single Select, Multi Select, Yes/No, Attachment.
- **Assessment Type library** (`ASSESSMENT_TYPES`) = reusable items surfaced on the home **Types** tab
  and via **"Choose from library"** in the item sheet (reduces typing). Library is independent of any
  one template; adding from it copies the config into the template's item.

## Screens / router (`STATE.view`)

- `home` — teal stat header (Templates / Assessment Types) + **Templates | Types** tabs; FAB.
- `editor` — **single scrollable form** (the hero of the app, NO wizard/stepper):
  1. **Airy title zone** — inline title, optional description, Draft/Active, category; completeness bar in header.
  2. **Assessment Builder (hero)** — color-accented section cards with inline items (response-type icon
     tiles); quick-add domain chips; per-item sheet (inline config + "Choose from library").
  3–6. **Config cards** (always open, each with a header **+** action and a live summary line):
     Checklist, Entity Assignment, Responsible Users, Schedule (enable toggle → dates/frequency/reminders
     + Follow-up note). No collapse chevrons.
  Sticky footer: Save Draft / Publish → Review & Publish sheet. (Per feedback: no in-form Summary card,
  no "Assessment Structure" eyebrow, no category picker; Status sits in its own container.)
- `detail` — teal header + edit pencil + navy **Sections / Items / Assigned** segmented card; Edit / Assign footer.
- `assign` — standalone re-assign flow (entity → users → schedule → summary) for already-published templates.

## Design intent (hierarchy)

Builder dominates (largest, highest, color-coded). Entities/Users are medium priority (collapsed,
clear summaries). Schedule is lowest (collapsed, off by default). Never an endless equal-card form —
weight and disclosure follow importance. **Known gotcha:** `.body` is a flex column, so any child with
`overflow:hidden` needs `flex-shrink:0` (see `.body>*`) or it collapses to 0 height.

## Scope (current phase)

Design **only** these 5 areas. **No assessment-execution screens.**

1. **Template Listing** — cards (name, description, entity type, #sections, #questions, status,
   last updated), actions (View · Edit · Duplicate · Archive · Assign), search + filter + sort,
   CTA "Create Welfare Assessment", empty state.
2. **Template Creation** — 4-step wizard:
   1. Basic Information — Name*, Description, Assessment Category, Status (Draft/Active)
   2. Assessment Structure — sections → questions; 8 question types (Text, Number, Rating Scale,
      Single Select, Multi Select, Yes/No, Observation, Attachment); add/edit/duplicate/delete/reorder
   3. Checklist Builder — reusable items, Mandatory/Optional; add/edit/delete/reorder
   4. Review & Publish — counts; Save Draft / Publish
3. **Template Editing** — edit info/sections/questions/checklist, with **version management**.
4. **Entity Assignment** (separate flow) — Species · Animals · Sites · Sections · Enclosures;
   single + multi select.
5. **User Assignment + Scheduling** — roles (Vet, Keeper, Curator, Welfare Officer, Manager),
   single/multi, avatar chips; schedule (start/due date, time, repeat, reminders, auto-follow-up
   toggle); Assignment Summary → Save / Schedule.

## Important rules

- **Follow DESIGN-SYSTEM.md strictly.** Mint page `#EFF5F2`, white cards, ONE green accent
  `#006D35`, Inter, soft teal-tinted shadows, rounded corners, bottom-sheet modals, inline SVG.
- **Template lifecycle Status (Draft / Active) IS required** on templates. This is *template*
  state, not per-record workflow. Do **NOT** add Pending/Overdue/Completed/approval states to
  *assessment records* (the design system forbids a record lifecycle).
- **Versioning:** a Published template is not edited in place. Editing a published template forks
  a new **Draft V2**; publishing V2 makes new assessments use V2 while completed assessments keep
  V1. Surface this in the Edit flow.
- **Assignment is a separate flow** from creation — one template can be assigned many times to
  different entities without duplicating the template.
- **Notes & Follow-up integration** are configuration-only this phase (toggles/placeholders); do
  not redesign those modules or build execution screens.
- Mobile-first, progressive disclosure, smart empty states, accessible.
