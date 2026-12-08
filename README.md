# Isaac Tiny Draughts

A deterministic English draughts engine for Make.fun’s December 2026 4 KB Python competition. The complete engine lives in `main.py` and uses the Python standard library.

It searches a padded bitboard with iterative-deepening alpha-beta, compulsory-capture extensions, a transposition table, and history-based move ordering. Each non-forced decision has a 30,000-node budget. It uses the last completed depth and plays a lone legal move immediately.

## Inspect the packed source

From the repository root, this prints the readable source without executing the engine:

```sh
python3 -c "import ast,base64,pathlib,zlib; tree=ast.parse(pathlib.Path('main.py').read_bytes()); data=next(n.value for n in ast.walk(tree) if isinstance(n,ast.Constant) and isinstance(n.value,bytes)); print(zlib.decompress(base64.b85decode(data)).decode())"
```

## Reproduce a practice trial

From the extracted competition kit, run:

```sh
node cli/makefun.mjs grade-local --kit . --bot /path/to/isaac-tiny-draughts --driver process
```

The engine requires no model or API key. The practice house varies between live runs.

## Local validation

Across 200 reproducible random legal playouts, the engine matched the kit referee’s full legal-move sets on 13,001 positions (67,635 moves). The resulting board after the selected move matched on all 13,001 positions. There were 484 positions offering a multi-jump.

On a local run of practice trial 1 the published engine completed 24 games with 5 wins, 14 draws and 5 losses. The supplied scorer reported 1,237 house-ladder Elo. It finished with 159.842 seconds on the trial clock. These are local practice results.
