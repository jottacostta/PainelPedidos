# Regras de negócio

## Importação e cadastro

- A quantidade de unidades por caixa vem da embalagem que aparece nos campos de pedido pendente ou trânsito do ERP ESTATÍSTICA, no formato `caixas x unidades por caixa + unidades avulsas`. Se as duas embalagens informadas divergirem ou se nenhuma for válida, o painel sinaliza o cadastro.
- Se o item estiver sem pasta, o painel procura o mesmo prefixo de duas palavras da descrição no MIX. A classificação por semelhança pode usar um único cadastro com pasta preenchida. Quando há referências em pastas diferentes, o item fica sem classificação automática.
- Para biscoitos, o painel trata BISCOIT, BISCOT, BISCOITO e BISCOITOS como o mesmo tipo. Quando há referência para as três primeiras palavras, usa esse grupo para distinguir linhas da mesma marca. Sem esse grupo, usa as duas primeiras palavras.

## Campos do ERP ESTATÍSTICA

O painel **Campos do ERP ESTATÍSTICA** lista os campos do relatório com uma caixa de marcar. Um campo desmarcado ou ausente do arquivo deixa de entrar no cálculo, e a regra que depende dele é desligada.

| Campo | Marcado | Desmarcado ou ausente |
| --- | --- | --- |
| 001 · Valor Venda | Curva ABC por faturamento. Com o 003, calcula a margem. | Curva ABC por caixas vendidas. Sem margem. |
| 002 · Quantidade Vendida em Unidade | Obrigatório. | — |
| 003 · Custo Venda | Valor da caixa = custo da venda ÷ caixas vendidas. Com o 001, calcula a margem. | Valor da caixa do MIX. Sem margem. |
| 035 · Dias de venda | A média diária de cada item usa a quantidade de dias em que ele vendeu. Isso altera os pedidos CD e Direto e os indicadores de cobertura. | A média diária usa o período de vendas configurado, também usado se o valor do item estiver vazio, zerado ou inválido. |
| 049 · Estoque em Unidade | Obrigatório. | — |
| 052 · Estoque a Custo com ICMS | Indicador **Estoque a custo** com a soma dos produtos exibidos, incluindo estoques negativos, como no total do ERP. | Indicador sem valor. |
| 153 · Pedidos Pendentes (CX) | Pendências descontadas do pedido. | Pendência considerada zero no pedido, no filtro DIRETO e no acompanhamento. |
| 154 · Estoque em Trânsito (CX) | Trânsito descontado do pedido. | Trânsito considerado zero no pedido e no acompanhamento. |
| 164 · Estoque Depósito (CX) | Regra RUPTURA CD e filtros que exigem estoque no CD. | Regra RUPTURA CD desligada. Filtros de pasta e CDS deixam de exigir estoque no CD. |
| 164 · Itens com `-*-` no CD fora da RUPTURA CD (desmarcada por padrão) | O item com `-*-` sai da situação RUPTURA CD e mantém o pedido final em 0. | `-*-` conta como CD zerado: RUPTURA CD e pedido 0. Fica bloqueada quando o 164 está desmarcado. |

CD CX igual a `-*-` sempre bloqueia a edição e zera o pedido e a sugestão, inclusive com o campo 164 desmarcado.

Na tabela, a coluna CD CX mostra `-*-` para esses itens, para diferenciar do CD zerado (`0`). No CSV, `ESTOQUE_CD_CX` continua numérico (0).

- Margem = (valor da venda − custo da venda) ÷ valor da venda. Margem negativa gera o alerta **MARGEM NEGATIVA**.
- Sem venda no período ou sem custo informado, o valor do pedido usa o valor da caixa do MIX. O CSV informa a origem em `ORIGEM_VALOR_CAIXA`.
- Mesmo com 153 e 154 desmarcados, a embalagem continua sendo lida dessas colunas.

## Curva ABC e cobertura

- Com o campo 001 marcado, a curva usa o valor vendido. Sem ele, usa o volume vendido em caixas, calculado dividindo as unidades vendidas pela quantidade por caixa. Os HOSTs são ordenados do maior para o menor volume. A curva A preenche o acumulado até o corte de 80%, e a B até 95%. O item que alcança ou ultrapassa um corte fica na classe que estava sendo preenchida. A curva C reúne o restante.
- Ao aplicar filtro operacional ou de fornecedor, a classificação e as quantidades são recalculadas dentro desse grupo. Os botões A, B e C exibem os respectivos subconjuntos. A busca textual restringe os resultados exibidos.
- A meta padrão de cobertura é de 7 dias para A, 10 para B e 14 para C. O período de vendas (30 dias por padrão) é a base da média quando não há um valor válido e ativo no 035. Os quatro parâmetros podem ser ajustados no painel. Com o 035, a cobertura é estimada no ritmo dos dias em que houve venda, não necessariamente em dias corridos.

## Reposição e acompanhamento

### Pedido final automático

1. Venda média diária em caixas = unidades vendidas ÷ unidades por caixa ÷ dias usados na média. Se o 035 estiver marcado e informar um inteiro positivo, use os dias com venda do item. Caso contrário, use o período de vendas configurado.
2. Meta ABC em caixas = venda média diária × dias da curva. O 035 altera a média, não a letra da curva nem a meta de dias configurada.
3. Para um item com venda no período, o **Pedido CD** parte da meta ABC e desconta o estoque da loja e o trânsito. Se houver pedido pendente, a sugestão automática é zero. A exposição e o pulmão são calculados à parte (média diária × 2) e não são somados à sugestão automática.
4. Para um item com venda no período, o **Pedido Direto** desconta o trânsito da meta ABC, sem descontar o estoque atual da loja. Se houver pedido pendente, a sugestão automática também é zero. Pendência e trânsito só entram com os campos 153 e 154 ativos.

**Exemplo com e sem o 035:** um item da curva A vendeu 360 unidades no período, em 12 dias com venda. A caixa leva 12 unidades, há 36 unidades na loja (3 caixas), sem pendência ou trânsito. Para o exemplo de CD, há 30 caixas disponíveis no depósito. A meta A é de 7 dias, e o período configurado é de 30 dias.

| Cálculo | 035 ativo (12 dias com venda) | Sem 035 (30 dias do período) |
| --- | ---: | ---: |
| Venda média | 30 ÷ 12 = 2,5 cx/dia | 30 ÷ 30 = 1 cx/dia |
| Meta para 7 dias | 17,5 cx | 7 cx |
| Pedido CD | 17,5 − 3 = 14,5 → **15 cx** | 7 − 3 = **4 cx** |
| Pedido Direto (se o item for de fornecedor direto) | 17,5 → **18 cx** | **7 cx** |

Nos exemplos, a quantidade positiva é arredondada para cima porque o item é comprado em caixas fechadas.

### Regras operacionais

- Estoque do CD zerado (`00 x 001,0 + 000`) gera a situação **RUPTURA CD**, com pedido final e sugestão zerados. A edição fica indisponível nessa situação.
- O pedido considera meta de cobertura, estoque da loja, pendências e trânsito. Quando o cálculo é negativo, a coluna **Alertas** detalha esses componentes e estima quantos dias de venda o excedente representa, desde que exista média de venda positiva. A sugestão de reposição é zero nesse caso.
- O operador pode ajustar manualmente o pedido com uma quantidade inteira de caixas igual ou maior que zero. A impressão atualiza as sugestões com os pedidos e filtros atuais.
- A janela de edição tem uma calculadora com + − × ÷ e parênteses. Os atalhos inserem na conta a sugestão do sistema, a venda por dia, o estoque da loja e pendente mais trânsito, todos em caixas, e a divisão pelas unidades por caixa. **Usar no pedido** leva o resultado ao campo, arredondado para cima e nunca abaixo de zero. O pedido só muda ao tocar em **Aplicar**.
- **Ocultar Falta** tira da tabela, da sugestão e do CSV os produtos na situação **FALTA**. RUPTURA CD e RUPTURA TEMPORÁRIA continuam. Itens com ajuste manual positivo seguem na sugestão, como nos demais filtros de situação.
- A caixa **MARCAR** escolhe produtos um a um. Com **Imprimir só os marcados** ligada, a sugestão, a impressão e o CSV trazem todos os marcados, mesmo os escondidos por filtro ou pesquisa. Marcado sem quantidade a pedir sai com 0, e o resumo avisa. A folha sai como **PEDIDO PARCIAL**. Quem está no grupo filtrado usa a curva ABC do grupo; os demais usam a curva geral. As marcas e a chave vão no backup JSON. Importar outro ERP ESTATÍSTICA ou limpar os dados zera as marcas e desliga a chave.
- O acompanhamento reúne itens com pendência ou trânsito acima de zero, mostra totais em caixas e tem impressão própria. O CSV exporta a revisão de produtos conforme os filtros ativos.
