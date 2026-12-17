# Minimum Amount of Time to Fill Cups (LeetCode 2335) em C

Solução em C para o problema [2335. Minimum Amount of Time to Fill Cups](https://leetcode.com/problems/minimum-amount-of-time-to-fill-cups/) do LeetCode. Trabalho acadêmico da UFPel.

O problema: um dispenser enche copos de água fria, morna e quente. A cada segundo ele pode encher dois copos de tipos diferentes ou um copo de qualquer tipo. Dada a quantidade de copos de cada tipo, qual é o menor tempo para encher todos?

## Como funciona

A solução simula o processo usando uma lista encadeada ordenada em ordem decrescente, que funciona como uma fila de prioridade:

1. As três quantidades são inseridas na lista, da maior para a menor.
2. A cada segundo, retira os dois tipos com mais copos restantes e enche um copo de cada (se o segundo já estiver em zero, enche só o primeiro).
3. Os valores atualizados voltam para a lista, mantendo a ordem.
4. Quando o maior valor chega a zero, todos os copos estão cheios e o tempo é devolvido.

Toda a memória alocada para a lista é liberada no final.

## Como compilar e executar

```bash
make        # compila com gcc -Wall -Wextra
make run    # compila e executa
make clean  # remove os arquivos gerados
```

O código fica em `src/fill_cups.c`.

## Casos de teste

| Entrada (fria, morna, quente) | Resultado esperado |
| --- | --- |
| [1, 4, 2] | 4 |
| [5, 4, 4] | 7 |
| [5, 0, 0] | 5 |
| [88, 55, 76] | 110 |
| [0, 0, 0] | 0 |

## Verificação de memória

O programa foi executado com o [Dr. Memory](https://drmemory.org/) durante o desenvolvimento, para verificar erros e vazamentos de memória.

## Limitações

- Não valida entradas inválidas, como valores negativos.
- A simulação faz um passo por segundo, então o tempo de execução cresce com o total de copos. Para este problema isso é suficiente, mas existe uma solução direta por fórmula.

## Autor

Guilherme Stark ([@GuiStark21](https://github.com/GuiStark21))
