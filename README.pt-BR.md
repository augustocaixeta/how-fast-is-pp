# O PawnPlus é rápido?

<a href="README.md"><img src=".github/languages/en-other.svg" alt="English"></a> <img src=".github/languages/pt-BR-current.svg" alt="Português">

Bibliotecas feitas com o [PawnPlus][pawnplus] ao lado do [YSI][ysi]. Quem escolhe o
PawnPlus escolhe pelos recursos, e esta página não discute isso. Aqui é só velocidade.

> [!IMPORTANT]
> São tempos muito pequenos, e a maioria dos servidores nunca vai notar. Eles pesam no que
> roda o tempo todo, como `OnPlayerUpdate` com muitos jogadores.

Todas as tabelas estão em **milissegundos por 1.000 chamadas**, então menos é melhor.

## Só de carregar

O mesmo script com e sem o plugin no servidor. O script não usa o plugin.

| 1.000 chamadas                        | Sem PawnPlus | Com PawnPlus | Diferença |
| ------------------------------------- | -----------: | -----------: | --------: |
| Callback de um timer                  |      0,30 ms |      1,88 ms | 6,3 vezes |
| Public vazia, com `CallLocalFunction` |      0,19 ms |      0,85 ms | 4,5 vezes |

## Hooks em uma callback

| 1.000 chamadas        | y_hooks | [pp_hooks][pp_hooks] | Diferença  |
| --------------------- | ------: | -------------------: | ---------: |
| 1 hook                | 0,36 ms |              1,67 ms |  4,7 vezes |
| 10 hooks              | 0,67 ms |              8,59 ms | 12,7 vezes |
| 1 hook, com PawnJIT   | 0,43 ms |              1,96 ms |  4,5 vezes |
| 10 hooks, com PawnJIT | 0,78 ms |             10,51 ms | 13,5 vezes |

O y_hooks junta os hooks dentro do script, então o servidor entra nele uma vez só. No
pp_hooks, o PawnPlus entra no script de novo para cada hook. Os tempos do pp_hooks já
incluem o custo de carregar o PawnPlus, da tabela de cima.

## Hooks em uma native

| 1.000 chamadas        | y_hooks | pp_hooks, `hook native` | pp_hooks, `hook filter` |
| --------------------- | ------: | ----------------------: | ----------------------: |
| 1 hook                | 0,26 ms |                 0,82 ms |                 0,95 ms |
| 10 hooks              | 1,98 ms |                 7,07 ms |                 8,03 ms |
| 1 hook, com PawnJIT   | 0,25 ms |                 0,97 ms |                 1,07 ms |
| 10 hooks, com PawnJIT | 1,98 ms |                 8,97 ms |                 9,57 ms |

Aqui a diferença é menor, de 3 a 5 vezes. O pp_hooks também faz mais: ele pega as
chamadas de todos os scripts do servidor, e o y_hooks só as do próprio script.

## Loops

Aqui são 1.000 loops em uma lista de 1.000 valores.

| Loop                                                   | O que percorre              | Tempo  |
| ------------------------------------------------------ | --------------------------- | -----: |
| `foreach (new i : Iterator)`, [pp_foreach][pp_foreach] | Um array do script          |  33 ms |
| `foreach (new i : Iterator)`, YSI                      | Um array do script          |  45 ms |
| `foreach (new i : Map(map))`, pp_foreach               | Um map dentro do PawnPlus   | 149 ms |
| `foreach (new i : List(list))`, pp_foreach             | Uma list dentro do PawnPlus | 152 ms |
| `foreach (new i : Pool(pool))`, pp_foreach             | Uma pool dentro do PawnPlus | 158 ms |

O loop comum do pp_foreach é o mais rápido, e ele é Pawn puro. O PawnPlus só trabalha nos
três últimos, em que cada passo chama as natives dele. O YSI não percorre esses três sem
código extra.

## Como foi medido

- open.mp 1.6.7 para Windows, 32 bits, com os scripts compilados com `-d3`.
- PawnPlus 1.6, pp_hooks 2.3.0, pp_foreach 1.2.0, YSI 5.10.0006 e a versão do
  [PawnJIT][pawnjit] de 25 de novembro de 2026.
- O PawnPlus só foi carregado nas colunas dele.
- Cada tempo é o do meio entre sete rodadas, sempre no mesmo computador. No seu os tempos
  serão outros, então compare as colunas.
- Cada hook só soma em um número, e no fim esse número mostra que todos rodaram.
- A native com hook é `SetPlayerHealth`, em um jogador que não está conectado, então ela
  quase não trabalha.

[pawnplus]: https://github.com/IS4Code/PawnPlus
[ysi]: https://github.com/pawn-lang/YSI-Includes
[pp_hooks]: https://github.com/itsneufox/pp_hooks
[pp_foreach]: https://github.com/itsneufox/pp_foreach
[pawnjit]: https://github.com/1therealcloud/PawnJIT
