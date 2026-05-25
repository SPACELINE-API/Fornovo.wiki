
# 🗄️ Modelagem de Dados

> Documentação do esquema do banco de dados relacional (PostgreSQL) utilizado pelo sistema de automação de memoriais de cálculo. Armazena projetos, arquivos CAD, dados de levantamento, normas NBR, especificações técnicas e relatórios de conformidade gerados.



## 1. Diagrama — Modelo Lógico


<p align="center">
  <img width="800" height="512" alt="Untitled design (1)" src="https://github.com/user-attachments/assets/6951e63e-680d-4ae8-aa8d-685af3654261" />
</p>

## 2. Descrição das Tabelas


### `funcionarios` (Funcionários)
Armazena as contas de acesso dos engenheiros e técnicos que utilizam o sistema.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_funcionario` | Number | Identificador único do funcionário (Chave Primária) |
| `senha` | Texto | Senha armazenada como hash |
| `nome` | Texto | Nome completo do funcionário |
| `email` | Texto | E-mail utilizado para login |
| `status` | Texto | Situação do cadastro (ativo/inativo) |
| `nivel_acesso` | Texto | Nível de permissão do usuário (ex: administrador, engenheiro, técnico) |

**Relacionamentos:**
- `funcionarios.id_funcionario` é referenciada por `projeto.id_funcionario` — Um funcionário pode ser responsável por vários projetos.

---

### `projeto` (Projetos)
Entidade central do sistema. Representa cada obra ou reforma cadastrada, agregando todos os documentos e dados gerados a partir dela.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_projeto` | Number | Identificador único do projeto (Chave Primária) |
| `id_funcionario` | Number | Chave estrangeira que referencia `funcionarios.id_funcionario` |
| `nome` | Texto | Nome do projeto ou da obra |
| `descricao` | Texto | Descrição geral do projeto |
| `cliente` | Texto | Nome do cliente ou unidade solicitante |
| `localizacao` | Texto | Endereço ou localização da obra |
| `data_inicio` | Date | Data de início do projeto |
| `data_fim` | Date | Data de conclusão prevista ou efetiva |
| `status` | Texto | Situação atual do projeto (ex: em andamento, concluído) |

**Relacionamentos:**
- `projeto.id_projeto` é referenciada por `arquivos.id_projeto` — Um projeto pode ter vários arquivos CAD.
- `projeto.id_projeto` é referenciada por `dados_manuais.id_projeto` — Um projeto pode ter vários registros de levantamento manual.
- `projeto.id_projeto` é referenciada por `especificacao.id_projeto` — Um projeto pode ter várias especificações técnicas geradas.
- `projeto.id_projeto` é referenciada por `relatorio_conformidade.id_projeto` — Um projeto pode ter vários relatórios de conformidade.
- `projeto.id_projeto` é referenciada por `possui.id_projeto` — Um projeto pode estar associado a várias normas.

---

### `normas` (Normas NBR)
Tabela de referência que cadastra as normas técnicas utilizadas na análise de conformidade dos projetos.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_norma` | Number | Identificador único da norma (Chave Primária) |
| `descricao` | Texto | Descrição detalhada da norma e de sua aplicação |
| `nome` | Texto | Nome da norma (ex: NBR 5410, NR-10) |
| `serie` | Texto | Série ou família normativa à qual pertence |
| `ano` | Texto | Ano de publicação ou última revisão |
| `codigo` | Número(4) | Código numérico identificador da norma |
| `arquivo` | Texto | Caminho ou referência ao arquivo da norma cadastrada |

**Relacionamentos:**
- `normas.id_norma` é referenciada por `possui.id_norma` — Uma norma pode estar associada a vários projetos.

---

### `possui` (Projeto × Norma)
Tabela associativa que registra quais normas NBR se aplicam a cada projeto, formando a base da análise de conformidade.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_norma` | Number | Chave estrangeira que referencia `normas.id_norma` |
| `id_projeto` | Number | Chave estrangeira que referencia `projeto.id_projeto` |

> 💡 **Nota:** A combinação `(id_norma, id_projeto)` forma a chave primária composta desta tabela.

---

### `arquivos` (Arquivos CAD)
Registra os arquivos de planta enviados para o sistema, incluindo o binário extraído para processamento.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_arquivo` | Texto | Identificador único do arquivo (Chave Primária) |
| `id_projeto` | Texto | Chave estrangeira que referencia `projeto.id_projeto` |
| `caminho` | Texto | Caminho de armazenamento do arquivo no servidor |
| `tipo` | Texto | Formato do arquivo (ex: `.dxf`, `.dwg`) |
| `nome` | Texto | Nome original do arquivo enviado |

**Relacionamentos:**
- `arquivos.id_arquivo` é referenciada por `dados_extraidos.id_dados` — Um arquivo pode gerar um conjunto de dados extraídos.

---

### `dados_extraidos` (Dados Extraídos do CAD)
Armazena os dados brutos extraídos automaticamente dos arquivos CAD após o processamento dos layers.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_dados` | Número | Identificador único do registro de extração (Chave Primária) |
| `dados_binarios` | Texto | Dados extraídos do arquivo CAD em formato binário/serializado |

**Relacionamentos:**
- `dados_extraidos` se relaciona com `arquivos` (1:1) — Cada arquivo gera um único conjunto de dados extraídos.
- `dados_extraidos` se relaciona com `relatorio_conformidade` (1:1) — Os dados extraídos de um arquivo originam um relatório de conformidade.

---

### `dados_manuais` (Levantamento Manual)
Armazena os dados inseridos manualmente pelo engenheiro ou técnico durante o levantamento de campo, complementando ou substituindo os dados extraídos do CAD.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_projeto` | Texto | Chave estrangeira que referencia `projeto.id_projeto` |
| `id_dados_manuais` | Texto | Identificador único do registro de levantamento (Chave Primária) |
| `dados` | Texto | Dados estruturados do levantamento (dimensões, vãos, elementos por ambiente) |

---

### `especificacao` (Especificações Técnicas)
Registra as especificações técnicas geradas pelo sistema para cada projeto, incluindo as seções preenchidas automaticamente pela IA.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_especificacao` | Texto | Identificador único da especificação (Chave Primária) |
| `id_projeto` | Texto | Chave estrangeira que referencia `projeto.id_projeto` |
| `nome` | Texto | Nome da especificação gerada |
| `descricao` | Texto | Descrição do escopo da especificação |
| `versao` | Texto | Versão do documento gerado |
| `data_geracao` | Texto | Data e hora em que a especificação foi gerada |

---

### `relatorio_conformidade` (Relatório de Conformidade)
Armazena os relatórios de conformidade NBR gerados após a análise de cada projeto, com os resultados da verificação por critério.

| Campo | Tipo | Descrição |
|-------|------|-----------|
| `id_relatorio` | Número(4) | Identificador único do relatório (Chave Primária) |
| `id_projeto` | Número(4) | Chave estrangeira que referencia `projeto.id_projeto` |
| `nome` | Texto | Nome do relatório gerado |
| `data_criacao` | Date | Data de geração do relatório |
| `caminho` | Texto | Caminho do arquivo do relatório exportado |
