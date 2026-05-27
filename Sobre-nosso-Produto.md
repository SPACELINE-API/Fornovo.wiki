# 📄 Sistema Fornovo

> API de automação para geração de memoriais de cálculo, relatórios de conformidade NBR e especificações técnicas — eliminando o trabalho manual repetitivo e reduzindo erros em projetos de engenharia.

## Contexto do Projeto
 
### O Problema
 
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
 
### A Solução
 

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
 
### Extração e Processamento de Dados
 
- Extração automatizada de informações a partir de plantas CAD (`.dxf` / `.dwg`)
- Processamento de levantamento de campo com cálculo automático de áreas, volumes e quantitativos por ambiente
- Suporte a múltiplas disciplinas (civil, elétrica, hidráulica) e diferentes tipologias de obra
### Geração de Documentos Técnicos
 
- Geração de memorial de cálculo estruturado por disciplina, com quantitativos por ambiente
- Análise automatizada de conformidade com as normas NBR cadastradas no sistema
- Emissão de relatório de conformidade com status por critério (**Conforme ✅** / **Não Conforme ❌** / **Inconclusivo ⚠️**), justificativa e recomendação de correção
- Geração de especificações técnicas com preenchimento automático das seções fixas via IA
### Gestão e Controle
 
- Gestão de projetos com histórico de documentos gerados por obra
- Controle de acesso por nível de usuário (administrador e engenheiro/técnico)
- Cadastro e gerenciamento de normas NBR utilizadas na análise de conformidade
- Dashboard com métricas essenciais da equipe e do portfólio de projetos

---

## O que este Sistema não faz

Para deixar claro o escopo real do sistema:

- Não elabora orçamentos ou planilhas de custos
- Não substitui a análise crítica do engenheiro
- Não substitui assinatura de responsabilidade técnica
- Não integra diretamente com softwares CAD ou BIM

---

## Backlog do Produto
 
> Lista das funcionalidades planejadas para o sistema ao longo das sprints do projeto.

| Rank | User Story | Prioridade | Sprint |
|----|---------|----------|------|
| 1 | Como engenheiro, quero criar um novo projeto, para registrar as informações da obra no sistema  | Alta | 1 |
| 2 | Como projetista, quero preencher um formulário de levantamento de campo, para fornecer os dados necessários para geração do memorial de cálculo  | Altíssima | 1 |
| 3 | Como projetista, quero importar arquivos CAD no formato DXF, para utilizar os dados da planta no memorial de cálculo | Altíssima | 1 |
| 4 | Como engenheiro, quero que o sistema extraia coordenadas e elementos geométricos da planta CAD, para utilizar essas informações nos cálculos do projeto | Alta | 1 |
| 5 | Como engenheiro, quero que o sistema realize automaticamente os cálculos do memorial técnico de acordo com as fórmulas definidas, para garantir precisão nos resultados e agilizar a elaboração do documento do projeto | Altíssima | 1 |
| 6 | Como projetista, quero exportar o memorial de cálculo em planilha Excel e salvar os dados do memorial no sistema, para facilitar a análise, documentação e armazenamento das informações do projeto | Média | 1 |
| 7 | Como engenheiro, quero atualizar, adicionar ou remover normas NBR no sistema, para garantir que as especificações técnicas e cálculos estejam sempre de acordo com as normas mais recentes  | Média | 1 |
| 8 | Como projetista, quero visualizar todos os projetos cadastrados, para acompanhar o andamento das obras  | Baixa | 1 |
| 9 | Como usuário, quero filtrar projetos pelo status (em progresso, revisão ou concluído), para identificar rapidamente o estado da obra  | Baixa | 1 |
| 10 | Como projetista, quero buscar um projeto pelo nome, para encontrar rapidamente um projeto específico  | Baixa | 1 |
| 11 | Como usuário, quero atualizar o status do projeto de acordo com a regra de negócio, seguindo a sequência: de Pendente para Em andamento, depois para Em revisão e, por fim, Concluído| Média | 2 |
| 12 | Como usuário do sistema, quero realizar login com email e senha, para acessar as funcionalidades do sistema de forma segura  | Média | 2 |
| 13 | Como administrador, quero que todos os usuários tenham acesso padrão às funcionalidades do sistema, para garantir simplicidade no uso | Média | 2 |
| 14 | Como administrador, quero cadastrar novos funcionários e desativar funcionários antigos, para manter o controle atualizado dos usuários que podem acessar o sistema | Alta | 2 |
| 15 | Como engenheiro, quero utilizar inteligência artificial para auxiliar na geração das especificações técnicas e para automatizar a documentação do projeto  | Altíssima | 3 |
| 16 | Como engenheiro, quero que as especificações técnicas sejam geradas com base nas normas NBR, para garantir conformidade com as normas técnicas brasileiras  | Alta | 3 |
| 17 | Como engenheiro, quero visualizar todo o sistema por meio de um dashboard, com indicadores e dados resumidos, para acompanhar o andamento e tomar decisões com mais facilidade | Baixa | 3 |

