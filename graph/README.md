# グラフ (Graph Algorithms)

グラフの探索・最短路・木・ネットワークフローなどを扱うアルゴリズム集です。

| ファイル | 内容 |
|---|---|
| [bfs.hpp](bfs.hpp) | 幅優先探索・無重みグラフの単一始点最短距離。 |
| [dfs.hpp](dfs.hpp) | 深さ優先探索。 |
| [dijkstra.hpp](dijkstra.hpp) | 非負重みグラフの単一始点最短距離。 |
| [bellman_ford.hpp](bellman_ford.hpp) | 負辺を含むグラフの単一始点最短距離（負閉路の検出結果は返さない）。 |
| [warshall_floyd.hpp](warshall_floyd.hpp) | 全点対最短距離・負閉路の有無の判定。 |
| [bipartite.hpp](bipartite.hpp) | 二部グラフ判定。 |
| [kruskal.hpp](kruskal.hpp) | Kruskal法による最小全域木・最小全域森。 |
| [lca.hpp](lca.hpp) | 木の最近共通祖先（LCA）・頂点間距離。 |
| [tree_diameter.hpp](tree_diameter.hpp) | 木の直径の長さと両端点（重みは非負を想定）。 |
| [maximumflow.hpp](maximumflow.hpp) | Dinic法による最大流。 |
| [scc.hpp](scc.hpp) | 有向グラフの強連結成分分解。 |
| [topological_sort.hpp](topological_sort.hpp) | トポロジカルソート（結果の要素数が頂点数未満なら閉路が存在する）。 |

各アルゴリズムの辺の重み・グラフの向きなどの前提条件を確認して利用してください。

[リポジトリのREADME](../README.md)
