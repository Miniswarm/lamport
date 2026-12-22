# Challenge 8: the #276 CoWoS-R HBM4 design with HBM4 at the cost guide's USD 500 per 36 GB stack

This entry is the design of #276 (lyjlcbhtq), unchanged: one 7 nm logic die of 471.719 mm2, four
8-high 24 GiB HBM4 stacks, a fan-out organic RDL interposer. The design, its sizing and its package
model are #276's work, and its notes are in `hbm4_cowos_r.md` in that pull request. This file changes
two numbers in the silicon file and nothing else.

## What changes and why

Silicon Analysts prints two factory-gate estimates for the same HBM4 stack (36 GB, 12-high), on two
pages that are both dated November 2026:

| page | text | per GiB |
|---|---|---|
| [cost guide](https://siliconanalysts.com/guide/semiconductor-costs), FAQ | "approximately $500 per 36GB 12-high stack" | 13.8889 |
| [HBM pricing](https://siliconanalysts.com/data/hbm-pricing) | "~$550 per 36GB stack (12-hi)", "$15.28/GB" | 15.2778 |

#276 uses the 550. This entry was first filed at the midpoint of the two (USD 525 per stack,
14.59/GiB, cost 1,826.41) with a question to the maintainers about which page to read. The
maintainer chose the cost guide's USD 500 on #290: it sits inside the pricing page's stated
factory-gate band, and the USD 550 row is the one marked as an estimate and outside it. The file now
uses USD 500 per 36 GiB, which is USD 13.8889/GiB, rounded up to 13.89.

The cost guide's memory table also lists HBM4 at $500 against a 48 GB stack. That is a different
capacity from the FAQ's 36 GB 12-high stack, and that row is not used.

The HBM known-good-die scrap in `packaging.per_device` is proportional to the HBM4 cost, so it is
recomputed with #276's own formula and rounding:

| figure | #276 | this file |
|---|---|---|
| `memory.hbm.price`, USD/GiB | 15.28 | 13.89 |
| HBM4, 96 GiB | 1,466.88 | 1,333.44 |
| `packaging.per_device` | 237.55 | 221.87 = 0.115829 x 563.2 + 0.117466 x 1,333.44, rounded up |
| `packaging.per_mm2` | 0.1474 | 0.1474 (does not depend on the HBM4 price) |
| cost | 1,900.43 | 1,751.31 |

Timing does not change: the sizer picks the same 23-array point at TPOT 9.81 ms.

## Scorer output

```text
cost 1,751 USD at TPOT 9.81 ms; 0 of 15 silicon figures assumed; 1 published as a range, taken at the midpoint
```

The range in that line is the 7 nm wafer price, as in #276; the HBM4 price is a single published
figure.
