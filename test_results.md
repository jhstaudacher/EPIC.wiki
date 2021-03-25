[[_TOC_]]


# Test results v0.6

## Hardware specification

```
OS      : Ubuntu 20.04 focal (64-Bit)
CPU     : AMD FX(tm)-4170 Quad-Core @ 4,2 GHz
RAM     : 8 GB
Cache	: 16KB (L1d), 64KB (L1i), 2048KB (L2), 8192KB (L3)
```


## Performance Tests

Selected test results for the weighted voting game: [uniform.n150.q35951.csv](https://github.com/jhstaudacher/EPIC/blob/master/test_cases/uniform/uniform.n150.q35951.csv)

| index 			| flags | time (sec)	| memory (MB)	| primes	|
| ----------------- | ----- | ------------- | ------------- | --------- |
| Banzhaf 			| -v	| 0.14			|	9.04		| 3			|
| DeeganPackel		| -v	| 51.22			|	217.73		| 3			|
| Felsenthal		| -v	| 26.41			|	181.39		| GMP		|
| Johnston			| -v	| 5942.84		|	636.29		| GMP		|
| KoenigBraeuniger 	| -v	| 0.19			|	9.04		| 3			|
| Nevision			| -v	| 0.19			|	9.04		| 3			|
| PowerIndex F		| -v -f	| 29.93			|	346.80		| 3			|
| PowerIndex G		| -v -f	| 0.19			|	9.04		| 3			|
| PublicGood		| -v	| 0.38			|	13.03		| GMP		|
| PublicHelpTheta	| -v	| 0.19			|	9.04		| 3			|
| PublicHelpXI		| -v	| 29.72			|	346.80		| 3			|
| ShapleyShubik		| -v	| 19.77			|	346.80		| 3			|

Download all test results:
- [test_v0_6__linux_8gb__performance_normal.xlsx](uploads/test_results/v0_6/test_v0_6__linux_8gb__performance_normal.xlsx) (test files: [test_cases/normal/](https://github.com/jhstaudacher/EPIC/tree/master/test_cases/normal_sqrd))
- [test_v0_6__linux_8gb__performance_uniform.xlsx](uploads/test_results/v0_6/test_v0_6__linux_8gb__performance_uniform.xlsx) (test files: [test_cases/uniform/](https://github.com/jhstaudacher/EPIC/tree/master/test_cases/uniform))


## Limit Tests

For this test the files in [test_cases/linear_range_test_cases/](https://github.com/jhstaudacher/EPIC/tree/master/test_cases/linear_range_test_cases) were tested. The player number was increased from 50 to 2000 players with a time limit of 1 hour.

| Index			| flags			| player count	| time (sec)	| memory (MB)	| primes	|
| ------------- | ------------- | ------------- | ------------- | ------------- | --------- |
| Banzhaf		| --gmp -v		| 2000			| 33.479		| 54.628		| GMP		|
| DeeganPackel	| --gmp -v		| 900			| 2472.801		| 7495.880		| GMP		|
| Felsenthal	| --gmp -v		| 800			| 2994.225		| 3532.788		| GMP		|
| Johnston		| --primes -v	| 60			| 2572.483		| 332.624		| 2			|
| PublicGood	| --gmp -v		| 2000			| 72.373		| 82.428		| GMP		|
| PublicHelpXi	| --gmp -v		| 600			| 2638.999		| 8187.704		| GMP		|
| ShapleyShubik	| --gmp -v		| 600			| 2097.351		| 8183.348		| GMP		|

Download test result: [test_v0_6__linux_8gb__limits_100k.xlsx](uploads/test_results/v0_6/test_v0_6__linux_8gb__limits_100k.xlsx)

