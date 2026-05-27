> Este documento define o padrão completo de trabalho com Git, incluindo nomenclatura de branches, padrão de commits, pull requests e fluxo de integração de código.




## 🌱 Estratégia de Branches

O projeto utiliza estratégia de branch com **2 branches principais protegidas**:

| Branch | Descrição |
|--------|-----------|
| `dev` | Branch principal de desenvolvimento → integra as funcionalidades concluídas pelas branches de tarefa. |
| `main` | Branch principal de produção → versão estável e pronta para uso do sistema. |

> ⚠️ **Proteções ativas em `main` e `dev`:**
> - **Push direto proibido** — toda alteração entra exclusivamente via Pull Request aprovado.
> - **Force push bloqueado** — o histórico dessas branches é imutável e não pode ser reescrito em nenhuma circunstância.

---

## 1. Padrão de Nomenclatura de Branches

**Formato:**
```
SPACELINE-[ID]-
```

**Componentes:**

- `SPACELINE`: Prefixo padrão de identificação do projeto.
- `[ID]`: Número identificador único da tarefa no Jira.

**Exemplo:**
```
SPACELINE-001
```

**Criação da branch:**
```bash
# Sempre criar a partir da dev atualizada!
git checkout dev
git pull origin dev
git checkout -b SPACELINE-[ID]
```



## 2. Padrão de Commits

Commits devem ser **frequentes e significativos**. Mensagens claras, no imperativo e em letras minúsculas.

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| `feat` | Adição de uma nova funcionalidade. | `feat(SPACELINE-001): implementa geração do memorial de cálculo` |
| `fix` | Correção de um bug. | `fix(SPACELINE-002): corrige extração de layers do arquivo dxf` |
| `docs` | Atualização de documentação. | `docs(SPACELINE-005): adiciona diagrama do modelo lógico na wiki` |
| `style` | Mudança de formatação, sem afetar o código. | `style(SPACELINE-003): ajusta nomes de variáveis para o padrão camelCase` |
| `refactor` | Refatoração do código, sem alterar funcionalidade. | `refactor(SPACELINE-006): reorganiza estrutura das rotas de projetos` |
| `test` | Adição ou modificação de testes. | `test(SPACELINE-009): adiciona testes unitários para autenticação JWT` |
| `chore` | Atualizações menores sem impacto direto na funcionalidade. | `chore(SPACELINE-004): atualiza dependências do projeto` |

**Exemplos de uso:**
```bash
git commit -m "feat(SPACELINE-001): implementa upload e leitura de arquivos CAD"
git commit -m "fix(SPACELINE-001): corrige análise de conformidade para norma NBR 5410"
git commit -m "test(SPACELINE-001): adiciona testes para geração de especificação técnica"
git commit -m "docs(SPACELINE-001): atualiza documentação das rotas da API"
```



## 3. Pull Request (PR)

### Título da PR
```
SPACELINE-[ID] descrição da implementação
```

**Exemplo:**
```
SPACELINE-001 implementa geração automática do memorial de cálculo
```

### Template de PR

```markdown

## Contexto
Breve explicação sobre o que foi implementado ou corrigido.

## O que foi feito:
Lista objetiva das principais alterações realizadas no código.

## Como testar:
Descreve o passo a passo para validar a implementação.
```

**Exemplo preenchido:**

```markdown

## Contexto
Implementação do pipeline de geração automática dos documentos a partir
do upload da planta CAD — extração dos layers, montagem do prompt e
geração do Excel e Word via Ollama.

## O que foi feito:
- Criado endpoint `POST /api/projetos/{id}/gerar-documentos`.
- Implementada extração de dados dos layers do arquivo .dxf.
- Integrado ChromaDB para recuperação semântica das normas relevantes.
- Adicionada chamada ao Ollama com o contexto montado.
- Geração consolidada do Memorial (Excel) e Especificação Técnica (Word).

## Como testar:
1. Inicie o backend Django e o Ollama localmente.
2. Cadastre ao menos uma norma NBR na aba de normas.
3. Crie um projeto e preencha o levantamento de campo.
4. Faça upload de um arquivo `.dxf` válido.
5. Verifique se os documentos são gerados e disponibilizados para download.
```



## 4. Fluxo Completo de Desenvolvimento

### **1️⃣ Atribuição da tarefa (Sprint Planning)**
As tarefas são distribuídas entre os membros da equipe durante a **Sprint Planning**, no início de cada ciclo de 3 semanas. Após a atribuição, o desenvolvedor altera o status da tarefa no Jira para **Em andamento**.

### **2️⃣ Criação da branch da tarefa**
```bash
git checkout dev
git pull origin dev
git checkout -b SPACELINE-[ID]
```

### **3️⃣ Desenvolvimento da funcionalidade**

O desenvolvedor implementa a funcionalidade, realiza testes locais e commita seguindo o padrão:
```bash
git commit -m "feat(SPACELINE-001): implementa CRUD de projetos"
git commit -m "fix(SPACELINE-002): corrige validação de dados do levantamento de campo"
git commit -m "test(SPACELINE-003): adiciona testes para relatório de conformidade"
```

Envia a branch para o repositório:
```bash
git push origin SPACELINE-[ID]-
```

### **4️⃣ Criação do Pull Request**

O desenvolvedor abre um Pull Request da branch da tarefa para a `dev`, seguindo o template (contexto, o que foi feito, como testar). A tarefa no Jira é alterada para **Em revisão**.

### **5️⃣ Code Review**

Outros dois membros da equipe realizam o code review do Pull Request.

| Resultado | Ação |
|-----------|------|
| ❌ **Reprovado** | Tarefa volta para **Em Andamento**. O autor corrige os problemas apontados e atualiza o PR. |
| ✅ **Aprovado** | O revisor realiza o merge da branch na `dev`. São executados testes adicionais na `dev` após o merge. |



### **6️⃣ Conclusão da tarefa**
 
Após o merge na `dev`, o desenvolvedor altera o status da tarefa no Jira para **Concluído**.
 
### **7️⃣ Merge para main (fim de Sprint)**
 
O merge de `dev` para `main` ocorre **uma única vez ao final de cada Sprint**, após todas as tarefas do ciclo terem sido integradas e validadas na `dev`. Um membro da equipe abre o Pull Request de `dev` → `main`, que representa a versão estável e oficial entregue naquele ciclo.
 
> 💡 **Nota:** O merge na `main` não acontece tarefa a tarefa — ele marca a entrega do incremento completo da Sprint.

### Resumo do Fluxo

```
Sprint Planning → tarefas atribuídas ao time
        ↓
Desenvolvedor cria branch a partir da dev (SPACELINE-[ID]-descricao)
        ↓
Desenvolve, testa e commita
        ↓
Envia branch para o GitHub
        ↓
Abre PR para dev
        ↓
Code review → aprovação ou correção
        ↓
Merge na dev
        ↓
Tarefa marcada como Concluída no Jira
        ↓
        ↓  (repete para cada tarefa da Sprint)
        ↓
[Fim da Sprint — todas as tarefas integradas na dev]
        ↓
PR da dev para main
        ↓
Merge na main → incremento oficial da Sprint entregue
```



## 5. Boas Práticas

### Organização do Git

- **Proibido push direto** na `main` e na `dev` — toda alteração entra exclusivamente via Pull Request.
- **Force push bloqueado** na `main` e na `dev` — o histórico dessas branches não pode ser reescrito.
- Cada tarefa deve ter sua **própria branch**, com o ID da task do Jira no nome.
- Pull Requests devem ser revisados **no mesmo dia útil**.
- Commits com mensagens **claras e padronizadas** (`feat:`, `fix:`, `docs:`, etc.).

### Segurança

- **Proibido versionar** credenciais, chaves de API, tokens ou arquivos `.env`.
- Variáveis sensíveis devem ser configuradas localmente via arquivo `.env` (não commitado) e documentadas no `.env.example`.

### Testes e Validação

- Nenhuma alteração pode **quebrar funcionalidades existentes**.
- Validação obrigatória de **backend (Django) e frontend (React)** antes de abrir o PR, garantindo integração correta.
- Quem causar uma falha na `dev` deve **corrigir imediatamente** para manter a estabilidade do sistema.

