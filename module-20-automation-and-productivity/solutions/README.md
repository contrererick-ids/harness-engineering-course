# Module 20 — Solutions

## 03 · Idempotent Processor Skeleton (Reference)

```python
import argparse, hashlib, json, logging, pathlib
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")
STATE = pathlib.Path("state.json")

def file_hash(p: pathlib.Path) -> str:
    return hashlib.sha256(p.read_bytes()).hexdigest()

def main(dry_run: bool):
    state = json.loads(STATE.read_text()) if STATE.exists() else {}
    for p in sorted(pathlib.Path("inbox").glob("*")):
        h = file_hash(p)
        if state.get(str(p)) == h:
            logging.info("skip %s (unchanged)", p.name); continue
        logging.info("process %s", p.name)
        if not dry_run:
            text = extract_text(p)                  # pypdf / docling
            notes = summarize_to_notes(text)         # LLM with structured output + validation
            pathlib.Path("notes", p.stem + ".md").write_text(notes, encoding="utf-8")
            state[str(p)] = h
    if not dry_run:
        STATE.write_text(json.dumps(state, indent=2))

if __name__ == "__main__":
    ap = argparse.ArgumentParser(); ap.add_argument("--dry-run", action="store_true")
    main(ap.parse_args().dry_run)
```
