# Graph Report - kmi_erp  (2026-12-25)

## Corpus Check
- 6 files · ~34,040 words
- Verdict: corpus is large enough that graph structure adds value.

## Summary
- 64 nodes · 70 edges · 10 communities (8 shown, 2 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `cc4aa9c4`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- [[_COMMUNITY_Community 0|Community 0]]
- [[_COMMUNITY_Community 1|Community 1]]
- [[_COMMUNITY_Community 2|Community 2]]
- [[_COMMUNITY_Community 3|Community 3]]
- [[_COMMUNITY_Community 4|Community 4]]
- [[_COMMUNITY_Community 5|Community 5]]
- [[_COMMUNITY_Community 6|Community 6]]
- [[_COMMUNITY_Community 7|Community 7]]
- [[_COMMUNITY_Community 8|Community 8]]
- [[_COMMUNITY_Community 9|Community 9]]

## God Nodes (most connected - your core abstractions)
1. `config` - 11 edges
2. `actualBilling` - 4 edges
3. `pullProduction()` - 4 edges
4. `scripts` - 3 edges
5. `loadSeed()` - 3 edges
6. `loadState()` - 3 edges
7. `saveState()` - 3 edges
8. `fetchJson()` - 2 edges
9. `assertState()` - 2 edges
10. `migrateChangeOrderJobs()` - 2 edges

## Surprising Connections (you probably didn't know these)
- `persistThen()` --calls--> `saveState()`  [EXTRACTED]
  server.js → store.js

## Import Cycles
- None detected.

## Communities (10 total, 2 thin omitted)

### Community 0 - "Community 0"
Cohesion: 0.15
Nodes (6): jsonServer, middlewares, mutating, path, server, {
  useRedis,
  dbFile,
  loadSeed,
  loadState,
  saveState,
}

### Community 1 - "Community 1"
Cohesion: 0.20
Nodes (10): config, actualCostRate, crewDaysPerPeriod, crewLaborCost, jobOrder, kmiCostRate, placeholderValue, timelineEnd (+2 more)

### Community 2 - "Community 2"
Cohesion: 0.22
Nodes (8): dependencies, json-server, @upstash/redis, name, private, scripts, pull-db, start

### Community 3 - "Community 3"
Cohesion: 0.31
Nodes (8): assertState(), baseUrl, dbFile, fetchJson(), fs, migrateChangeOrderJobs(), path, pullProduction()

### Community 4 - "Community 4"
Cohesion: 0.33
Nodes (6): dbFile, fs, loadSeed(), loadState(), path, useRedis

### Community 5 - "Community 5"
Cohesion: 0.50
Nodes (3): colors, jobs, specialTasks

### Community 6 - "Community 6"
Cohesion: 0.50
Nodes (4): 2026-07, 2026-08, 2026-09, actualBilling

### Community 7 - "Community 7"
Cohesion: 0.50
Nodes (3): builds, routes, version

## Knowledge Gaps
- **36 isolated node(s):** `title`, `timelineStart`, `timelineEnd`, `placeholderValue`, `actualCostRate` (+31 more)
  These have ≤1 connection - possible missing edges or undocumented components.
- **2 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `config` connect `Community 1` to `Community 5`, `Community 6`?**
  _High betweenness centrality (0.063) - this node is a cross-community bridge._
- **Why does `actualBilling` connect `Community 6` to `Community 1`?**
  _High betweenness centrality (0.023) - this node is a cross-community bridge._
- **What connects `title`, `timelineStart`, `timelineEnd` to the rest of the system?**
  _36 weakly-connected nodes found - possible documentation gaps or missing edges._