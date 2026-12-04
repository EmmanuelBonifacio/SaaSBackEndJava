# BackEnd do SaaSPlatforme

- É um sistema para gerenciar clientes, módulos, tarefas, funcionários e finanças de um SaaS.

# Usuarrios do Sistema

- Administrador
- Vendedor

# Problemas Identificados

# Requisitos Funcionais

      Gestão de Clientes

-RF01 Cadastrar cliente.
-RF02 Editar cliente.
-RF03 Excluir cliente.
-RF04 Consultar cliente.
-RF05 Gerenciar clientes.

      Gestão de Planos

-RF06 Cadastrar planos.
-RF07 Editar planos.
-RF08 Excluir planos.
-RF09 Associar plano ao cliente.

      Gestão Financeira

-RF10 Registrar pagamentos.
-RF11 Consultar pagamentos.
-RF12 Controlar inadimplência.
-RF13 Emitir relatórios financeiros.

      Gestão de Funcionários

-RF14 Cadastrar funcionários.
-RF15 Editar funcionários.
-RF16 Excluir funcionários.

      Gestão de Tarefas

-RF17 Cadastrar tarefas.
-RF18 Atribuir tarefas aos funcionários.
-RF19 Alterar status das tarefas.
-RF20 Consultar tarefas.

      Relatórios

-RF21 Emitir relatórios gerenciais.
-RF22 Emitir relatórios de clientes.
-RF23 Emitir relatórios financeiros.

# Requisitos Nao Funcional

-RNF01 O sistema deve possuir autenticação de usuários.
-RNF02 O sistema deve ser responsivo para dispositivos móveis e desktop.
-RNF03 O tempo médio de resposta deve ser inferior a 2 segundos.
-RNF04 Os dados devem possuir backup automático periódico.
-RNF05 O sistema deve possuir controle de acesso baseado em perfis.
-RNF06 As senhas devem ser armazenadas de forma criptografada.
-RNF07 O sistema deve estar disponível 99,5% do tempo.

# Regras de Negocios

-RN01 Cada Cliente Deve Possuir Um CPF ou CNPJ Unico.
-RN02 Um CPF ou CNPJ não pode ser cadastrado mais de uma vez.
-RN03 Clientes com pagamentos vencidos terão acesso bloqueado ao sistema após o período de tolerância definido pela empresa.
-RN04 Apenas Administradores Poderam Excluir Clientes.
-RN05 Apenas administradores podem cadastrar ou excluir funcionários
-RN06 Todo pagamento registrado deve estar vinculado a um cliente.
-RN07 Todo cliente deve estar associado a um plano ativo.
-RN08 Uma tarefa deve possuir obrigatoriamente um responsável
