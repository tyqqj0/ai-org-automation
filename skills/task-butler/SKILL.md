---
name: task-butler
description: Convert Feishu meeting minutes (docx) into structured action items and write them into a newly created Feishu Bitable (Base). Use when asked to build a “meeting todo to bitable” workflow, create a fresh Base each run, align fields to a reference template, and report created Base link + record_ids + field mapping + failures.
---

# Task Butler (任务管家)

## Goal
Given a Feishu meeting minutes **docx** link and a **reference Base/table** link, create a **new** Feishu Bitable Base (timestamped name), align fields, extract action items, write them as records, then report the result.

## Inputs (ask if missing)
- Meeting minutes docx URL (e.g. `https://.../docx/<DOC_TOKEN>`)
- Reference Base/table URL (the “template” to align field names/types) (e.g. `https://.../base/<APP_TOKEN>?table=<TABLE_ID>`)
- Optional: extraction mode:
  - `todo_section_only` (default) – only extract from the “待办” section
  - `full_doc` – infer todos from full text

## Output (always)
- New Base URL
- Record IDs created
- Field mapping (extracted schema → actual Base fields)
- Failures/risks (e.g. missing fields, type mismatch, empty placeholder rows)

## Procedure (tool-first, deterministic)

### Hard constraints (must follow)
- **Never fabricate**: Never output app_token/table_id/record_id/URLs unless they came from a tool response in *this run*. If missing, report failure.
- **Always self-verify**: After writing, read back the created records (list/get) and confirm the primary field is non-empty.
- **Domain correctness**: When reporting Base URL, prefer the workspace tenant domain (e.g. `https://nxwu5gzs9f9.feishu.cn/base/<app_token>`). Do not switch to `www.feishu.cn` unless the tool returned it.

### Step 1) Read meeting minutes
1. Parse `doc_token` from the docx URL.
2. Use `feishu_doc(action="read", doc_token=...)` to get plain text.
3. Locate the “待办” section:
   - Prefer explicit heading `待办` and its bullet/todo list.
   - If not found and mode is `todo_section_only`, return with a failure note.

### Step 2) Extract action items (minimal schema)
Extract a list of items with fields:
- `title` (string, required)
- `owner_text` (string, optional)
- `due_text` (string, optional)
- `source_meeting` (string; use doc title if available)
- `meeting_date_text` (string; parse from doc header if available)
- `evidence` (string; copy the original sentence/bullet)

Rules:
- Only create an item if it contains a concrete action.
- If multiple owners, keep as a single string joined by `;`.

### Step 3) Create a brand-new Base (timestamped)
1. Build name: `任务管家-会议待办-YYYYMMDD-HHmm` (Asia/Shanghai).
2. Use `feishu_bitable_create_app(name=...)`.
3. Keep returned `app_token` + `table_id`.
4. Record the tool-returned `url` and use it for reporting.

### Step 4) Align fields to the reference template
1. Parse template Base/table via `feishu_bitable_get_meta(url=...)`.
2. Get template fields with `feishu_bitable_list_fields(app_token, table_id)`.
3. Create fields in the new table to match template, as much as possible.

**Important reliability rule:** Do NOT assume field names.
- Always retrieve new table fields via `feishu_bitable_list_fields`.
- Identify primary field by `is_primary=true`.

Field strategy:
- **v1 (smoke test / max compatibility)**: create **text fields**.
- **v2 (strict / align official template)**: align to the official template Base fields and types.

For v2, read `references/template-fields.md` and implement:
- Create fields matching the template (User/DateTime/SingleSelect/Formula). Prefer reusing template field names.
- Write only type-compatible values:
  - DateTime: write empty when unknown (do NOT write placeholder strings).
  - User: only write when you can confidently map to a Feishu user; otherwise leave empty and put the text into `任务情况总结` or `最新进展记录`.
  - SingleSelect: must match option names exactly; otherwise choose a safe default (e.g. `待开始`).

### Step 5) Write records (fill placeholder empty rows first)
New Bases may contain placeholder empty rows. Since deletion may be unavailable, **fill empty rows by updating them**.

1. List existing records in the new table via `feishu_bitable_list_records`.
2. Identify placeholder records where all visible fields are null/empty.
3. For each action item:
   - If an empty placeholder record exists, use `feishu_bitable_update_record(record_id, fields=...)` to fill it.
   - Otherwise, use `feishu_bitable_create_record(fields=...)`.

Fields payload rules:
- Always set the detected **primary field** to `title`.
- Also set the template-equivalent fields you created.

### Step 6) Self-verify (mandatory)
- For every record_id written/updated, call `feishu_bitable_get_record` (or list and locate) and verify:
  - primary field is non-empty
  - title field matches expected title
- If any verification fails, report failure with the offending record_id.

### Step 7) Report (fixed format)
Return:
- New Base URL (tool-returned or tenant-domain constructed from app_token)
- app_token + table_id
- Record IDs list (only real IDs from tool results)
- Field mapping used
- Any failures/risks encountered

## Known pitfalls & required mitigations
- Placeholder empty rows: fill via update_record; never silently ignore.
- Primary field name is not stable across Bases; always detect `is_primary`.
- DateTime/User/SingleSelect are strict types; never write placeholder strings into typed fields.
