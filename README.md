## Desenvolvedor
**Nome:** Guilherme Stark

**Turma:** M1

# Minimum Amount of Time to Fill Cups

Este projeto é uma solução em C para o problema "Minimum Amount of Time to Fill Cups" do LeetCode. O objetivo é determinar o mínimo número de segundos necessários para encher todos os copos de água fria, morna e quente.

## Como funciona

A função fillCups recebe um array amount com 3 elementos, representando a quantidade de copos de água fria, morna e quente que devem ser enchidos, respectivamente. A solução utiliza uma lista encadeada para simular o processo de enchimento dos copos de água, considerando que a cada segundo, é possível encher 2 copos de água diferentes ou 1 copo de qualquer tipo de água.

## Testes bem-sucedidos

Aqui estão alguns casos de teste que foram verificados com sucesso:

1. **Entrada**: amount = [1, 4, 2], **Saída esperada**: 4.

2. **Entrada**: amount = [5, 4, 4], **Saída esperada**: 7.

3. **Entrada**: amount = [5, 0, 0], **Saída esperada**: 5.

4. **Entrada**: amount = [88, 55, 76], **Saída esperada**: 110.


## Funcionalidades e limitações

O código implementado neste projeto é capaz de calcular corretamente o mínimo número de segundos necessários para encher os copos de água. Ele lida corretamente com valores nulos (caso em que nenhum copo precisa ser enchido) e com valores maiores que zero.

No entanto, é importante mencionar que o código não lida com a validação de entrada inválida, como valores negativos ou arrays com tamanhos diferentes de 3 elementos.


## Conclusão

Este projeto fornece uma solução funcional para o problema do "Minimum Amount of Time to Fill Cups". Através do uso de uma lista encadeada, o código é capaz de calcular eficientemente o mínimo número de segundos necessários para encher os copos de água de acordo com as especificações do problema.

Os testes realizados no Dr.Memory estão disponíveis para verificação neste repositório. 
