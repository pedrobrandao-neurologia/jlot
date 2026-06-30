# Teste JLOT — Julgamento da Orientação de Linhas (Versão Digital)

## 📖 Descrição

Este repositório contém a implementação digital do **Teste de Julgamento da Orientação de Linhas (Judgment of Line Orientation Test – JLOT)**, instrumento clássico em **neuropsicologia clínica** utilizado para avaliar a capacidade visuoespacial de julgar a orientação relativa de linhas.

O JLOT é amplamente empregado na avaliação de pacientes com **doença cerebrovascular**, **demências** (especialmente a doença de Alzheimer e a demência com corpos de Lewy), **lesões parietais** e em investigações de **distúrbios visuoespaciais**.

Esta versão digital é uma **aplicação self-contained em um único arquivo** (`index.html`), pensada para **portabilidade** e **integração com plataformas-hospedeiras** (ex.: Nexo Cognitivo). Oferece registro automatizado de desempenho, feedback auditivo na fase de treino e exportação de resultados em PDF, JSON e CSV.

---

## 🎯 Objetivos do Projeto

* Implementar uma versão **interativa, responsiva e acessível** do JLOT.
* Permitir **prática inicial com feedback** antes do teste real.
* Oferecer **duas versões de aplicação**: curta (15 itens) e longa (30 itens), com **bancos de itens FIXOS**.
* Expor um **motor de pontuação parametrizado por demografia** (idade, escolaridade, sexo recebidos *de fora*), com **ganchos de integração** (callback/postMessage) para a plataforma-hospedeira.
* Facilitar a **exportação de resultados** (PDF, JSON, CSV) — todos refletindo o mesmo objeto.

> ⚠️ **Importante (validade psicométrica):** o banco de itens deste app é **ORIGINAL/customizado** — **não** corresponde aos itens proprietários de Benton/Qualls/Woodard.
>
> 🧪 **Versão de coleta (Nexo Cognitivo):** nesta versão a **camada normativa está desligada** (`NORMS.interpretationEnabled = false`). O app **apenas mede e exporta dados brutos** — **não** exibe nem exporta **percentil, faixa ou interpretação clínica** (saem sempre `null`). A plataforma **Nexo Cognitivo** coletará uma ampla amostra brasileira e gerará as **normas locais** depois; para ativá-las, basta preencher as tabelas em `NORMS` e ligar o *gate* — sem refatorar.

---

## 🧩 Estrutura do Teste

1. **Fase de Instruções:** introdução e explicação da tarefa.
2. **Informações do Participante:** seleção de gênero — apenas **fallback** para uso *standalone*; em produção a demografia é recebida do host.
3. **Prática:** 5 itens fixos (`PRACTICE_5`) com feedback (visual + ícone/texto e sonoro).
4. **Teste Real:** versão curta (15 itens: `SHORT_A`/`SHORT_B`) ou longa (30 itens: `LONG_30`), em ordem fixa.
5. **Resultados:** pontuação bruta, acurácia e **tempo médio de resposta**, mais dados completos por item. **Sem percentil/faixa/interpretação** nesta versão.

---

## 🖥️ Tecnologias Utilizadas

* **[Tailwind CSS](https://tailwindcss.com/) (via CDN):** estilização responsiva e moderna.
* **JavaScript (vanilla):** lógica de aplicação do teste e registro de desempenho.
* **[jsPDF](https://github.com/parallax/jsPDF) + AutoTable (via CDN):** exportação de relatórios em PDF.
* Exportação de dados em **CSV** e **JSON** para análises secundárias.

> ℹ️ Como Tailwind e jsPDF são carregados por **CDN**, é necessária **conexão com a internet** na primeira carga para o estilo completo e a exportação em PDF. A lógica do teste (medição e exportação JSON/CSV) é JavaScript puro e funciona mesmo sem os CDNs.

---

## ♿ Acessibilidade e Ergonomia

* **Seleção por mouse/toque** (escolhe a linha mais próxima do ângulo do clique, robusto à sobreposição do leque) e **por teclado** (teclas **1–11**; `Tab` + `Enter`/`Espaço`).
* **Foco visível**, rótulos **ARIA** nas linhas e **feedback não-só-cor** (ícone + texto + pista de espessura).
* **Modo tela cheia** opcional e **proporção de tela constante** para estabilidade geométrica.
* **Recuperação de sessão** em caso de reabertura acidental (via `sessionStorage`, **sem persistir dados pessoais**).

---

## 📊 Dados Normativos

* **Camada normativa DESLIGADA nesta versão** (`NORMS.interpretationEnabled = false`): `computeResult` retorna **sempre** `percentile: null`, `band: null`, `adjustedScore = rawScore` e `normSource: "Normas locais pendentes (Nexo Cognitivo)"`. Nada de percentil/faixa/interpretação na tela, no PDF, no CSV ou no JSON.
* O motor normativo está centralizado em um objeto **`NORMS`** versionado, com `source` por tabela, **pronto para receber coeficientes** — ativar no futuro é apenas preencher `forms[...].table`, marcar `applicable: true` e `interpretationEnabled: true`, **sem refatorar**.
* A tabela histórica de **Qualls et al. (2000)** permanece apenas como **referência desativada** (`applicable: false`) — aplicava-se aos itens *oficiais* de Benton, ausentes aqui.
* Ajuste **“+1 mulheres”**: `femalePlusOne.enabled = false` **permanentemente** nesta versão (o efeito de sexo será estimado empiricamente na normatização local).
* Ganchos `null` para ajustes por **idade**, **escolaridade** e **sexo** — virão das normas locais da plataforma. Parâmetro **TRI `b`** por item também `null` (estimado com N grande).

### Integração com a plataforma-hospedeira

* Configuração opcional via `window.JLOT_CONFIG = { demographics: { sex, ageYears, educationYears }, shortForm, parallelMode, flags }`.
* Ao concluir, o app emite o objeto de resultados por **`window.JLOT_onComplete(results)`** e **`window.parent.postMessage({ type: 'JLOT_COMPLETE', payload: results })`** — mesmo conteúdo do PDF/JSON/CSV. O schema completo está documentado no topo do `index.html`.
* Cada tentativa exporta a matéria-prima da normatização: `itemId`, alvo/resposta (índices e ângulos), `isCorrect`, `errorType`, `d`, `angularSeparationDeg`, `b`, `perLine`, `reactionTime`, `timestamp`.
* **Modo pesquisa** (flags desligadas por padrão): correção de assimetria “balanceada” (item + espelho), formas paralelas A/B (reteste) e registro de dificuldade/separação angular por item.
* **Versão/commit:** `app.commit` usa o placeholder `__COMMIT__`, substituído pelo hash curto do commit no deploy via GitHub Action (`.github/workflows/deploy.yml`).

---

## 🚀 Como Utilizar

1. Clone este repositório:

   ```bash
   git clone https://github.com/pedrobrandao-neurologia/jlot.git
   ```
2. Abra o arquivo `index.html` em um navegador moderno (Google Chrome, Firefox, Edge) — com conexão à internet para os recursos via CDN.
3. Siga as instruções na tela (mouse/toque ou teclas **1–11**).
4. Ao término do teste, exporte os resultados no formato desejado (PDF, JSON ou CSV).

---

## ⚠️ Aviso Importante

* Esta versão é destinada a **pesquisa e ensino**.
* Não deve ser utilizada como substituto direto de avaliações clínicas realizadas por **neuropsicólogos ou neurologistas** qualificados.
* O uso clínico requer adaptação transcultural, normatização local e avaliação ética prévia.

---

## 📚 Referências

1. Benton AL, Hamsher K deS, Varney NR, Spreen O. *Contributions to Neuropsychological Assessment: A Clinical Manual.* 2nd ed. New York: Oxford University Press; 1983.
2. Qualls CE, Bliwise NG, Stringer AY. Short forms of the Benton Judgment of Line Orientation Test. *Arch Clin Neuropsychol.* 2000;15(2):159-163. doi:10.1016/S0887-6177(98)00102-2
3. Trojano L, Conson M. Visuospatial and visuoconstructive deficits. In: Godefroy O, Bogousslavsky J, eds. *The Behavioral and Cognitive Neurology of Stroke.* 2nd ed. Cambridge: Cambridge University Press; 2007:226-247.
4. Possin KL. Visual spatial cognition in neurodegenerative disease. *Neurocase.* 2010;16(6):466-487. doi:10.1080/13554791003623384

---

## ✒️ Autor

Universidade de Brasília (UnB)
