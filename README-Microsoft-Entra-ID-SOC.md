# Laboratório SC-900 — Microsoft Entra ID

## Gerenciamento de Identidades, Grupos, RBAC e Investigação de Logs de Auditoria

**Área:** Cibersegurança  
**Tecnologia:** Microsoft Entra ID  
**Foco:** Identity and Access Management (IAM), controle de acesso, funções administrativas e investigação de eventos.  
**Data de execução:** 16/12/2026

---

## 1. Objetivo do laboratório

Praticar conceitos de gerenciamento de identidades e acessos no Microsoft Entra ID, compreender o funcionamento de grupos de segurança e funções administrativas e investigar eventos nos Logs de Auditoria.

O laboratório também teve como objetivo observar uma atribuição de privilégio administrativo, identificar a função concedida e realizar sua remoção.

## 2. Conceitos estudados

### 2.1 Microsoft Entra ID

Serviço da Microsoft para gerenciamento de identidades e controle de acesso a recursos e aplicações.

Principais funcionalidades:
- Gerenciamento de usuários e grupos.
- Autenticação e controle de acesso.
- Gerenciamento de funções administrativas.
- Aplicação de políticas de segurança.
- Registro de atividades para auditoria.

### 2.2 Usuários

Representam as identidades que acessam os recursos de uma organização.

**Atividade realizada:** criação de um usuário de teste denominado `Usuario Teste SC900`, com preenchimento de propriedades e habilitação da conta.

### 2.3 Grupos de segurança

Permitem organizar usuários e administrar permissões de maneira centralizada.

**Atividades realizadas:**
- Criação do grupo `SOC-Laboratorio`.
- Inclusão do usuário de teste no grupo.
- Verificação da associação do usuário ao grupo.

### 2.4 RBAC — Role-Based Access Control

Modelo de controle de acesso baseado em funções. As permissões são concedidas conforme as responsabilidades atribuídas a cada identidade.

Um princípio fundamental é o **Menor Privilégio (Least Privilege)**: conceder somente as permissões necessárias para a execução de determinada atividade.

### 2.5 Funções administrativas

As funções administrativas permitem executar tarefas específicas no ambiente Microsoft Entra ID.

Durante o laboratório, foi realizada uma atribuição de função administrativa ao usuário de teste. A auditoria identificou o nome:

`Privileged Authentication Administrator`

Essa função permite gerenciar métodos de autenticação de usuários, incluindo cenários envolvendo identidades privilegiadas, conforme as restrições aplicáveis da Microsoft.

**Atenção:** essa foi a função efetivamente registrada no evento de auditoria. Não deve ser confundida com `Authentication Administrator`, que possui escopo diferente.

## 3. Investigação dos Logs de Auditoria

Os Logs de Auditoria registram atividades realizadas no ambiente, permitindo identificar alterações, investigar ações administrativas e acompanhar mudanças relacionadas à segurança.

Durante a prática, foi localizado o evento:

`Add member to role`

**Tradução:** Adicionar membro a uma função.

O evento indicou a inclusão do usuário de teste em uma função administrativa.

### 3.1 Campos analisados

| Campo | Significado |
|---|---|
| Activity | Atividade realizada |
| Status | Resultado da operação |
| Category | Categoria do evento |
| Initiated by | Identidade que iniciou a ação |
| Target | Identidade ou objeto afetado |
| Modified Properties | Propriedades modificadas |
| Date | Data e horário do evento |

### 3.2 Resultado observado

- **Atividade:** Add member to role.
- **Categoria:** RoleManagement.
- **Status:** Success.
- **Alvo:** usuário de teste.
- **Função identificada:** Privileged Authentication Administrator.

O campo `Modified Properties` foi especialmente importante porque permitiu confirmar o nome da função administrativa atribuída.

O status `Success` indica que a operação foi concluída com sucesso. Isso não significa, por si só, que a ação foi autorizada ou que representa uma atividade maliciosa.

## 4. Raciocínio de investigação SOC

Ao identificar uma atribuição inesperada de privilégio administrativo, um analista SOC deve investigar o contexto antes de concluir que houve comprometimento.

Pontos importantes:

1. Quem realizou a atribuição?
2. Qual usuário recebeu a função?
3. Qual função administrativa foi concedida?
4. Quando a alteração aconteceu?
5. A atividade estava autorizada?
6. Existem outros eventos relacionados à identidade envolvida?

Uma atribuição inesperada de privilégio pode representar erro operacional, atividade autorizada ou possível incidente de segurança. A conclusão depende das evidências.

## 5. Remoção da atribuição administrativa

Após analisar o evento, foi realizada a remoção da função administrativa do usuário de teste.

Procedimento executado:

1. Acesso à função administrativa.
2. Abertura da seção de atribuições.
3. Seleção do usuário de teste.
4. Escolha da opção de remoção de atribuição.
5. Confirmação da operação.

**Resultado:** o portal confirmou que a atribuição foi removida com sucesso.

Essa etapa demonstrou a importância de revisar e remover privilégios que não devem permanecer ativos.

## 6. Competências praticadas

- Gerenciamento de identidades no Microsoft Entra ID.
- Criação e administração de usuários.
- Criação e gerenciamento de grupos de segurança.
- Associação de usuários a grupos.
- Compreensão do modelo RBAC.
- Identificação de funções administrativas.
- Aplicação do princípio do menor privilégio.
- Consulta e interpretação de Logs de Auditoria.
- Identificação de eventos de gerenciamento de funções.
- Investigação de alterações de privilégios.
- Remoção de atribuições administrativas.

## 7. Relação com a atuação de um Analista SOC

A atividade se relaciona principalmente com tarefas de monitoramento e investigação de segurança:

- Identificar alterações relevantes em contas e permissões.
- Investigar concessões inesperadas de privilégios.
- Correlacionar usuário, ação, horário e objeto afetado.
- Analisar evidências antes de classificar um evento como incidente.
- Registrar os resultados da investigação.
- Acompanhar a correção de configurações de acesso.

## 8. Conclusão

O laboratório permitiu aplicar conceitos de Identity and Access Management (IAM), RBAC e auditoria de segurança no Microsoft Entra ID.

A prática demonstrou que o gerenciamento de identidades não se limita à criação de usuários. É necessário controlar permissões, acompanhar alterações administrativas e investigar atividades que possam representar riscos ao ambiente.

A análise do evento `Add member to role` mostrou como os Logs de Auditoria podem ajudar um analista SOC a identificar uma elevação de privilégio e verificar a função efetivamente atribuída.

A remoção da atribuição administrativa concluiu a atividade prática de controle de acesso.

---

**Observação sobre o laboratório:** atividade educacional realizada em ambiente Microsoft Entra ID. Os nomes de usuário utilizados são identificações de teste. Dados pessoais, endereços IP e identificadores do diretório foram omitidos desta documentação.

**Tecnologias e conceitos:** Microsoft Entra ID | IAM | RBAC | Security Groups | Administrative Roles | Audit Logs | SOC | Least Privilege.
