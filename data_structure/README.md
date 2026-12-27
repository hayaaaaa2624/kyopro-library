# データ構造 (Data Structures)

競技プログラミング向けの区間クエリ・連結成分管理のためのヘッダです。

| ファイル | 内容 |
|---|---|
| [bit.hpp](bit.hpp) | Binary Indexed Tree（Fenwick Tree）。一点加算と区間和を扱う。 |
| [segmenttree.hpp](segmenttree.hpp) | モノイドを扱うセグメント木。一点更新と任意区間の集約。 |
| [unionfind.hpp](unionfind.hpp) | Union-Find。連結成分の併合・同一判定・サイズ取得。 |
| [weighted_unionfind.hpp](weighted_unionfind.hpp) | 重み付きUnion-Find。頂点間のポテンシャル差と制約の整合性を管理する。 |

BITの `sum(right)` は右端を含み、`sum(left, right)` とセグメント木の `query(left, right)` は半開区間です。重み付きUnion-Findの差分取得は同じ連結成分内に限ります。

使い方の概要は[リポジトリのREADME](../README.md)を参照してください。
