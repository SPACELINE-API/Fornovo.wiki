# 📌 Metodologia Ágil — Scrum

> Documentação da metodologia ágil utilizada pela equipe Spaceline para gerenciamento do desenvolvimento do sistema, organização das entregas incrementais e melhoria contínua do processo de trabalho.


## ℹ️ Sobre a Metodologia

É baseado em **pequenos ciclos de tempo** chamados **Sprint**, onde se trabalha para alcançar objetivos bem definidos.

A Metodologia SCRUM estabelece conjuntos de regras e práticas de gestão para gerenciar projetos complexos, especialmente no desenvolvimento de software.

Ela se baseia em princípios de desenvolvimento **iterativo** e **incremental**, permitindo que equipes entreguem produtos de alta qualidade de maneira eficiente e **adaptável**.

Indicado para desenvolvimentos de software onde os requisitos mudam com certa frequência.


## 🧩 Principais Componentes do Scrum

### ▫️ Papéis

**Product Owner:**
* Entende do negócio;
* Define o objetivo do Sprint;
* Responsável por maximizar o valor do produto e gerenciar o backlog do produto;
* É o principal ponto de contato entre os stakeholders (clientes, usuários finais, etc.) e a equipe;
* Define as prioridades e garante que a equipe esteja trabalhando nas tarefas mais importantes.

**Scrum Master:**
* Atua como um "coach" para a equipe;
* Facilita as cerimônias do SCRUM, como a Reunião Semanal, Sprint Planning, Sprint Review e Retrospective;
* Remove impedimentos e garante que a equipe siga os princípios e práticas do Scrum.

**Equipe de Desenvolvimento:**
* Composta por profissionais que trabalham na criação do produto;
* A equipe é auto-organizada e multifuncional, possuindo todas as habilidades necessárias para entregar incrementos de produto;
* Colabora com o Product Owner para entender as prioridades e trabalhar nos itens mais valiosos do Product Backlog;
* Garante a qualidade do trabalho desenvolvido, com foco em entregar um incremento que possa ser potencialmente liberado ao final de cada Sprint.

---

### ▫️ Artefatos

**Product Backlog:**
* Lista das funcionalidades a serem desenvolvidas durante o projeto completo, sendo bem definida e detalhada no início do trabalho.
* Todas as funcionalidades ou mudanças no projeto são definidas pelo Product Owner.
* Os itens selecionados da lista são entregues no final do Sprint.

**Sprint Backlog:**
* Conjunto de itens do Product Backlog selecionados para a Sprint, junto com um plano para entregar o incremento do produto e atingir a meta da Sprint.

**Incremento:**
* Soma de todos os itens do Product Backlog completados durante uma Sprint e o valor dos incrementos de todas as Sprints anteriores. O incremento deve estar em um estado utilizável e atender à definição de "Pronto" (Definition of Done).

---

### ▫️ Eventos

| Evento| Descrição |
|---|---|
| Sprint | Ciclo fixo de 3 semanas onde um incremento é criado. |
| Sprint Planning | Define o que será feito e como será feito na Sprint. |
| Reunião Semanal | Reunião semanal (~1h) para alinhar o progresso da Sprint. |
| Sprint Review | Apresentação do que foi desenvolvido + coleta de feedback. |
| Sprint Retrospective | Reflexão sobre o processo e definição de melhorias para a próxima Sprint. |
---

## 🛠️ Ferramentas de Gestão

### Atlassian Jira

* **Uso:** Gestão de tarefas, prazos e status.
* **Recursos utilizados:**
** **Quadro Scrum** (To Do, In Progress, Review, Done): organização visual do fluxo de trabalho e acompanhamento de sprints.
** **Backlog:** cadastro e rastreabilidade de tarefas e histórias de usuário.
** **Sprints:** planejamento de entregas e acompanhamento de progresso por iteração.
** **Relatórios:** burndown charts, velocity charts e gráficos de controle de progresso.

### GitHub

* **Uso:** Versionamento de código, documentação e colaboração.
* **Recursos utilizados:**
** **Repositórios Git:** controle de versões e histórico de alterações.
** **Branches e Pull Requests:** gerenciamento de desenvolvimento paralelo e revisão de código antes do merge.
** **Wiki e README:** documentação centralizada do projeto.
** **Colaboração e permissões:** controle de acesso, revisão de código e comentários integrados.

### Discord

* **Uso:** Comunicação da equipe, alinhamento rápido e suporte ao desenvolvimento diário.
* **Recursos utilizados:**
** **Canais organizados por tema:** separação de assuntos como desenvolvimento, backend, frontend, documentação e suporte.
** **Chamadas de voz e compartilhamento de tela:** reuniões rápidas, resolução de problemas.
** **Integração com GitHub:** notificações automáticas de commits, pull requests, merges.
** **Registro de discussões:** histórico de decisões técnicas, alinhamentos e acompanhamento de atividades.

---

## 🔄 Fluxo de Trabalho – Passo a Passo

### 1. Planejamento do Produto (Product Backlog)

* O Product Owner define e prioriza todas as funcionalidades e mudanças do projeto no Backlog do Produto.
* Cada item recebe descrição (user story), critérios de aceitação e prioridade.
* **Ferramenta:** Jira.

### 2. Planejamento da Sprint (Sprint Planning)

* A equipe seleciona os itens do Product Backlog para a Sprint (3 semanas).
* Define-se o que será feito e como será feito.
* Criação do Sprint Backlog com tarefas detalhadas.
* **Ferramenta:** Jira.

### 3. Execução do Sprint – Desenvolvimento

* A Equipe de Desenvolvimento trabalha nas tarefas da Sprint, criando incrementos do produto.
* Cada tarefa passa pelos estágios do Quadro Scrum (To Do → In Progress → Review → Done).
* **Versionamento e colaboração do código:** GitHub (Branches, Pull Requests).

### 4. Reunião Semanal (Weekly Meeting)

* Reunião de ~1 hora para alinhar o progresso da Sprint:
** O que foi feito na semana?
** O que será feito na próxima semana?
** Obstáculos e impedimentos?
* **Ferramenta:** Jira, Discord.

### 5. Revisão da Sprint (Sprint Review)

* Apresentação do que foi desenvolvido para o cliente.
* Coleta de feedback e identificação de ajustes necessários.
* **Ferramenta:** Jira (relatórios e quadro de tarefas concluídas) + GitHub (demonstração do código e merges).

### 6. Retrospectiva da Sprint (Sprint Retrospective)

* Reflexão sobre o processo: o que funcionou, o que melhorar.
* Definição de ações de melhoria para a próxima Sprint.