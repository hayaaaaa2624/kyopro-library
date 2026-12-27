# 数学 (Mathematics)

整数論・剰余演算・組合せ計算に関するヘッダです。

| ファイル | 内容 |
|---|---|
| [gcd.hpp](gcd.hpp) | 最大公約数。 |
| [lcm.hpp](lcm.hpp) | 最小公倍数。 |
| [divisors.hpp](divisors.hpp) | 約数列挙。 |
| [prime_factorization.hpp](prime_factorization.hpp) | 素因数分解。 |
| [eratosthenes.hpp](eratosthenes.hpp) | エラトステネスの篩による素数列挙。 |
| [modpow.hpp](modpow.hpp) | 繰り返し二乗法による剰余累乗。 |
| [moddiv.hpp](moddiv.hpp) | 逆元を用いた素数mod上の除算。 |
| [modint.hpp](modint.hpp) | コンパイル時に法を指定する剰余演算型（ModInt）。 |
| [factorial.hpp](factorial.hpp) | 素数mod上の階乗・逆階乗の前計算。 |
| [combination.hpp](combination.hpp) | 組合せ nCr。 |
| [permutation.hpp](permutation.hpp) | 順列 nPr。 |
| [homogeneous_combination.hpp](homogeneous_combination.hpp) | 重複組合せ nHr。 |

除算・逆元の計算は素数modと非ゼロの除数を前提とします。階乗を利用する組合せ計算では、前計算範囲と法の大きさに注意してください。

使用例は[リポジトリのREADME](../README.md)を参照してください。
