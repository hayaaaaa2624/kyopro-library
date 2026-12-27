# その他 (Miscellaneous)

多様な問題で利用する汎用的なアルゴリズム・補助機能です。

| ファイル | 内容 |
|---|---|
| [compress.hpp](compress.hpp) | 座標圧縮。入力配列を0始まりの順位に書き換え、重複除去済みの元の値を返す。 |
| [doubling.hpp](doubling.hpp) | ダブリング。関数グラフ上の複数回の遷移を高速に求める。 |
| [lis.hpp](lis.hpp) | 狭義単調増加部分列（LIS）の最大長。 |
| [prefix_sum.hpp](prefix_sum.hpp) | 一次元・二次元累積和による半開区間の和の取得。 |

ダブリングは構築時に指定した最大遷移回数の範囲で使用してください。

[リポジトリのREADME](../README.md)
