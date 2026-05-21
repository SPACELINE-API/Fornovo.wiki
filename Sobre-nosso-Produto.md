[🏠 Home](../../wiki) · [📄 Documentação do Produto](../produto) · **Sobre**

---

# 📄 Sistema Fornovo

> API de automação para geração de memoriais de cálculo, relatórios de conformidade NBR e especificações técnicas — eliminando o trabalho manual repetitivo e reduzindo erros em projetos de engenharia.

## O Problema

Engenheiros e técnicos responsáveis por projetos de reforma e construção precisam produzir, para cada obra, um conjunto extenso de documentos técnicos:

- **Memorial de cálculo** — registra dimensões, áreas, vãos e elementos estruturais de cada ambiente
- **Relatório de conformidade** — verifica se o projeto atende às normas NBR aplicáveis
- **Especificações técnicas** — descrevem materiais, métodos e exigências por disciplina

Hoje, esses documentos são produzidos majoritariamente de forma manual. O engenheiro coleta dados em campo, preenche planilhas, interpreta normas e redige textos padronizados que se repetem projeto a projeto.

Esse processo é:

- lento
- propenso a inconsistências
- repetitivo
- dependente de retrabalho manual

Além disso, consome tempo técnico que poderia ser utilizado em análise e tomada de decisão.

---

## A Solução

O sistema automatiza as três etapas centrais desse fluxo.

### 1. Geração do Memorial de Cálculo

A partir dos dados de levantamento de campo preenchidos pelo engenheiro — dimensões de ambientes, vãos, alvenarias, pilares, vigas e lajes — o sistema processa os quantitativos e gera automaticamente o memorial estruturado por disciplina:

- Civil
- Elétrica
- Hidráulica


### 2. Relatório de Conformidade com Normas NBR

Após a geração do memorial, o sistema analisa o projeto contra um conjunto de normas cadastradas, como:

- NBR 5410
- NBR 5419
- NR-10
- NBR 6123
- NBR 9050

O sistema então emite um relatório técnico com o status de cada critério verificado:

- **Conforme ✅**
- **Não Conforme ❌**
- **Inconclusivo ⚠️**

Para cada não conformidade, o relatório detalha:

- justificativa técnica
- recomendação de correção


### 3. Especificações Técnicas com Apoio de IA

As especificações técnicas possuem seções fixas e padronizadas que se repetem entre projetos, como:

- serviços preliminares
- movimentos de solo
- sistemas estruturais

O sistema utiliza IA para preencher automaticamente essas partes, deixando para o engenheiro apenas:

- revisão técnica
- informações específicas da obra
- descrição do projeto
- dados do cliente
- localização
- complementação dimensional

---

## Público-Alvo

| Perfil | Descrição |
|---|---|
| **Engenheiros** | Responsáveis técnicos que elaboram memoriais, assinam ARTs e validam a conformidade dos projetos |
| **Técnicos** | Profissionais que realizam levantamento de campo e alimentam os dados de entrada do sistema |

---

## Principais Funcionalidades

- Processamento de levantamento de campo com cálculo automático de áreas, volumes e quantitativos
- Geração de memorial de cálculo estruturado por disciplina
- Análise automatizada de conformidade com normas NBR
- Emissão de relatório técnico com status, justificativas e recomendações
- Geração de especificações técnicas com apoio de IA
- Suporte a múltiplas disciplinas e tipologias de obra

---

## O que este Sistema não faz

Para deixar claro o escopo real do sistema:

- Não elabora orçamentos ou planilhas de custos
- Não substitui a análise crítica do engenheiro
- Não substitui assinatura de responsabilidade técnica
- Não integra diretamente com softwares CAD ou BIM

---

➡️ [Principais Funcionalidades](./principais-funcionalidades.md)