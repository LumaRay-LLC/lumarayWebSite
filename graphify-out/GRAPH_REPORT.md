# Graph Report - lumaray-site  (2026-11-16)

## Corpus Check
- 3 files · ~85,915 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 23 nodes · 29 edges · 5 communities (3 shown, 2 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `426a36f4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- build.py
- site.js
- README.md
- version
- art

## God Nodes (most connected - your core abstractions)
1. `L()` - 5 edges
2. `initial()` - 4 edges
3. `art()` - 4 edges
4. `LI()` - 3 edges
5. `fromTimeZone()` - 2 edges
6. `stored()` - 2 edges
7. `remember()` - 2 edges
8. `version()` - 2 edges
9. `header()` - 2 edges
10. `footer()` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Import Cycles
- None detected.

## Communities (5 total, 2 thin omitted)

### Community 0 - "build.py"
Cohesion: 0.39
Nodes (5): footer(), header(), L(), store_btn(), subtabs()

### Community 1 - "site.js"
Cohesion: 0.53
Nodes (4): fromTimeZone(), initial(), remember(), stored()

### Community 4 - "art"
Cohesion: 0.40
Nodes (5): art(), LI(), The big picture for an app: its store banner, or three framed screens., The same picture in each language; site.js shows the one that matches., shot_src()

## Knowledge Gaps
- **1 isolated node(s):** `lumaray-site`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 8 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `art()` connect `art` to `build.py`?**
  _High betweenness centrality (0.061) - this node is a cross-community bridge._
- **Why does `version()` connect `version` to `build.py`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **Why does `LI()` connect `art` to `build.py`?**
  _High betweenness centrality (0.056) - this node is a cross-community bridge._
- **What connects `lumaray-site` to the rest of the system?**
  _1 weakly-connected nodes found - possible documentation gaps or missing edges._