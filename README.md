# Teste JLOT — Julgamento da Orientação de Linhas (Versão Digital)

## 📖 Descrição

Este repositório contém a implementação digital do **Teste de Julgamento da Orientação de Linhas (Judgment of Line Orientation Test – JLOT)**, instrumento clássico em **neuropsicologia clínica** utilizado para avaliar a capacidade visuoespacial de julgar a orientação relativa de linhas.

O JLOT é amplamente empregado na avaliação de pacientes com **doença cerebrovascular**, **demências** (especialmente a doença de Alzheimer e a demência com corpos de Lewy), **lesões parietais** e em investigações de **distúrbios visuoespaciais**. A versão digital proposta busca **modernizar a aplicação**, com registro automatizado de desempenho, feedback auditivo na fase de treino, e exportação de resultados em diferentes formatos (PDF, JSON, CSV).

---

## 🎯 Objetivos do Projeto

* Implementar uma versão **interativa, responsiva e acessível** do JLOT.
* Permitir **prática inicial com feedback** antes do teste real.
* Oferecer **duas versões de aplicação**: curta (15 itens) e longa (30 itens).
* Disponibilizar **dados normativos ajustados por gênero**, conforme Qualls et al. (2000).
* Facilitar a **exportação de resultados** para integração com prontuários eletrônicos ou análises estatísticas.

---

## 🧩 Estrutura do Teste

1. **Fase de Instruções:** introdução e explicação da tarefa.
2. **Informações do Participante:** coleta de variáveis demográficas básicas (gênero).
3. **Prática:** 5 itens com feedback (visual e sonoro).
4. **Teste Real:** versão curta (15 itens) ou longa (30 itens).
5. **Resultados:** pontuação bruta, acurácia, percentil normativo e interpretação clínica.

---

## 🖥️ Tecnologias Utilizadas

* **[Tailwind CSS](https://tailwindcss.com/):** estilização responsiva e moderna.
* **JavaScript (vanilla):** lógica de aplicação do teste e registro de desempenho.
* **[jsPDF](https://github.com/parallax/jsPDF) + AutoTable:** exportação de relatórios em PDF.
* Exportação de dados em **CSV** e **JSON** para análises secundárias.

---

## 📊 Dados Normativos

* A versão curta (15 itens) utiliza normas publicadas por Qualls, Bliwise e Stringer (2000), com ajustes para gênero (pontuação acrescida de +1 para mulheres).
* As interpretações incluem categorias como **déficit severo, moderado, leve, limítrofe e normal**.
* A versão longa (30 itens) não possui normas digitalizadas nesta implementação.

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

---

👉 Deseja que eu prepare também uma **versão em inglês** do `README.md`, no mesmo estilo acadêmico, para facilitar a publicação internacional?
