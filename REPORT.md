# Report: narwhals issue #4048, `maintain_order` for `DataFrame.join`

Ziyue Li · Track 1 · a group of one

- **Issue:** https://github.com/narwhals-dev/narwhals/issues/4048
- **Repository:** https://github.com/MaszaKZ/narwhals, branch `maintain-order-join` (code at commit `bba9b38b`)
- **Video:** https://youtu.be/4_4jCk3nwgI
- **Base:** narwhals `main` at `5f823edf`, the upstream head when I rebased on 2026-12-02
- **Environment:** Python 3.14, polars 2.2.0, pandas 3.1.1, pyarrow 26.0.1, on WSL2

## What I did

polars' `DataFrame.join` has a `maintain_order` argument that says which table's row order the result keeps. narwhals' `DataFrame.join` did not have it, so the call failed on every backend with `TypeError: DataFrame.join() got an unexpected keyword argument 'maintain_order'`.

`DataFrame.join` now takes `maintain_order` with the five values polars accepts. A call travels like this:

1. `DataFrame.join` checks the value and raises `ValueError` for an unknown one. `"none"` becomes `None`.
2. `BaseFrame._join` passes the value to the backend only when it is not `None`, so a call without it reaches the backend exactly as before.
3. polars 1.17 and later has the argument itself, and gets the value.
4. pandas-like backends, pyarrow and older polars call a shared fallback, `join_maintain_order` in `src/narwhals/_utils.py`. It adds a row-number column to each table, does the backend's normal join, sorts by the two row numbers with nulls last, and drops them. pandas results also get a fresh index.
5. pizzlies, a pure-Python backend that upstream added in November, has its own copy of the fallback, because it may import only narwhals' public API.

The change is 361 added lines in 10 files, in ten commits. The first commit is the failing test alone. The docstring describes the argument and has a doctest, and the new type `MaintainOrderJoin` is listed in the API reference. narwhals has no changelog file; its release notes are built from pull request titles.

**Tests.** Seven new tests in `tests/frame/join_test.py`, 34 cases per eager backend: each of the four orders on inner, left, full, semi, anti and cross joins, with duplicate and null keys; differently named keys; `None` and `"none"`; an unknown value; and the fresh index on pandas. Every expected row is polars' own output, not the AI's. To check the tests themselves, I planted ten bugs in the code, one at a time. The first six tests caught eight; the seventh test and a stricter `"none"` test catch the other two.

**Results**, all on the final code:

| Check | Result |
|---|---|
| Full suite, `make test-full-coverage` (9 backends) | 18825 passed, 0 failed |
| Coverage | one line uncovered, `tests/version_test.py:32`, which runs only in CI and is not mine |
| `make typing` (pyright, mypy, pyrefly), pre-commit hooks, docs build | clean |
| Doctests | 493 passed |
| pizzlies' own CI job | no new failures |
| `join_test.py` on polars 1.16.0 (the fallback) | 97 passed |
| `join_test.py` on pandas 2.2.3, modin, and cuDF on my GPU | 281, 68 and 89 passed |
| `join_test.py` on PySpark 3.5 and 4, which is lazy | 57 passed, the same as on upstream's base |
| `join_test.py` on narwhals' three old-version sets (down to pandas 1.3.4, pyarrow 13, polars 0.20.4) | 376, 380 and 380 passed |

## What is left undone

- **`LazyFrame.join` does not take the argument.** narwhals' lazy backends promise no row order.
- **Nothing is sent upstream.** There is no comment on the issue and no pull request. The proposal planned a comment; I chose not to post one, since another user had announced a draft patch. The issue is still open and unassigned, with no pull request.
- **The branch is behind upstream `main`.** Upstream moved after my 2026-12-02 rebase (15 commits when checked on 2026-12-04, which merged without conflict); I did not rebase again so the tested state matches the video.
- **A pandas inconsistency I found is not fixed.** A narwhals inner join with differently named keys keeps the right key column on pandas and drops it on polars and pyarrow. It happens without `maintain_order`, so it belongs in its own issue.

## Design decision 1: one fallback that always sorts

**The choices.** One helper for every backend without the option, which always numbers, joins and sorts. Or a version per backend that skips the sort when that backend's join already keeps the order.

**I chose one helper.** It uses only `with_row_index`, `join`, `sort` and `drop`, which every eager backend has, so pandas, modin, cuDF, pyarrow and old polars share one piece of code and one set of tests. It also does not depend on what each backend happens to do: pandas documents the order of a left join, but pyarrow documents none.

**The cost.** On 1,000,000 rows a pandas inner join went from 0.095 s to 0.381 s, and a pyarrow one from 0.049 s to 0.091 s. On pandas the sort was wasted in my measurement: the plain join already returned the rows in the order `maintain_order="left"` gives.

**Why I kept it.** Only callers who pass the argument pay. A wrong order is worse than a slow one, and the shortcut would rest on pandas behaviour I saw on one data set, not on a guarantee for every join type and version. A pandas shortcut can be added later without changing any test.

## Design decision 2: in the fallback, `left` means the same as `left_right`

**The choices.** polars promises only the named table's order for `left` and `right`. The fallback must still put the other rows somewhere. It can order them by the other table's row number, which makes `left` the same as `left_right`. Or it can copy the order polars actually produces.

**I chose the first.** It is within what polars promises, it is deterministic, and the sort key costs nothing extra. I compared the fallback with polars 2.2.0 on 21,600 random joins: for inner, left, semi, anti and cross joins it gave exactly polars' rows every time.

**The cost.** On a full join with `left` or `right`, polars orders the other table's unmatched rows its own way. In 35 of 300 random full joins the fallback returned the same rows as polars in a different order. So a narwhals user can see a different order on pandas than on polars in that case. My fixed full-join test passes only because its data has no such rows, and a later polars could break it.

**Why I kept it.** Copying polars' order there would mean copying behaviour polars does not document. The docstring promises only what polars promises.

## AI log

Help from other people: none.

| Tool | What for | What I checked or rejected |
|---|---|---|
| Claude Code | Screening candidate issues against the handout. | I read issue #4048 and CONTRIBUTING.md myself and chose the issue. |
| Claude Code | Drafting the new tests in `join_test.py`. | Expected rows come from polars' own output. I rejected the tests from an October trial patch and had fresh ones written. |
| Claude Code | Implementing `maintain_order`, the polars pass-through and `join_maintain_order`. | Ran every check in the results table; verified by hand that pandas results have a fresh `0..n-1` index and unchanged dtypes. |
| Claude Code | Rebasing onto upstream `5f823edf` and auditing all backends. | Checked that the diff against upstream matched before and after; caught that pizzlies lacked `maintain_order`. |
| Claude Code | Differential testing (21,600 random joins vs polars) and fault-injection review (10 planted bugs). | Caught one false claim about full joins (below) and two weak assertions (`"none"` order and pandas index). |
| Claude Code, DeepSeek Harness | Drafting and auditing `REPORT.md`, the demo script, and trimming silent pauses in the video. | Checked every test count and commit hash against the logs; reviewed all video cuts and audio levels. |

**Where the AI was wrong.** It told me that polars' `left` always gives the same rows as `left_right`, and the first version of design decision 2 rested on that. The claim came from a handful of fixed tables. I found out when I had the fallback compared with polars on random joins: polars' `left` and `left_right` differ on some full joins. The code did not need to change, but the reasoning did, and the cost above is the result.

Four other mistakes, each caught by a check and not by reading the code:

- `extra = {}` passed as `**extra` to polars' `join`: the tests passed, but mypy reported 8 errors. Fixed with `extra: dict[str, Any]`.
- After the rebase it said every check passed. It had not run pizzlies' CI job, where 30 of my tests failed.
- To follow CONTRIBUTING.md it reset the pandas index in place on every version. 90 tests failed, because pandas 3.1 deprecates that.
- Its first test for differently named keys failed on pandas because of the inconsistency listed above, not because of my change.

## What each member did

I worked alone, with permission. I chose the issue, directed and checked the AI's work as described above, ran the checks, and made the design decisions.
