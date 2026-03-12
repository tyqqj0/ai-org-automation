# Debug Log

This repo tracks development/debugging of the `task-butler` skill.

## 2026-03-12
- Built v1 flow: docx -> extract TODO -> create Base -> create fields -> write records.
- Identified default placeholder empty rows in newly created Bases; deletion not available via current toolset.
- Implemented strategy: fill placeholder rows via update_record first.
- Identified unstable subagent runs producing non-verifiable tokens/links; added constraints (no fabrication + self-verify).
- Verified subagent can call Feishu tools via feishu_app_scopes / drive info / bitable list_records.
- Next: rewrite SKILL.md with hard state-machine constraints + TOOL_OK receipts; consider scripts/ for deterministic execution.
