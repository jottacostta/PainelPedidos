# Design — Seleção manual de produtos para a impressão

**Data:** 2026-12-21 · **Autor:** Claude · **Status:** aprovado pelo dono ("Isso mesmo", modo 1)

> **Atualização na V25 (22/12/2026, a pedido do dono):** com a chave ligada, os marcados
> não cruzam mais com os filtros. Todos entram no pedido, e quem não tem quantidade sai com 0.
> A chave também passou a ir no backup JSON. O texto abaixo registra o desenho original da V24.

## Intenção e porquê
Hoje a sugestão/impressão do pedido do CPD é 100% automática pelos filtros
(pesquisa → filtros de pedido → Curva A/B/C → ruptura). O dono quer, na tela de
revisão, **marcar à mão** só os produtos que vai imprimir (ex.: almôndega, batata
easy, big chicken) e gerar um pedido só com esses — sem depender de montar filtros.

## Objetivos
- Caixa de seleção por produto na tabela de revisão (`#rows`).
- Um interruptor **"Imprimir só os marcados"** que, ligado, restringe a
  sugestão/impressão aos marcados; desligado, mantém o comportamento atual.
- Atalhos **"Marcar todos da tela"** e **"Limpar seleção"**, com contador de marcados.
- Seleção por **HOST (código)**, resistente a troca de filtro e paginação, e
  preservada no backup JSON da sessão.

## Não-objetivos
- Não mudar o comportamento atual quando a chave está desligada.
- Não selecionar por fornecedor/pasta/curva (isso já são filtros).
- Não persistir seleção entre ERPs diferentes além do backup JSON da sessão.

## Anti-objetivos (o que seria falha)
- Gerar sugestão vazia "do nada" para quem nunca marcou (por isso o modo chave).
- Seleção que some ao paginar ou filtrar.

## Restrições
- App single-file (`index.html`, V23), offline-first, sem framework.
- Regra de ouro de UX: toda tela entendível por uma criança de 10 anos.
- Com a chave ligada, os marcados **ainda cruzam** com os filtros vigentes
  (um marcado que esteja filtrado por situação/curva não aparece): a seleção
  é um filtro **adicional**, não um bypass dos existentes.

## Abordagens consideradas
1. **Modo chave "Só marcados" (ESCOLHIDO).** Interruptor liga/desliga. Desligado =
   como hoje; ligado = só marcados. Não quebra o uso atual, sem surpresa de pedido
   vazio. Custo: um estado + um ponto de filtro a mais.
2. **Checkbox manda sempre.** Nada marcado = sugestão vazia. Mais simples
   mentalmente, mas muda o comportamento de hoje e arrisca "gerei e veio vazio".
   Descartado pelo dono.
3. **Seleção só na impressão (modal de conferência antes de imprimir).** Não mexe na
   tabela principal. Descartado: o dono quer marcar durante a revisão, item a item.

## O que já foi decidido
- Primeira coluna da tabela = checkbox. Chave + atalhos + contador no bloco de filtros.
- Identidade = HOST/código do produto (mesma chave usada p/ exibição).
- Estado: um `Set` de HOSTs marcados em `state`, salvo/restaurado no backup JSON.
- Pontos de código afetados: `render()` (coluna + header), `renderSugestoes()`
  (filtro adicional), fluxo de impressão (herda da sugestão), backup/restore.

## O que fica a cargo da implementação
- Nome exato do campo em `state` e chave no JSON do backup.
- Reaproveitar o helper de chave existente do produto (código/HOST) sem duplicar.
- Teste de fumaça (Playwright) cobrindo: marcar um item + ligar a chave → sugestão
  só com o marcado; desligar → volta ao conjunto filtrado.
