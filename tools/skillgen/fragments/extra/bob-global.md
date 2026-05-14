## Querying across projects (--global)

`query`, `path`, `explain` and `affected` accept `--global` to read the global graph at `~/.graphify/global-graph.json`, which merges every project registered with `graphify global add`:

```
graphify query "<question>" --global
graphify path "AuthModule" "Database" --global
graphify explain "SwinTransformer" --global
graphify affected "ConfigManager" --global
graphify global add ./graphify-out/graph.json [--as <tag>]   # register this project
graphify global list                                          # list registered projects
graphify global remove <tag>                                  # remove a project
graphify global path                                          # print the global graph path
```

**Preserve `--global` in follow-up queries.** If the first query used `--global`, every refined or follow-up query in the same conversation must also use it. Without it the command looks for the local `graphify-out/graph.json` and fails with "graph file not found". Nodes in the global graph carry `project_root`, so a node's relative `source_file` resolves against it.

---
