# Strange loops

A browser companion to the themes of *Gödel, Escher, Bach*, one chapter at a time. Tap blocks, steps, birds, frames, notes and ants, and the ideas of the book play out in front of you. The words and pictures here are original.

**[Open the gallery](https://robertboettchersf.github.io/godel-escher-bach/gallery.html)** · live site: https://robertboettchersf.github.io/godel-escher-bach/

## Chapters

| Chapter | What you do | Ada module |
| --- | --- | --- |
| MIU blocks | Apply four rules to coloured M, I and U blocks. The count of I blocks is never a multiple of 3, so MU stays out of reach. | `miu.wasm` |
| Endless steps | A runner closes half the remaining gap on every tap. | `steps.wasm` |
| Figure and ground | A field of triangles grows into birds. | `figure.wasm` |
| Recursion | Frames nest, a tree branches, and rabbit dots follow the counts. | `recursion.wasm` |
| Crab canon | The same line of letters and the same eight notes run forward and backward together. | `crab.wasm` |
| Ant fugue | Ants wander a field, food grows trails, and four voices enter on one short tune. | `ant.wasm` |

Three further chapters are drawn as closed tiles. The pages are in English (UK), German, Spanish and French. The stamp on every page matches [`version.txt`](version.txt); what changed in each version is in [docs/RELEASE-HISTORY.md](docs/RELEASE-HISTORY.md).

## Run locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. F9 shows the version, whether `miu.wasm` loaded, the current blocks, the path length and the last status.

## Checks

```sh
gprbuild -P tests/smoke.gpr && ./obj/native/smoke && ./obj/native/steps_smoke && ./obj/native/figure_smoke && ./obj/native/recursion_smoke && ./obj/native/crab_smoke && ./obj/native/ant_smoke
npm test
```

The MIU test searches every string reachable from MI up to length 12. The steps test checks that after n steps the gap is 1/2ⁿ and the sum stays below 1. The figure test checks that every cell belongs to one layer and that two swaps restore the picture. See [docs/BUILD.md](docs/BUILD.md) to rebuild the wasm, and [docs/WORKFLOW.md](docs/WORKFLOW.md) for the stamp.
