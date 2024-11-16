# US01: Cadastrar os Parâmetros

### DOR

- Especificações dos campos (id, nome, fator, offset, unidade, etc.) estão detalhadas.
- O design da interface foi aprovado e pode ser encontrado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).
- Documentação de integração com o backend está disponível no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).

### Critérios de Aceitação

- [ ] Deve ser possível cadastrar parâmetros com campos obrigatórios: id, nome, fator, nome_json, descricao, categoria_id, criado e alterado.
- [ ] A interface deve exibir mensagens de validação para campos obrigatórios não preenchidos.
- [ ] Os parâmetros cadastrados devem ser exibidos imediatamente em uma tabela para consulta.
- [ ] Deve ser possível editar e excluir parâmetros já cadastrados.
- [ ] Deve haver tratamento de erros.

### DOD

- Interface de cadastro funcional e responsiva.
- Dados validados e enviados corretamente para o backend.
- Testes unitários garantem a funcionalidade.
- O cadastro aparece corretamente na listagem de parâmetros.
- Documentação do código foi atualizada.
- Testes de aceitação realizados com sucesso.

---

# US02: Acessar os Parâmetros

### DOR

- API para listagem de parâmetros está disponível no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da tela de listagem aprovado, disponível no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).
- Casos de uso e critérios de aceitação definidos.

### Critérios de Aceitação

- [ ] A interface deve listar todos os parâmetros cadastrados, com detalhes como nome, unidade e fator.
- [ ] Os parâmetros listados devem ser organizados em ordem alfabética ou por outra métrica definida.
- [ ] Deve haver um mecanismo de busca ou filtragem para facilitar a localização de parâmetros específicos.

### DOD

- Tela lista os parâmetros corretamente.
- Dados são carregados de forma dinâmica do backend.
- Testes unitários cobrem carregamento e exibição.
- Implementado feedback para erros de carregamento.
- Testes de aceitação confirmam a funcionalidade.

---

# US03: Alterar os Parâmetros

### DOR

- Campos que podem ser alterados foram especificados.
- API de atualização no backend foi documentada no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de edição aprovado, disponível no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Os parâmetros existentes devem ser editáveis diretamente pela interface de gerenciamento.
- [ ] Após a alteração, os dados atualizados devem ser refletidos imediatamente na listagem.

### DOD

- Alterações podem ser feitas e salvas com sucesso.
- Testes unitários garantem validações e funcionamento correto.
- Logs de alterações são registrados no sistema.
- Testes de aceitação validados com diferentes cenários.

---

# US05: Cadastrar as Estações

### DOR

- Campos de entrada para o cadastro foram especificados (nome, localização, etc.).
- API do backend pronta para receber os dados, está documentada no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de cadastro aprovado, disponível no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Para cadastrar estações, os campos obrigatórios devem estar preenchidos: id, nome, endereço, status.
- [ ] Estações recém-cadastradas devem ser exibidas na lista na interface.
- [ ] Deve haver validação para evitar duplicação de estações.

### DOD

- Estação cadastrada é exibida corretamente na listagem.
- Validações aplicadas e testadas com sucesso.
- Testes unitários para validações e interações de interface implementados.
- Testes de aceitação realizados.

---

# US06: Acessar as Estações

### DOR

- API de listagem de estações disponível no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).

### Critérios de Aceitação

- [ ] Todas as estações cadastradas devem ser listadas na interface com informações detalhadas, como localização, ativo, nome, id e parâmetros.
- [ ] Deve haver opções de busca e filtros para encontrar estações por nome, localização, id ou status.

### DOD

- Listagem de estações funcional e responsiva.
- Feedback implementado para casos de erro.
- Testes unitários cobrem carregamento de dados e exibição.
- Testes de aceitação validaram o acesso às estações.

---

# US07: Alterar as Estações

### DOR

- API para atualização no backend está documentada no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de alteração de estações aprovado, disponível no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Deve ser possível editar todas as informações da estação, exceto o id.
- [ ] As alterações devem ser imediatamente refletidas no sistema após a confirmação.

### DOD

- Alterações são persistidas e refletidas na listagem.
- Testes unitários e integração garantem o funcionamento.
- Documentação atualizada para o recurso.

---

# US09: Cadastrar os Usuários

### DOR

- Campos necessários para cadastro (nome, email e senha) foram definidos.
- API para criação de usuários documentada e funcional no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de cadastro aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Campos obrigatórios: nome, email, senha.
- [ ] Validação para garantir que o email não seja duplicado no sistema.
- [ ] Email deve ter a estrutura válida.

### DOD

- Usuário pode ser cadastrado e listado na aplicação.
- Validações de campos obrigatórios e senha implementadas.
- Testes unitários cobrem o fluxo de cadastro.
- Erros de cadastro são tratados e exibidos ao usuário.
- Testes de aceitação realizados.


# US10: Acessar os Usuários

### DOR

- API para listagem de usuários está documentada e funcional no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- O design da interface de listagem foi aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).
- Casos de uso e critérios de aceitação foram definidos.

### Critérios de Aceitação

- [ ] Todos os usuários cadastrados devem ser listados com informações como nome, email e data de criação.
- [ ] Deve ser possível filtrar ou buscar usuários pelo nome ou email.
- [ ] A listagem deve ser paginada para facilitar a navegação.

### DOD

- Listagem de usuários funcional e paginada.
- Busca e filtros implementados corretamente.
- Feedback de erro implementado em caso de falha ao carregar os dados.
- Testes unitários cobrem listagem, busca e filtros.
- Testes de aceitação realizados com sucesso.

---

# US11: Alterar os Usuários

### DOR

- API para atualização de usuários documentada e funcional no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de edição aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Deve ser possível editar os dados de um usuário, exceto o ID.
- [ ] Validações devem ser aplicadas, como email duplicado ou formato inválido.
- [ ] As alterações devem ser refletidas imediatamente na interface.

### DOD

- Alterações realizadas com sucesso e refletidas na listagem.
- Validações de dados testadas e funcionando corretamente.
- Testes unitários cobrem o fluxo de edição.
- Logs de alterações registrados no sistema.
- Testes de aceitação validados.

---

# US13: Cadastrar os Alertas

### DOR

- Campos necessários para o cadastro de alertas foram definidos (nome, tipo, descrição, prioridade, etc.).
- API para criação de alertas documentada no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Campos obrigatórios para cadastro: nome, tipo, prioridade e descrição.
- [ ] Deve ser possível associar alertas a estações ou usuários.
- [ ] Mensagens de validação devem ser exibidas para campos obrigatórios não preenchidos.

### DOD

- Alertas cadastrados aparecem corretamente na listagem.
- Validações de dados implementadas e funcionando.
- Testes unitários garantem o funcionamento do fluxo de cadastro.
- Logs de criação registrados no sistema.
- Testes de aceitação realizados.

---

# US14: Acessar os Alertas

### DOR

- API para listagem de alertas documentada e funcional no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de listagem de alertas aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Todos os alertas cadastrados devem ser listados com detalhes como nome, tipo, prioridade e status.
- [ ] Deve haver um sistema de busca e filtros para encontrar alertas por tipo, prioridade ou estação associada.
- [ ] Os alertas devem ser paginados para facilitar a navegação.

### DOD

- Listagem de alertas funcional e paginada.
- Busca e filtros implementados corretamente.
- Feedback de erro implementado em caso de falha no carregamento.
- Testes unitários cobrem listagem, busca e filtros.
- Testes de aceitação realizados com sucesso.

---

# US15: Alterar os Alertas

### DOR

- API para atualização de alertas está documentada e funcional no [Swagger](https://github.com/Grupo-Syntax-Squad/Tupan-Back/blob/main/README.md).
- Design da interface de edição foi aprovado no [Figma](https://www.figma.com/design/0tlgEH50XZarWP85QCDQiK/API-4-SEMESTRE?t=R25Qi2uo79yK7pZA-1).

### Critérios de Aceitação

- [ ] Deve ser possível editar todos os dados de um alerta, exceto seu ID.
- [ ] Validações devem garantir a consistência das alterações (e.g., status válido).
- [ ] As alterações devem ser refletidas imediatamente na listagem.

### DOD

- Alterações realizadas com sucesso e refletidas na interface.
- Validações testadas e funcionando corretamente.
- Testes unitários cobrem o fluxo de edição de alertas.
- Logs de alterações registrados no sistema.
- Testes de aceitação validados.


# US18: Receber os Dados das Estações

### DOR

- API ou serviço de integração para recebimento de dados das estações funcional.
- Critérios de aceitação definidos para a visualização dos dados.

### DOD

- Dados das estações são recebidos corretamente no sistema.
- Mensagens de erro implementadas para problemas na integração.
- Testes unitários cobrem a integração com o backend.
- Testes de aceitação validaram o recebimento de dados em diferentes cenários.

### Critérios de Aceitação:

- [ ] O sistema deve ser capaz de receber todos os dados das estações automaticamente a cada 15 minutos.
- [ ] Deve haver validação para garantir que os dados recebidos sejam consistentes com os parâmetros configurados.
- [ ] Dados inválidos devem ser rejeitados.
- [ ] Caso nenhum dado chegue no momento esperado, devemos disparar uma log para que o adm seja reportado sobre isso, a fim de garantir a integridade dos dados.  

---

# US19: Tratando dos Dados Recebidos

### DOR

- Regras de processamento dos dados documentadas.
- Critérios de aceitação claros para as transformações.

### DOD

- Dados recebidos são tratados e armazenados corretamente.
- Logs de erros implementados para problemas de processamento.
- Testes unitários validam a lógica de transformação dos dados.
- Testes de aceitação realizados com diferentes cenários de entrada.

### Critérios de Aceitação:

- [ ] Dados recebidos devem ser processados para remover inconsistências e estruturar a informação.
- [ ] Os dados tratados devem estar disponíveis para visualização e análise.
- [ ] Todos os dados devem passar por validação para garantir que os mesmos vieram com a unidade de medida correta.
- [ ] Todos os dados devem realizar a verificação se é necessário utilizar algum fator de conversão ou offset. 

---

# US23: Receber os Dados Automatizados

### DOR

- Os dados dos sensores devem ser recebidos pelo consumer e devem ser enviados para o backend através do broker mqtt (mosquito) para que o banco de dados Redis.
- Critérios de aceitação definidos.

### DOD

- Dados são recebidos automaticamente e exibidos corretamente no sistema.
- Logs registrados para monitoramento do fluxo automatizado.
- Testes unitários cobrem o processamento automatizado dos dados.
- Testes de aceitação realizados com sucesso.

### Critérios de Aceitação:

- [ ] O sistema deve ser capaz de se conectar automaticamente aos sensores das estações para receber dados.
- [ ] Logs detalhados devem ser gerados para cada transação automatizada.
- [ ] Caso haja falhas na comunicação, o sistema deve reintentar em intervalos definidos.

---

# US24: Receber os Alertas

### DOR

- API de integração para envio de alertas configurada e documentada.
- Regras de alerta e notificações configuradas.
- Critérios de aceitação definidos para o comportamento das notificações.

### DOD

- Alertas são recebidos corretamente pelos usuários na interface.
- Notificações são exibidas no momento adequado e de forma clara.
- Logs de recebimento de alertas implementados.
- Testes unitários garantem que as notificações aparecem nas condições corretas.
- Testes de aceitação validados com diferentes cenários de alertas.

---

# US17: Login no Sistema

### DOR

- Endpoint de autenticação funcional e documentado.
- Interface de login aprovada.
- Critérios de aceitação definidos para autenticação com sucesso e erros.

### DOD

- Login funcional com validação de e-mail e senha.
- Mensagens de erro exibidas para credenciais inválidas ou problemas na autenticação.
- Sessão gerenciada corretamente após login.
- Testes unitários cobrem os fluxos de sucesso e falha.
- Testes de aceitação realizados para diferentes casos.

---

# US20: Visualizar os Dashboards

### DOR

- Requisitos para exibição de dados meteorológicos no dashboard definidos.
- API para fornecimento de dados configurada e funcional.
- Interface de dashboard aprovada.

### DOD

- Dashboard exibe corretamente os dados recebidos das estações.
- Gráficos e tabelas atualizam conforme os novos dados chegam.
- Mensagens de erro exibidas para problemas no carregamento de dados.
- Testes unitários cobrem a renderização dos dados no dashboard.
- Testes de aceitação realizados com foco na experiência do usuário.

---

# US21: Geração de Relatórios

### DOR

- Formato e conteúdo dos relatórios definidos.
- API para geração e download de relatórios documentada e funcional.
- Critérios de aceitação claros para relatórios corretos e acessíveis.

### DOD

- Relatórios podem ser gerados para diferentes períodos e parâmetros.
- Arquivos gerados em formato adequado (e.g., PDF ou CSV).
- Testes unitários validam a lógica de geração de relatórios.
- Testes de aceitação garantem que os relatórios atendem aos requisitos.

---

# US26: Deploy Automático

### DOR

- Ferramenta de CI/CD configurada (e.g., Jenkins, GitHub Actions).
- Scripts de build e deploy configurados e testados previamente.
- Checklist de validação de versões implementado.

### DOD

- Sistema realiza deploy automaticamente em ambiente de homologação e produção.
- Logs e notificações de status de deploy implementados.
- Testes unitários e de integração executados automaticamente antes do deploy.
- Testes de aceitação realizados após o deploy em homologação.

---

# US22: Fácil Navegação

### DOR

- Fluxo de navegação entre páginas definido e aprovado.
- Interface do sistema validada com base em boas práticas de UX/UI.
- Critérios de aceitação claros para usabilidade.

### Critérios de Aceitação

- [ ] Menus e navegação funcionam de forma intuitiva e fluida.
- [ ] Mensagens de erro e feedbacks de navegação são claros.

### DOD

- Menus de navegação testados e funcionando corretamente.
- Feedback de navegação claro e fácil de entender.
- Testes de usabilidade realizados com feedback positivo dos usuários.
- Testes unitários garantem a funcionalidade dos menus.


# US04: Deletar os Parâmetros

### DOR

API para exclusão de parâmetros funcional e documentada.
Critérios de exclusão definidos (e.g., parâmetros não vinculados a dados históricos).

### DOD

Parâmetros são excluídos corretamente e removidos da listagem.
Mensagens de confirmação e erro implementadas.
Testes unitários validam a exclusão de parâmetros.
Testes de aceitação realizados para garantir que as exclusões são refletidas no sistema.

---

# US08: Deletar as Estações

### DOR

API para exclusão de estações configurada e funcional.
Regras de exclusão definidas (e.g., estações desativadas).
Critérios de aceitação aprovados.

### DOD

Estações são removidas corretamente da listagem.
Mensagens de confirmação e erro exibidas ao usuário.
Testes unitários validam a lógica de exclusão.
Testes de aceitação realizados com diferentes cenários.

---

# US12: Deletar os Usuários

### DOR

Endpoint de exclusão de usuários funcional e documentado.
Regras para exclusão de usuários definidas.
Critérios de aceitação claros.

### DOD

Usuários são excluídos corretamente do sistema.
Logs de exclusão de usuários registrados.
Testes unitários validam o fluxo de exclusão.
Testes de aceitação realizados com sucesso.

---

# US16: Deletar os Alertas

### DOR

API para exclusão de alertas funcional e documentada.
Critérios para exclusão de alertas definidos.

### DOD

Alertas são excluídos corretamente e removidos da listagem.
Mensagens de confirmação exibidas antes da exclusão.
Testes unitários garantem a funcionalidade de exclusão.
Testes de aceitação validados com diferentes cenários de exclusão.

---

# US22: Informações

### DOR

Estrutura de informações definida e aprovada (e.g., tutorial, funcionalidades).
Critérios de aceitação aprovados para exibição das informações.

### DOD

Página de informações acessível e responsiva.
Dados apresentados de forma clara e organizada.
Testes unitários cobrem a renderização das informações.
Testes de aceitação garantem a clareza e a acessibilidade das informações.

---

# US18: Receber os Dados das Estações

### DOR

API para integração com sensores das estações configurada e documentada.
Definição clara dos tipos de dados que serão recebidos (e.g., temperatura, umidade).
Critérios de aceitação para recepção de dados definidos.

### DOD

Dados das estações são recebidos corretamente e armazenados no sistema.
Logs de recepção de dados implementados para auditoria.
Testes unitários validam a integração com os sensores.
Testes de aceitação realizados para confirmar a correta recepção de dados em diferentes cenários.

---

# US19: Tratamento dos Dados Recebidos

### DOR

Algoritmos de tratamento e validação de dados definidos e documentados.
Requisitos claros para limpeza e estruturação dos dados.
Critérios de aceitação definidos para os dados processados.

### DOD

Dados recebidos são tratados, validados e estruturados adequadamente no sistema.
Dados inconsistentes são identificados e descartados com mensagens de erro.
Testes unitários verificam a lógica de tratamento de dados.
Testes de aceitação garantem que os dados tratados estão prontos para uso no sistema.

---

# US23: Receber os Dados Automatizados

### DOR

Endpoint configurado para integração automatizada com sensores.
Cronogramas de envio e recebimento de dados definidos.
Critérios de aceitação claros para automação de processos.

### DOD

Dados das estações são recebidos automaticamente em intervalos regulares.
Logs de recebimento de dados automatizados implementados.
Testes unitários garantem a automação funcional.
Testes de aceitação realizados para validar diferentes cenários de automação.
