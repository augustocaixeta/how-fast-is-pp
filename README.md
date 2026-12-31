# How fast is PawnPlus?

<img src=".github/languages/en-current.svg" alt="English"> <a href="README.pt-BR.md"><img src=".github/languages/pt-BR-other.svg" alt="Português"></a>

Libraries made with [PawnPlus][pawnplus] next to [YSI][ysi]. People choose PawnPlus for
what it can do, and this page does not argue with that. It is only about speed.

> [!IMPORTANT]
> These times are very small, and most servers will never notice them. They count in what
> runs all the time, such as `OnPlayerUpdate` with many players.

Every table is in **milliseconds for 1,000 calls**, so lower is better.

## Only loading it

The same script with and without the plugin on the server. The script does not use it.

| 1,000 calls                               | Without PawnPlus | With PawnPlus | Difference |
| ----------------------------------------- | ---------------: | ------------: | ---------: |
| Callback of a timer                       |          0.30 ms |       1.88 ms |  6.3 times |
| Empty public, through `CallLocalFunction` |          0.19 ms |       0.85 ms |  4.5 times |

## Hooks on a callback

| 1,000 calls            | y_hooks | [pp_hooks][pp_hooks] | Difference |
| ---------------------- | ------: | -------------------: | ---------: |
| 1 hook                 | 0.36 ms |              1.67 ms |  4.7 times |
| 10 hooks               | 0.67 ms |              8.59 ms | 12.7 times |
| 1 hook, with PawnJIT   | 0.43 ms |              1.96 ms |  4.5 times |
| 10 hooks, with PawnJIT | 0.78 ms |             10.51 ms | 13.5 times |

y_hooks joins the hooks inside the script, so the server enters it once. With pp_hooks,
PawnPlus enters the script again for each hook. The times of pp_hooks include the cost of
loading PawnPlus, from the table above.

## Hooks on a native

| 1,000 calls            | y_hooks | pp_hooks, `hook native` | pp_hooks, `hook filter` |
| ---------------------- | ------: | ----------------------: | ----------------------: |
| 1 hook                 | 0.26 ms |                 0.82 ms |                 0.95 ms |
| 10 hooks               | 1.98 ms |                 7.07 ms |                 8.03 ms |
| 1 hook, with PawnJIT   | 0.25 ms |                 0.97 ms |                 1.07 ms |
| 10 hooks, with PawnJIT | 1.98 ms |                 8.97 ms |                 9.57 ms |

Here the difference is smaller, from 3 to 5 times. pp_hooks also does more: it catches
the calls of every script on the server, and y_hooks only those of its own script.

## Loops

Here it is 1,000 loops over a list of 1,000 values.

| Loop                                                   | What it walks          | Time   |
| ------------------------------------------------------ | ---------------------- | -----: |
| `foreach (new i : Iterator)`, [pp_foreach][pp_foreach] | An array of the script |  33 ms |
| `foreach (new i : Iterator)`, YSI                      | An array of the script |  45 ms |
| `foreach (new i : Map(map))`, pp_foreach               | A map inside PawnPlus  | 149 ms |
| `foreach (new i : List(list))`, pp_foreach             | A list inside PawnPlus | 152 ms |
| `foreach (new i : Pool(pool))`, pp_foreach             | A pool inside PawnPlus | 158 ms |

The normal loop of pp_foreach is the fastest, and it is plain Pawn. PawnPlus only works in
the last three, where each step calls its natives. YSI does not walk those without extra
code.

## How it was measured

- open.mp 1.6.7 for Windows, 32-bit, with scripts compiled with `-d3`.
- PawnPlus 1.6, pp_hooks 2.3.0, pp_foreach 1.2.0, YSI 5.10.0006 and the [PawnJIT][pawnjit]
  build of November 25, 2026.
- PawnPlus was only loaded for its own columns.
- Each time is the middle one of seven rounds, always on the same computer. Yours will
  give other times, so compare the columns.
- Each hook only adds to a number, and at the end that number says that all of them ran.
- The hooked native is `SetPlayerHealth`, on a player who is not connected, so it does
  almost nothing by itself.

[pawnplus]: https://github.com/IS4Code/PawnPlus
[ysi]: https://github.com/pawn-lang/YSI-Includes
[pp_hooks]: https://github.com/itsneufox/pp_hooks
[pp_foreach]: https://github.com/itsneufox/pp_foreach
[pawnjit]: https://github.com/1therealcloud/PawnJIT
