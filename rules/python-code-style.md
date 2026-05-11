## Control flow: dict instead of `if/elif` chains
 
When you have **3+ branches** that map key → value or key → function, use a dispatch dict. Don't stack `if/elif`.
 
This also applies to nested ternaries. If it goes past 1 level, refactor.
 
**Don't:**
```python
if type == "xlsx":
    return export_xlsx(data)
elif type == "csv":
    return export_csv(data)
elif type == "pdf":
    return export_pdf(data)
elif type == "json":
    return export_json(data)
```
 
**Do:**
```python
exporters = {
    "xlsx": export_xlsx,
    "csv":  export_csv,
    "pdf":  export_pdf,
    "json": export_json,
}
return exporters[type](data)
```
 
---
 
## File size: 500 lines max
 
- Before adding a new function to an existing file, check the current size.
- If the file already has 500+ lines, **stop and propose splitting into modules by responsibility** before continuing.
- Don't stack new functions in large files without asking first.
- Splitting criteria: group by domain/responsibility, not by type (avoid `utils.py`, `helpers.py`, `services.py` becoming dumping grounds).
---
 
## Duplication: extract before copying — DRY principle
 
- If the same Python logic appears 2+ times with small variations, **suggest refactoring before continuing** the implementation.
- Don't copy-paste. Ask if you should extract first — sometimes it's just a test being run and refactoring isn't needed yet.
---
 
## Imports
 
- All imports go at the **top of the file**.
- Don't use inline imports (inside functions or methods), except when strictly required to avoid circular imports — and in that case, leave a comment explaining why.
- Use `from __future__ import annotations` when needed (e.g. forward references, postponed evaluation of annotations).
---
 
## Type hints
 
- Always use type hints on function signatures (parameters and return).
- Avoid `typing.Any`. If you reach for `Any`, stop and consider a `TypedDict`, `Protocol`, `Union`, or generic instead.
- Exception: deserialization boundaries with external untyped JSON, where typing isn't feasible — annotate with `Any` and leave a comment explaining the boundary.
---
 
## Comments
 
**Comment:**
- Implementation decision (the "why", not the "what")
- Technical constraint or workaround with reason (e.g. "we need this flag in the connection string, otherwise date fields aren't parsed correctly")
- Chosen trade-off
- Reference to relevant issue/external context

**Don't comment:**
- What the code does (`# increment i` above `i += 1`)
- Obvious headers (`# imports`, `# main`)
- Restating the function name in other words
**Language:** always in **English**. Don't mix English and Portuguese in the same file.
 
When in doubt whether to comment: don't.
