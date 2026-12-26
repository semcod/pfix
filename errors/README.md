# Error Catalog — semcod/pfix

Consumer error catalog required by `wellmanifest/logs` for `semcod/pfix`.

## Operational Error Surface (`src/pfix/`)

| Exception / Classifier | Source | Summary |
| --- | --- | --- |
| `DiffParseError` | `src/pfix/diff_fixer.py` | Raised on malformed unified diffs (missing `+++`, invalid/missing `@@` hunk header, or no hunks). |
| `ImportErrorClassifier` | `src/pfix/classifiers.py` | Classifies import/module resolution errors. |
| `TypeErrorClassifier` | `src/pfix/classifiers.py` | Classifies Python type errors. |
| `DataStructureErrorClassifier` | `src/pfix/classifiers.py` | Classifies key/index/attribute errors. |
| `IOErrorClassifier` | `src/pfix/classifiers.py` | Classifies filesystem and I/O errors. |
| `SyntaxErrorClassifier` | `src/pfix/classifiers.py` | Classifies syntax errors. |

## Runbook Registration Rule

Whenever `semcod/pfix` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
