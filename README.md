# 📊 Painel de Gestão de Contratos — Power BI

Painel desenvolvido em **Power BI** para acompanhar os contratos de um hospital público: valores, fornecedores, modalidades de contratação e prazos de vigência.

O objetivo é dar à equipe de gestão uma visão rápida de **quanto se gasta, com quem e por quanto tempo**, e alertar sobre contratos **vencidos ou perto de vencer**.

---

## 🖼️ Telas do painel

### Índice
![Índice](Imagens/%C3%ADndice.jpeg)

### Visão Geral
![Visão Geral](Imagens/VisaoGeral.jpeg)

### Visão Financeira Geral
![Visão Financeira Geral](Imagens/VisaoFinanceira.jpeg)

### Rankings – Financeiro
![Rankings – Financeiro](Imagens/Rankings.jpeg)

### Quantidade – Financeiro
![Quantidade – Financeiro](Imagens/Quantidades.jpeg)

### Vigência dos Contratos
![Vigência dos Contratos](Imagens/Contratos.jpeg)

---

## 📑 Páginas

| Página | O que mostra |
|---|---|
| **Índice** | Navegação entre as páginas do painel |
| **Visão Geral** | Total de contratos, valor total e médio, tempo médio de vigência, valor por ano de início e contratos por categoria e duração |
| **Visão Financeira Geral** | Valor global dos contratos por categoria, modalidade, fornecedor e ano de início |
| **Rankings – Financeiro** | Top 5 contratos mais caros, fornecedores, categorias e modalidades por valor |
| **Quantidade – Financeiro** | Quantidade de contratos por tempo de vigência, fornecedor, ano e categoria |
| **Vigência dos Contratos** | Situação de cada contrato (vencido, vence em até 90 dias, vigente), valor por faixa de vigência e próximo contrato a vencer |

---

## 🧮 Principais cálculos (DAX)

| Nome | Tipo | Descrição |
|---|---|---|
| `Quantidade de Contratos` | Medida | Contagem distinta de contratos |
| `Valor do Contrato` | Medida | Soma do valor global dos contratos |
| `Ranking Contratos` | Medida | Posição de cada contrato por valor (`RANKX`) |
| `Situação da Vigência` | Coluna | Classifica em *Vencido*, *Vence em até 90 dias*, *Vigente por mais de 90 dias* ou *Sem data de término* |
| `Dias para Vencimento` | Coluna | Dias entre hoje e a data final do contrato |
| `Faixa de Vigência` | Coluna | Agrupa os contratos por duração (até 1 ano, 2 anos, 3 anos, 4 a 5 anos, mais de 5 anos) |
| `Próximo Contrato a Vencer` | Coluna | Texto com número, fornecedor, data e dias restantes do próximo vencimento |
| `Valor Anual Estimado` | Coluna | Valor global dividido pelo tempo de vigência |

---

## 🔧 Tratamento dos dados (Power Query)

A fonte original é uma planilha de controle com cabeçalhos em várias linhas e valores em formatos variados. No Power Query foram feitos:

- Promoção de cabeçalhos em múltiplos níveis;
- Conversão de textos como `N/A` e `-` em zero nos campos de valor;
- Criação de uma data final "limpa", tratando contratos com prazo **indeterminado**;
- Conversão do tempo de contrato para número (anos);
- Padronização de categorias;
- **Remoção das colunas com dados pessoais** (nomes, funções, portarias e e-mails dos fiscais), que não são usadas no painel.

---

## 🔒 Privacidade

Este repositório contém **apenas a estrutura do painel** (layout, medidas e transformações). **Nenhum dado** está publicado:

- o arquivo com os dados importados (`cache.abf`) e os arquivos `.pbix` estão no `.gitignore`;
- a planilha de origem não faz parte do repositório;
- o caminho da fonte de dados foi substituído por um caminho genérico.

---

## ▶️ Como abrir

1. Clone ou baixe este repositório.
2. Abra o arquivo **`BigGitHub.pbip`** no **Power BI Desktop**.
3. Como os dados não estão incluídos, os visuais abrirão vazios. Para carregar dados, vá em *Transformar dados → Configurações da fonte de dados → Alterar fonte* e aponte para uma planilha com a mesma estrutura de colunas.

**Requisito:** Power BI Desktop com suporte a projetos `.pbip` (formato PBIR/TMDL).

---

## 🛠️ Tecnologias

- Power BI Desktop (projeto `.pbip`)
- Power Query (M)
- DAX
- Git / GitHub

---

## 👤 Autor

**Gabriel Jackson** — Analista de Dados
[GitHub: @Gafelck](https://github.com/Gafelck)

---
