---
name: task-butler
description: Convert Feishu meeting minutes (docx) into structured action items and write them into a newly created Feishu Bitable (Base). Use when asked to build a “meeting todo to bitable” workflow, create a fresh Base each run, align fields to a reference template, fill placeholder empty rows, and produce a verifiable report with tool-returned base url/app_token/table_id/record_ids.
---

# Task Butler (任务管家)

## Goal
Given a Feishu meeting minutes **docx** URL and a **template Base/table** URL, run an end-to-end pipeline:
1) read docx → 2) extract TODOs → 3) create a brand-new Base → 4) align fields → 5) write records (fill placeholder rows first) → 6) read-back verify → 7) output a verifiable result.

## Inputs
- `docx_url` (required)
- `template_base_url` (required)
- `mode` (optional):
  - `execute` (default): must create Base + write records
  - `analyze-only`: only extract TODOs, no writes
- `extract_scope` (optional): `todo_section_only` (default) | `full_doc`
- `min_records` (optional): default 3

## Output (must be verifiable)
- Base URL (must be tool-returned or tenant-domain constructed from tool-returned app_token)
- app_token + table_id
- record_id list
- placeholder rows found/filled
- field mapping (+ downgraded fields if any)
- failures (if any)

---

## Minimal end-to-end execution spec (hard constraints)

### State machine
`INIT -> READ_DOC -> EXTRACT -> CREATE_BASE -> ALIGN_FIELDS -> WRITE -> VERIFY -> REPORT`

### Hard rules (violate = HARD_FAIL)
1) **No-stalling**: In `execute` mode, within 2 assistant messages you must perform the first Feishu tool call.
2) **No fabrication**: Never output any `app_token/table_id/record_id/url` unless it came from a tool response in *this run*.
3) **Write is mandatory** (`execute`): At least 1 successful write (create/update record) must occur.
4) **Tool receipt required**: After each tool call, emit a single-line receipt:
   - `TOOL_OK name=<tool_name> key=<doc_token|app_token|table_id|record_id>`
   - If tool errors: `TOOL_ERR name=<tool_name> error=<brief>`
5) **No state advance without receipt**: Do not enter the next state unless the previous tool call produced a TOOL_OK receipt.
6) **Verify is mandatory**: Every record_id written must be read back (get_record or list+locate) and verified: primary field non-empty.
7) **Time-box**: If no tool call occurs for 90 seconds → HARD_FAIL `E_NO_TOOL_CALL`.

### Completion criteria (`execute`)
You may declare success only if all are true:
- Base created (app_token)
- target table_id known
- >= `min_records` records written/filled AND verified

### Failure output format (must be structured)
Return a JSON with `status: "HARD_FAIL"`, `code`, `step`, `reason`, `next_action`.

---

## Procedure (execute mode)

### INIT
- Validate inputs.

### READ_DOC
- Parse doc_token from docx_url.
- Call `feishu_doc(action="read", doc_token=...)`.
- Emit `TOOL_OK name=feishu_doc.read key=<doc_token>`.

### EXTRACT
- Prefer extracting only from the “待办” section.
- Build a list of items (at least `min_records` if possible):
  - `title` (required)
  - `owner_text` (optional)
  - `due_text` (optional)
  - `evidence` (required)
  - `source_meeting` (doc title)
  - `meeting_date_text` (best-effort)

### CREATE_BASE
- Name: `任务管家-会议待办-YYYYMMDD-HHmm` (Asia/Shanghai).
- Call `feishu_bitable_create_app(name=...)`.
- Emit `TOOL_OK name=feishu_bitable_create_app key=<app_token>`.

### ALIGN_FIELDS (v2 strict by default)
- Parse template meta: `feishu_bitable_get_meta(url=template_base_url)`.
- List template fields: `feishu_bitable_list_fields(template_app_token, template_table_id)`.
- List new table fields: `feishu_bitable_list_fields(new_app_token, new_table_id)`.
- Identify primary field in the new table (`is_primary=true`).

**Field alignment strategy**
- Prefer to create a minimal aligned set (matching the official task-management template):
  - Primary text field (template primary)
  - User field (single)
  - DateTime field
  - SingleSelect fields (must match option names)
  - Formula fields may be skipped (optional) but must be reported as skipped

**Type strictness**
- DateTime: if unknown/unparsable → write empty.
- User: only write if can map to a valid Feishu user id; otherwise empty + note.
- SingleSelect: only write valid option names; otherwise choose safest default.

If strict type creation fails, record to `downgraded_fields[]` and fall back to Text for that field.

### WRITE (fill placeholder rows first)
- Call `feishu_bitable_list_records(new_app_token, new_table_id, page_size=50)`.
- Detect placeholder rows: records whose known fields are all null/empty.
- For each action item:
  - If placeholder exists → `feishu_bitable_update_record(record_id, ...)`
  - Else → `feishu_bitable_create_record(fields=...)`
- Always set the detected primary field value to `title`.
- Track every resulting record_id.

### VERIFY
- For each record_id, call `feishu_bitable_get_record`.
- Verify primary field is non-empty.

### REPORT (must be JSON only)
Output exactly one JSON object:

```json
{
  "status": "OK",
  "base": {"url": "...", "app_token": "...", "table_id": "..."},
  "placeholder": {"found": 0, "filled": 0},
  "record_ids": ["..."],
  "verify": [{"record_id":"...","primary":"..."}],
  "field_mapping": {"title":"<primary>", "owner":"...", "due":"...", "status":"..."},
  "downgraded_fields": [],
  "skipped_fields": [],
  "failures": []
}
```

## Notes
- Placeholder empty rows are expected in new Bases; deletion may be unavailable. Filling via update_record is the preferred fix.
- Prefer tenant domain links returned by tools (often `https://nxwu5gzs9f9.feishu.cn/base/<app_token>`).
