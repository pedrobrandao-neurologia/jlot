# Teste JLOT — Julgamento da Orientação de Linhas (Versão Digital)

## 📖 Descrição

Este repositório contém a implementação digital do **Teste de Julgamento da Orientação de Linhas (Judgment of Line Orientation Test – JLOT)**, instrumento clássico em **neuropsicologia clínica** utilizado para avaliar a capacidade visuoespacial de julgar a orientação relativa de linhas.

O JLOT é amplamente empregado na avaliação de pacientes com **doença cerebrovascular**, **demências** (especialmente a doença de Alzheimer e a demência com corpos de Lewy), **lesões parietais** e em investigações de **distúrbios visuoespaciais**. A versão digital proposta busca **modernizar a aplicação**, com registro automatizado de desempenho, feedback auditivo na fase de treino, e exportação de resultados em diferentes formatos (PDF, JSON, CSV).

---

## 🎯 Objetivos do Projeto

* Implementar uma versão **interativa, responsiva e acessível** do JLOT.
* Permitir **prática inicial com feedback** antes do teste real.
* Oferecer **duas versões de aplicação**: curta (15 itens) e longa (30 itens), com **bancos de itens FIXOS**.
* Expor um **motor de pontuação parametrizado por demografia** (idade, escolaridade, sexo recebidos *de fora*), com **ganchos de integração** (callback/postMessage) para a plataforma-hospedeira.
* Facilitar a **exportação de resultados** (PDF, JSON, CSV) — todos refletindo o mesmo objeto.

> ⚠️ **Importante (validade psicométrica):** o banco de itens deste app é **ORIGINAL/customizado** — **não** corresponde aos itens proprietários de Benton/Qualls/Woodard. Por isso, **normas publicadas (ex.: Qualls et al., 2000) NÃO se aplicam** e **não** são exibidos percentis numéricos. A interpretação por percentil só deve ser reativada com **normas locais** coletadas com *este* banco específico.

---

## 🧩 Estrutura do Teste

1. **Fase de Instruções:** introdução e explicação da tarefa.
2. **Informações do Participante:** seleção de gênero — apenas **fallback** para uso *standalone*; em produção a demografia é recebida do host.
3. **Prática:** 5 itens fixos (`PRACTICE_5`) com feedback (visual + ícone/texto e sonoro).
4. **Teste Real:** versão curta (15 itens: `SHORT_A`/`SHORT_B`) ou longa (30 itens: `LONG_30`), em ordem fixa.
5. **Resultados:** pontuação bruta, acurácia e dados por item; percentil/interpretação ficam como **N/A** enquanto não houver normas locais para este banco.

---

## 🖥️ Tecnologias Utilizadas

* **[Tailwind CSS](https://tailwindcss.com/):** estilização responsiva e moderna.
* **JavaScript (vanilla):** lógica de aplicação do teste e registro de desempenho.
* **[jsPDF](https://github.com/parallax/jsPDF) + AutoTable:** exportação de relatórios em PDF.
* Exportação de dados em **CSV** e **JSON** para análises secundárias.

---

## 📊 Dados Normativos

* O motor normativo está centralizado em um objeto **`NORMS`** versionado, com `source` por tabela.
* Para os bancos atuais (customizados), **nenhum percentil numérico é exibido**: os resultados mostram `percentile: null`, `band: null` e `normSource: "Normatização local pendente (banco customizado)"`.
* A tabela histórica de **Qualls et al. (2000)** permanece no código apenas como **referência desativada** (`applicable: false`), pois se aplicava aos itens *oficiais* da forma curta de Benton, ausentes aqui.
* O ajuste **“+1 para mulheres”** (originário das normas da forma *completa* de Benton) é **configurável por norma** (`femalePlusOne.enabled`) e fica **desligado por padrão** — não é aplicado automaticamente.
* Há **ganchos** (`// TODO` + `null`) para futuros ajustes por **idade** (modelo MOANS) e **escolaridade/sexo** (modelo NEURONORMA), sem valores inventados.

### Integração com a plataforma-hospedeira

* Configuração opcional via `window.JLOT_CONFIG = { demographics: { sex, ageYears, educationYears }, shortForm, parallelMode, flags }`.
* Ao concluir, o app emite o objeto de resultados por **`window.JLOT_onComplete(results)`** e **`window.parent.postMessage({ type: 'JLOT_COMPLETE', payload: results })`** — mesmo conteúdo do PDF/JSON/CSV. O schema completo está documentado no topo do `index.html`.
* **Modo pesquisa** (flags desligadas por padrão): correção de assimetria “balanceada” (item + espelho), formas paralelas A/B (reteste) e registro de dificuldade/separação angular por item.

---

## 🚀 Como Utilizar

1. Clone este repositório:

   ```bash
   git clone https://github.com/seuusuario/jlot-digital.git
   ```
2. Abra o arquivo `index.html` em um navegador moderno (Google Chrome, Firefox, Edge).
3. Siga as instruções na tela.
4. Ao término do teste, exporte os resultados no formato desejado.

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
