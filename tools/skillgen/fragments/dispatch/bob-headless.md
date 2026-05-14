**Step B2 - Extract with the headless backend (Bob)**

> **Bob platform:** Bob has no parallel subagent tool, so semantic extraction runs through graphify's own LLM backend instead of a subagent fan-out. The command below writes its result as a chunk file so Step B3 collects it exactly as it would a subagent's.

```bash
$(cat graphify-out/.graphify_python) -c "
import json, sys
from pathlib import Path
from graphify.llm import detect_backend_with_source, extract_corpus_parallel

INPUT_PATH = Path('graphify-out/.graphify_root').read_text(encoding=\"utf-8-sig\").strip()
uncached = [line for line in Path('graphify-out/.graphify_uncached.txt').read_text(encoding=\"utf-8\").splitlines() if line]
backend, source = detect_backend_with_source()
if backend is None:
    print('NO_BACKEND: no LLM API key found. Set GEMINI_API_KEY (or another supported key), or extract the files inline as described below.')
    sys.exit(3)
print(f'Extracting {len(uncached)} uncached files via {backend} ({source})...')
result = extract_corpus_parallel([Path(f) for f in uncached], backend=backend, root=Path(INPUT_PATH))
Path('graphify-out/.graphify_chunk_01.json').write_text(json.dumps(result, indent=2, ensure_ascii=False), encoding=\"utf-8\")
print(f'Semantic: {len(result[\"nodes\"])} nodes, {len(result[\"edges\"])} edges')
"
```

If the command printed `NO_BACKEND` and the user does not want to set a key, extract the files yourself: read each file listed in `graphify-out/.graphify_uncached.txt` and write one JSON result per chunk of 20-25 files to `graphify-out/.graphify_chunk_0N.json`, following the extraction prompt below. Never prompt for `ANTHROPIC_API_KEY`.

Subagent prompt template:

See `references/extraction-spec.md` for the exact extraction prompt (JSON schema, node-ID rules, confidence rubric, frontmatter, hyperedge, and vision rules). Load it only when you extract inline, and only when at least one file is a doc, paper, or image; a pure-code corpus has skipped Part B and never reads it.
