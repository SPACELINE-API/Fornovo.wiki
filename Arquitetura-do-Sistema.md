# 🏗️ Arquitetura do Sistema

> Documentação dos componentes, fluxo de dados e funcionamento na prática do sistema de automação de memoriais de cálculo. Toda a infraestrutura opera localmente, sem dependência de serviços externos ou cloud.



## Índice

| Seção | Descrição |
|---|---|
| [1. Visão Geral](#1-visão-geral) | Estrutura geral do sistema |
| [2. Componentes do Sistema](#2-componentes-do-sistema) | Frontend, backend, IA e banco |
| [3. Fluxo de Dados](#3-fluxo-de-dados) | Comunicação entre componentes |
| [4. Funcionamento na Prática](#4-funcionamento-na-prática) | Pipeline completo |
| [5. Stack Tecnológica](#5-stack-tecnológica) | Tecnologias utilizadas |



## 1. Visão Geral

O sistema opera **100% localmente**, ou seja, sem deploy em cloud, sem dependência de APIs externas e sem transmissão de dados para fora da infraestrutura da organização. Essa decisão garante conformidade com os requisitos de privacidade do Exército Brasileiro e elimina qualquer custo recorrente de infraestrutura externa.

A arquitetura é composta por quatro camadas principais que atuam em conjunto: o **frontend React** como interface do usuário, o **backend Django** como núcleo de regras de negócio, o **modelo de IA local (Ollama + LLaMA 3.1:8b)** responsável pela geração dos documentos, e o **ChromaDB** como base de conhecimento vetorial das normas NBR.

O sistema cobre dois grandes domínios funcionais:

- **Geração de documentos técnicos** — memorial de cálculo, relatório de conformidade e especificação técnica, gerados automaticamente a partir do levantamento de campo e da planta CAD.
- **Gestão de projetos** — armazenamento, acompanhamento e controle de acesso dos projetos cadastrados, com dashboard de métricas para a equipe.



## 2. Componentes do Sistema


### Frontend (React)
Interface web utilizada pelos engenheiros e técnicos. Responsável por todas as interações do usuário com o sistema: preenchimento do levantamento de campo, upload de plantas CAD, gestão de projetos, cadastro de normas NBR, visualização de documentos gerados e acompanhamento de métricas no dashboard.

A comunicação com o backend é feita via **Axios**, realizando requisições HTTP à API Django.

**Tecnologias:** React · Axios · HTTP

---

### Backend (Django)
Núcleo do sistema. Responsável por toda a lógica de negócio: recepção dos dados de levantamento, processamento dos arquivos CAD (`.dxf` / `.dwg`), orquestração das chamadas ao modelo de IA, persistência dos dados no PostgreSQL e controle de acesso dos usuários via JWT.

É o componente que coordena o pipeline de geração de documentos — recebe os dados de entrada, consulta as normas relevantes no ChromaDB, envia o contexto ao Ollama e consolida os documentos gerados (Excel e Word).

**Tecnologias:** Django · Python · JWT · HTTP

---

### Banco de Dados Relacional (PostgreSQL)
Banco principal do sistema. Armazena todos os dados estruturados: projetos, funcionários, arquivos, levantamentos manuais, dados extraídos do CAD, especificações técnicas geradas e relatórios de conformidade.

**Tecnologias:** PostgreSQL

---

### Base Vetorial (ChromaDB)
Banco de dados vetorial que armazena as normas NBR em formato de embeddings, permitindo busca semântica. Quando o sistema vai gerar um documento, o backend consulta o ChromaDB para recuperar os trechos de normas mais relevantes para aquele projeto e disciplina — esse contexto é então enviado ao Ollama junto com os dados do levantamento, implementando o padrão **RAG (Retrieval-Augmented Generation)**.

**Tecnologias:** ChromaDB · Embeddings

---

### Modelo de IA Local (Ollama + LLaMA 3.1:8b)
Modelo de linguagem executado localmente via Ollama. Recebe como entrada o contexto montado pelo backend — dados do levantamento de campo, dados extraídos do CAD e trechos das normas NBR recuperados do ChromaDB — e gera o conteúdo textual dos documentos: as seções da especificação técnica e a análise de conformidade do relatório.

Por rodar inteiramente on-premise, nenhum dado do projeto é transmitido a serviços externos.

**Tecnologias:** Ollama · LLaMA 3.1:8b

---

## 3. Fluxo de Dados

```
[Usuário — Engenheiro/Técnico]
        |
        ↓
  [Frontend — React]
        |
        | Axios (HTTP)
        ↓
  [Backend — Django]
        |
        |—— Leitura/Escrita ——→ [PostgreSQL]
        |
        |—— Busca semântica ——→ [ChromaDB]
        |       (normas NBR relevantes ao projeto)
        |
        |—— Prompt + contexto ——→ [Ollama — LLaMA 3.1:8b]
        |       (levantamento + dados CAD + normas)
        |
        |←— Conteúdo gerado ———
        |
        | Consolida Excel + Word
        |
        | Axios (HTTP)
        ↓
  [Frontend — React]
        |
        ↓
[Usuário — visualiza e baixa os documentos]
```

---

## 4. Funcionamento na Prática

### Passo 1 - Cadastro de Normas NBR
Antes de qualquer geração de documento, o administrador cadastra as normas NBR aplicáveis na aba dedicada do sistema. O backend processa o conteúdo de cada norma, gera os embeddings e os armazena no ChromaDB. Esse passo é pré-requisito para que a IA tenha base de conhecimento para analisar conformidade e redigir as especificações.

### Passo 2 - Criação do Projeto
O engenheiro cria um novo projeto informando nome, cliente, localização, disciplinas envolvidas e datas. O projeto é persistido no PostgreSQL e passa a ser o ponto de agregação de todos os documentos e dados relacionados àquela obra.

### Passo 3 - Levantamento de Campo
O técnico preenche manualmente os dados de levantamento - dimensões de ambientes, vãos, alvenarias, pilares, vigas, lajes e demais elementos - diretamente na interface do sistema. Esses dados são salvos na tabela `dados_manuais` e servirão como entrada para a geração dos documentos.

### Passo 4 - Upload da Planta CAD
O engenheiro faz o upload do arquivo de planta no formato `.dxf` ou `.dwg`. Ao confirmar o upload, o pipeline de geração é disparado automaticamente pelo backend:

1. O arquivo CAD é processado e os dados dos layers são extraídos e persistidos em `dados_extraidos`.
2. O backend monta o prompt combinando os dados do levantamento manual, os dados extraídos do CAD e os trechos de normas NBR recuperados semanticamente do ChromaDB.
3. O Ollama recebe o prompt e gera o conteúdo textual dos documentos.
4. O backend consolida os resultados e produz os arquivos finais: **Memorial de Cálculo** (Excel), **Especificação Técnica** (Word) e **Relatório de Conformidade** (Word).

### Passo 5 - Visualização e Download
Os documentos gerados ficam disponíveis na página do projeto. O engenheiro pode localizá-los diretamente na interface e baixar os arquivos.

### Passo 6 - Gestão e Acompanhamento
Além da geração de documentos, o sistema funciona como plataforma de gestão de projetos: controle de status por projeto, histórico de documentos gerados, controle de acesso por usuário e dashboard com métricas essenciais da equipe e do portfólio de obras.

---

## 5. Stack Tecnológica

| Camada | Tecnologia |
|--------|------------|
| Frontend | React |
| Integração Frontend → Backend | Axios |
| Backend | Django (Python) |
| Banco de Dados Relacional | PostgreSQL |
| Base Vetorial (normas NBR) | ChromaDB |
| Modelo de IA | LLaMA 3.1:8b via Ollama |
| Autenticação | JWT |
| Processamento de CAD | Python (`.dxf` / `.dwg`) |
| Infraestrutura | On-premise (100% local) |
| Comunicação entre componentes | HTTP / TCP |

