# 文字列 (String Algorithms)

文字列のパターン照合、部分列、部分文字列の比較に関するアルゴリズム集です。

| ファイル | 内容 |
|---|---|
| [kmp.hpp](kmp.hpp) | KMP法によるパターン検索。 |
| [lcs.hpp](lcs.hpp) | 最長共通部分列（LCS）の長さの計算と、文字列のLCS復元。 |
| [rollinghash.hpp](rollinghash.hpp) | ローリングハッシュによる部分文字列のハッシュ取得。 |
| [z_algorithm.hpp](z_algorithm.hpp) | 各位置から始まる接尾辞と文字列全体の最長共通接頭辞の長さを計算するZアルゴリズム。 |

ローリングハッシュは衝突の可能性があります。取得区間は半開区間です。

[リポジトリのREADME](../README.md)
