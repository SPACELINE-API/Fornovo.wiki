# 📋 Requisitos do Sistema

> Levantamento dos requisitos funcionais e não funcionais que orientam o desenvolvimento do sistema de automação de documentações técnicas do Exército — Guarnição de Caçapava.


## ▫️ Requisitos Funcionais

| Requisito | Descrição |
|---|---|
| **RF01** | **Upload e Leitura de Plantas CAD:** O sistema deve permitir o upload de arquivos de planta em formato CAD (`.dxf`) e realizar a extração automática das informações contidas nos layers do projeto. |
| **RF02** | **Levantamento de Campo:** O sistema deve permitir o registro estruturado dos dados de levantamento de campo por ambiente — dimensões, vãos, alvenarias, pilares, vigas, lajes e demais elementos — servindo como entrada para a geração dos documentos. |
| **RF03** | **Geração de Memorial de Cálculo:** O sistema deve processar os dados de entrada e gerar automaticamente o memorial de cálculo estruturado por disciplina (civil, elétrica e hidráulica), com os quantitativos calculados por ambiente. |
| **RF04** | **Análise de Conformidade NBR:** O sistema deve analisar o projeto contra as normas NBR cadastradas (ex.: NBR 5410, NBR 5419, NR-10, NBR 6123, NBR 9050) e verificar automaticamente o atendimento de cada critério. |
| **RF05** | **Relatório de Conformidade:** O sistema deve emitir um relatório técnico por projeto, apresentando o status de cada critério verificado — Conforme ✅, Não Conforme ❌ ou Inconclusivo ⚠️ — com justificativa e recomendação de correção para os itens reprovados. |
| **RF06** | **Geração de Especificações Técnicas:** O sistema deve gerar automaticamente as seções fixas e padronizadas das especificações técnicas (serviços preliminares, movimentos de solo, sistemas estruturais etc.), utilizando IA para preenchimento do conteúdo textual padrão. |
| **RF07** | **Gestão de Normas:** O sistema deve permitir o cadastro, edição e exclusão das normas NBR utilizadas na análise de conformidade, bem como a configuração dos critérios e layers associados a cada norma. |
| **RF08** | **Gestão de Projetos:** O sistema deve oferecer operações completas de criação, leitura, atualização e exclusão (CRUD) de projetos, vinculando cada um a um cliente, localização, disciplinas envolvidas e engenheiro responsável. |
| **RF09** | **Controle de Acesso:** O sistema deve implementar controle de acesso com no mínimo dois níveis de usuário — Administrador (acesso total a configurações, projetos e normas) e Engenheiro/Técnico (acesso restrito aos projetos sob sua responsabilidade). |
| **RF10** | **Interface por Linguagem Natural:** O sistema deve interpretar comandos em linguagem natural enviados pelo usuário e convertê-los em chamadas de funções internas, sem uso de API externa, utilizando agente de IA local. |


## ▫️Requisitos Não Funcionais

| Requisito | Descrição |
|---|---|
| **RNF01** | **Usabilidade:** A interface deve priorizar clareza e objetividade no fluxo de geração de documentos, minimizando o número de etapas necessárias para o engenheiro produzir o memorial, relatório e especificação técnica de um projeto. |
| **RNF02** | **Privacidade de Dados:** Dados de projetos, clientes e documentações técnicas não devem ser transmitidos a serviços externos. O processamento de IA deve ocorrer localmente ou em infraestrutura controlada pela organização. |
| **RNF03** | **Uso de Agentes de IA:** O sistema deve utilizar agentes de IA para automação do preenchimento de documentos e análise de conformidade, com orquestração de chamadas de funções gerenciada internamente, sem dependência de API externa. |
| **RNF04** | **Banco de Dados Relacional:** O sistema deve utilizar banco de dados relacional com modelo estruturado conforme o diagrama entidade-relacionamento (MER), normalizado até a Terceira Forma Normal (3FN), garantindo integridade e eficiência no armazenamento dos dados. |
| **RNF05** | **Documentação do Modelo de Dados:** A modelagem de dados deve ser documentada e validada antes do início de cada sprint, incluindo modelos conceitual, lógico, físico e dicionário de dados (tabelas, campos, tipos, restrições, chaves e relacionamentos). |
| **RNF06** | **Stack Tecnológica:** O backend pode ser implementado em qualquer tecnologia. O frontend deve ser uma Single Page Application (SPA) construída com React, seguindo o padrão arquitetural MVC (Observer + Strategy + Composite). |
| **RNF07** | **Padrões de Projeto:** A aplicação deve implementar o padrão MVC obrigatoriamente e ao menos um padrão adicional de estrutura similar — State, Adapter ou Bridge. |
| **RNF08** | **Documentação de Rotas:** Todas as rotas da API devem ser documentadas com descrição do endpoint, método HTTP, parâmetros aceitos, corpo da requisição e exemplos de resposta, preferencialmente em formato OpenAPI/Swagger. |
| **RNF09** | **Conformidade com Normas Técnicas:** Os documentos gerados devem estar aderentes às normas da ABNT aplicáveis e à documentação interna do Exército Brasileiro, conforme diretrizes do parceiro acadêmico. |
| **RNF10** | **Manual de Instalação:** O repositório deve conter manual de instalação detalhado, descrevendo pré-requisitos, dependências e passos para configuração do ambiente de desenvolvimento e produção. |
| **RNF11** | **Manual do Usuário:** O sistema deve disponibilizar manual do usuário explicando o fluxo completo de uso — do cadastro do projeto até a exportação dos documentos gerados. |

