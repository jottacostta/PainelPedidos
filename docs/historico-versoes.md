# Histórico de versões

## Regra de numeração

Cada atualização do painel avança uma versão: depois da V25 vem a V26, depois a V27, e assim por diante. A mesma PR atualiza o número no rodapé do `index.html`, no título do README e neste histórico. Novidades e melhorias prontas ao mesmo tempo vão juntas em uma só PR e uma só versão. Decisão do dono em 22/12/2026.

## V27 — Identidade institucional

- Assinatura JCSOLUTIONS incorporada à interface e à cópia offline, com alternativa textual e preservação da identidade do painel.
- A assinatura não aparece nas impressões CPD, nem altera pedidos, filtros ou CSV.

## V26 — Exportações CSV protegidas

- Exportadores de pedidos e excesso neutralizam textos importados que possam ser interpretados como fórmulas por planilhas, inclusive espaços/controles antes do prefixo.
- Preserva sinais negativos de valores numéricos e quantitativos válidos, aspas, separadores, seleção e filtros existentes.
- Regressão no navegador valida os dois downloads com dados fictícios e conserva a cobertura de impressão/CPD.

## V25 — Ocultar Falta e pedido só com os marcados

- [PR #68](https://github.com/jottacostta/PainelPedidos/pull/68). — *Claude*
- Novo filtro **"Ocultar Falta"**, que tira os produtos em FALTA da tabela, da sugestão, da impressão e do CSV. Itens com ajuste manual positivo continuam na sugestão.
- Com **"Imprimir só os marcados"** ligada, todos os marcados entram no pedido, mesmo escondidos por filtro ou pesquisa. Marcado sem quantidade sai com 0, com aviso. Substitui a regra da V24, em que os marcados cruzavam com os filtros.
- Mudar uma marca com a chave ligada fecha a sugestão antiga, para o papel sair igual à tela. A folha sai como **PEDIDO PARCIAL**.
- O backup JSON guarda também a chave. Importar outro ERP ESTATÍSTICA ou limpar os dados zera as marcas e desliga a chave.
- O CSV avisa quando não há produto marcado, em vez de baixar vazio.
- Caixa de marcar maior no celular, coluna com o título MARCAR e estilo da DESCRIÇÃO de volta à coluna certa.
- Melhorias que estavam em PRs separadas, reunidas aqui: classificação de biscoitos pela linha do produto ([#21](https://github.com/jottacostta/PainelPedidos/pull/21)), confirmação visível ao editar a pasta de um HOST ([#46](https://github.com/jottacostta/PainelPedidos/pull/46)), registro das PRs #23 a #25 neste histórico ([#26](https://github.com/jottacostta/PainelPedidos/pull/26)) e explicação do campo 035 ([#63](https://github.com/jottacostta/PainelPedidos/pull/63)).

## V24 — seleção manual de produtos para a impressão

- [PR #66](https://github.com/jottacostta/PainelPedidos/pull/66) e [PR #67](https://github.com/jottacostta/PainelPedidos/pull/67). Caixa de marcar por produto na revisão, chave **"Imprimir só os marcados"** (que ainda cruza com os filtros vigentes), atalhos **"Marcar todos os filtrados"** / **"Limpar seleção"** com contador, seleção preservada no backup JSON da sessão e respeitada também na exportação CSV.

## V23 — layout responsivo do PainelPedidos

- [PR #5](https://github.com/jottacostta/PainelPedidos/pull/5), commit `bfb64d2`. Reorganizou a importação, as sugestões, a revisão de produtos e os painéis recolhíveis para desktop e celular.

### Atualizações posteriores no ciclo V23

| PR | Mudança |
| --- | --- |
| [#6](https://github.com/jottacostta/PainelPedidos/pull/6) e [#7](https://github.com/jottacostta/PainelPedidos/pull/7) | Filtros operacionais abertos inicialmente e ordem original das colunas restaurada. |
| [#8](https://github.com/jottacostta/PainelPedidos/pull/8) a [#10](https://github.com/jottacostta/PainelPedidos/pull/10) | Bloqueio de pedidos com ruptura no CD, leitura da embalagem do ERP e nome ERP ESTATÍSTICA na interface. |
| [#11](https://github.com/jottacostta/PainelPedidos/pull/11) e [#15](https://github.com/jottacostta/PainelPedidos/pull/15) | Curva ABC pelo volume vendido em caixas, recalculada no grupo selecionado por filtro operacional ou fornecedor. |
| [#12](https://github.com/jottacostta/PainelPedidos/pull/12) e [#14](https://github.com/jottacostta/PainelPedidos/pull/14) | Detalhamento de pedidos negativos e estimativa de dias de venda do excedente. |
| [#13](https://github.com/jottacostta/PainelPedidos/pull/13) | Classificação de pastas por semelhança com o MIX. |
| [#17](https://github.com/jottacostta/PainelPedidos/pull/17) | Exposição e pulmão calculados pela venda média diária × 2, em substituição à consulta à base PART GON. |
| [#22](https://github.com/jottacostta/PainelPedidos/pull/22) | Campos do ERP ESTATÍSTICA (001, 003, 052, 153, 154, 164) com caixas de marcar: curva ABC por faturamento, valor pelo custo, margem e indicador de estoque a custo. |
| [#23](https://github.com/jottacostta/PainelPedidos/pull/23) | O G do cabeçalho baixa `PainelPedidos-offline.html`, cópia completa do painel com as bases embutidas, para usar sem internet. |
| [#24](https://github.com/jottacostta/PainelPedidos/pull/24) | Calculadora na janela de edição do pedido final, com atalhos do produto em caixas e resultado arredondado para cima. |
| [#25](https://github.com/jottacostta/PainelPedidos/pull/25) | CD com `-*-` volta a gerar RUPTURA CD e pedido 0 por padrão, com caixa opcional para liberar, e aparece como `-*-` na coluna CD CX. |

## Versões anteriores

- **V22** — layout profissional e testes de regressão com Chromium, integrados pela [PR #4](https://github.com/jottacostta/PainelPedidos/pull/4).
- **V21** — grade desktop em largura total, na [PR #2](https://github.com/jottacostta/PainelPedidos/pull/2).
- **V20** — ajuste da distribuição do layout desktop, na [PR #1](https://github.com/jottacostta/PainelPedidos/pull/1).

## V19 — versão-base inicial deste repositório

- Incorporado como `index.html` o arquivo original `JBS_REPOSICAO_OFFLINE_CPD_IMPRESSAO_V19.html` fornecido para esta tarefa.
- Criada documentação inicial da arquitetura e das regras conhecidas.
- Configurada validação básica automatizada via GitHub Actions.
- Sem deploy e sem dependências de aplicação adicionadas.
