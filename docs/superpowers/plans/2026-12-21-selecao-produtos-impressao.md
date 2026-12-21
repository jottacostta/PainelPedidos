# Seleção manual de produtos para a impressão — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Marcar produtos à mão na tabela de revisão e, com uma chave ligada, gerar sugestão/impressão só com os marcados.

**Architecture:** App single-file (`index.html`, V23). Acrescenta um `Set` de HOSTs em `state.selecionados` + flag `state.onlySelected`, uma coluna de checkbox na tabela `#rows`, controles no bloco de filtros, um filtro extra em `renderSugestoes()` e persistência no backup JSON. Sem framework; segue os padrões já usados por `state.matrix` (Set serializado como array no backup) e pela delegação de eventos em `#filters`.

**Tech Stack:** HTML/CSS/JS vanilla; testes Playwright + Chromium (`tests/smoke.cjs`), servidos por HTTP estático em `127.0.0.1:8765`.

**Spec:** `docs/superpowers/specs/2026-12-21-flags-selecao-impressao-design.md`

## Global Constraints
- Chave desligada (`state.onlySelected=false`) **não altera** o comportamento atual. (verbatim do design)
- Identidade do produto = **HOST** = `p.codigo` (string). Reaproveitar, não duplicar chave.
- Com a chave ligada, marcados **ainda cruzam** com os filtros vigentes (seleção é filtro adicional, não bypass).
- Regra de ouro de UX: tela entendível por uma criança de 10 anos (rótulos claros em pt-BR).
- Decisão de implementação (minha): **"Marcar todos os filtrados"** marca todo o conjunto de `visible()` (não só a página), para casar com o contador; **"Limpar seleção"** esvazia tudo.
- Tabela principal tem 18 colunas; ao virar 19, ajustar todos os `colspan` de fallback do `#rows`.

## Review Focus
- **Produto marcado que o filtro atual esconde:** com a chave ligada, não deve aparecer na sugestão (seleção não burla filtro). → coberto na Task 2.
- **Marcar na página 1, paginar/filtrar e voltar:** o check permanece (estado por HOST, não por DOM). → coberto na Task 1.
- **Chave ligada sem nada marcado:** sugestão vazia (e resumo coerente, sem erro). → coberto na Task 2.
- **Restaurar backup antigo sem `selecionados`:** não quebra; seleção vira vazia. → coberto na Task 3.
- **Reimportar ERP com HOST que não existe mais entre os marcados:** HOST órfão é inofensivo — o filtro da sugestão simplesmente não casa com nenhum produto; o contador reflete o tamanho do conjunto (não poda órfãos). → comportamento garantido pelo filtro da Task 2.

---

### Task 1: Coluna de seleção, estado e controles

**Files:**
- Modify: `index.html` (definição de `state`; `<thead>` da tabela principal @~26412; corpo de `render()` @~1130 linha da `<tr>` e os `colspan` de fallback; bloco de filtros @~25869; registro de handlers junto de `$("saveBtn").onclick` @~1971; função `visible()` @~996 já existe e será reusada)
- Test: `tests/smoke.cjs` (nova função `checkSelecaoControles(page)` chamada no runner principal)

**Interfaces:**
- Produces:
  - `state.selecionados: Set<string>` (HOSTs) e `state.onlySelected: boolean` (default `false`).
  - Elementos DOM: checkbox por linha `#rows input.sel[data-host="<codigo>"]`; chave `#onlySelected`; botões `#selectAllBtn`, `#clearSelBtn`; contador `#selCount`.
  - Funções: `toggleSelecao(host: string, on: boolean): void`, `marcarFiltrados(): void` (marca todos de `visible()`), `limparSelecao(): void`, `atualizarContadorSelecao(): void` (escreve "N marcados" em `#selCount`).

- [ ] **Step 1: Write the failing test** — em `tests/smoke.cjs`, adicionar `checkSelecaoControles(page)` e chamá-la no runner. Usa o caminho de backup sintético (sem PII):

```js
async function checkSelecaoControles(page){
  const products = Array.from({length:3},(_,i)=>({
    codigo:String(700000+i), descricao:'Sel '+(i+1), vendaUnidade:30, estoqueLojaUnidade:0,
    estoqueCDCaixa:20, quantidadeCaixa:1, pendenteCaixa:0, transitoCaixa:0, abc:'A',
    pasta:'LIMPEZA', valorCaixa:10, alertasCadastro:[],
  }));
  await page.locator('#backupFile').setInputFiles({name:'sel.json',mimeType:'application/json',
    buffer:Buffer.from(JSON.stringify({products}))});
  await page.waitForFunction(()=>document.querySelector('#notice').textContent.includes('Backup restaurado'));
  assert.equal(await page.locator('#selCount').innerText(),'0 marcados');
  await page.locator('#rows input.sel[data-host="700000"]').check();
  assert.equal(await page.locator('#selCount').innerText(),'1 marcados');
  await page.locator('#selectAllBtn').click();
  assert.equal(await page.locator('#selCount').innerText(),'3 marcados');
  await page.locator('#clearSelBtn').click();
  assert.equal(await page.locator('#selCount').innerText(),'0 marcados');
}
```

- [ ] **Step 2: Run suite to verify it fails** — Run: `node tests/smoke.cjs` (com o servidor estático em `127.0.0.1:8765`). Expected: FAIL (seletor `#selCount`/`input.sel` não existe).

- [ ] **Step 3: Implement** — adicionar `selecionados:new Set()` e `onlySelected:false` em `state`; `<th></th>` inicial no `<thead>` da tabela principal; `<td><input type="checkbox" class="sel" data-host="${esc(p.codigo)}" ${state.selecionados.has(p.codigo)?"checked":""}></td>` como primeira célula de cada `<tr>` em `render()`; incrementar os `colspan` de fallback do `#rows` (18→19); no bloco de filtros, antes/junto das curvas, inserir `<label><input id="onlySelected" type="checkbox"> Imprimir só os marcados</label>`, `<button id="selectAllBtn" type="button">Marcar todos os filtrados</button>`, `<button id="clearSelBtn" type="button">Limpar seleção</button>`, `<span id="selCount">0 marcados</span>`; implementar `toggleSelecao/marcarFiltrados/limparSelecao/atualizarContadorSelecao`; delegar `onchange` em `#rows` para `.sel` → `toggleSelecao`; ligar `#onlySelected` (seta `state.onlySelected` + `limparSugestoes?()` se existir + `render()`), `#selectAllBtn`→`marcarFiltrados`, `#clearSelBtn`→`limparSelecao`. Chamar `atualizarContadorSelecao()` ao fim de `render()`.

- [ ] **Step 4: Run suite to verify it passes** — Run: `node tests/smoke.cjs`. Expected: PASS (inclui "PASS" das demais checagens).

- [ ] **Step 5: Commit**

```bash
git add index.html tests/smoke.cjs
git commit -m "Seleciona produtos na tabela com checkbox, contador e atalhos"
```

---

### Task 2: Sugestão/impressão respeitam a seleção

**Files:**
- Modify: `index.html` (`renderSugestoes()` @~1365: o `.filter(p=>{...})` que monta `arr`)
- Test: `tests/smoke.cjs` (nova função `checkSelecaoSugestao(page)` no runner)

**Interfaces:**
- Consumes: `state.onlySelected`, `state.selecionados` (Task 1); `#suggestBtn`, `#suggestionRows` (já existem).

- [ ] **Step 1: Write the failing test** — `checkSelecaoSugestao(page)`: restaura backup com 3 produtos (HOSTs 700000..700002, curva A, pedido>0), marca só `700001`, liga `#onlySelected`, clica `#suggestBtn`:

```js
assert.equal(await page.locator('#suggestionRows tr').count(),1);
assert.match(await page.locator('#suggestionRows').innerText(),/700001/);
// desligar volta ao conjunto filtrado
await page.locator('#onlySelected').uncheck();
await page.locator('#suggestBtn').click();
assert.equal(await page.locator('#suggestionRows tr').count(),3);
// ligado e nada marcado => vazio (sem erro)
await page.locator('#onlySelected').check();
await page.locator('#clearSelBtn').click();
await page.locator('#suggestBtn').click();
assert.equal(await page.locator('#suggestionRows tr').count(),0);
```

- [ ] **Step 2: Run suite to verify it fails** — Run: `node tests/smoke.cjs`. Expected: FAIL (ligar a chave ainda traz 3).

- [ ] **Step 3: Implement** — em `renderSugestoes()`, no `.filter(p=>{...})`, adicionar no início da condição: `if(state.onlySelected && !state.selecionados.has(p.codigo)) return false;`. A impressão herda de `arr`, então nada mais a mudar; conferir que o resumo (`#suggestionSummary`) já trata `arr.length===0`.

- [ ] **Step 4: Run suite to verify it passes** — Run: `node tests/smoke.cjs`. Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add index.html tests/smoke.cjs
git commit -m "Restringe a sugestao e a impressao aos produtos marcados quando a chave esta ligada"
```

---

### Task 3: Persistência da seleção no backup JSON

**Files:**
- Modify: `index.html` (export do backup @~1971790 `const backup={...}`; import @~1972784 `state.matrix=new Set(...)`)
- Test: `tests/smoke.cjs` (nova função `checkSelecaoBackup(page)` no runner)

**Interfaces:**
- Consumes: `state.selecionados` (Task 1); padrão `[...state.matrix]` / `new Set(backup.matrix||[])` já existente.

- [ ] **Step 1: Write the failing test** — `checkSelecaoBackup(page)`: restaura um backup cujo JSON já traz `selecionados:["700001"]` junto de 3 produtos; verifica que o checkbox correspondente vem marcado e o contador reflete:

```js
await page.locator('#backupFile').setInputFiles({name:'selbk.json',mimeType:'application/json',
  buffer:Buffer.from(JSON.stringify({products, selecionados:['700001']}))});
await page.waitForFunction(()=>document.querySelector('#notice').textContent.includes('Backup restaurado'));
assert.equal(await page.locator('#rows input.sel[data-host="700001"]').isChecked(),true);
assert.equal(await page.locator('#selCount').innerText(),'1 marcados');
// backup antigo sem o campo não quebra
await page.locator('#backupFile').setInputFiles({name:'old.json',mimeType:'application/json',
  buffer:Buffer.from(JSON.stringify({products}))});
await page.waitForFunction(()=>document.querySelector('#notice').textContent.includes('Backup restaurado'));
assert.equal(await page.locator('#selCount').innerText(),'0 marcados');
```

- [ ] **Step 2: Run suite to verify it fails** — Run: `node tests/smoke.cjs`. Expected: FAIL (seleção não é lida do backup).

- [ ] **Step 3: Implement** — no export, acrescentar `selecionados:[...state.selecionados]` ao objeto `backup`; no import, acrescentar `state.selecionados=new Set(backup.selecionados||[])` (e resetar `state.onlySelected` conforme o restante do restore, mantendo default). Garantir `atualizarContadorSelecao()` após o `render()` do restore.

- [ ] **Step 4: Run suite to verify it passes** — Run: `node tests/smoke.cjs`. Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add index.html tests/smoke.cjs
git commit -m "Preserva a selecao de produtos no backup JSON da sessao"
```
