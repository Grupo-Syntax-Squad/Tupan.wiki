# Documentação de Testes

## 7.1 - Como escrever um bom teste

Um bom teste deve abranger todas as possibilidades de falha e acerto do trecho testado, considerando as condições e restrições descritas na tarefa. Seu objetivo principal é garantir a assertividade do comportamento esperado e verificar o cumprimento das restrições definidas.

### Princípios gerais:
- O **teste unitário** deve focar na menor unidade de código possível, geralmente um único método.
- O **teste de integração** deve verificar a interação entre diferentes partes do sistema, como módulos, APIs ou serviços, garantindo que funcionem corretamente em conjunto.

### Para o backend:
- Os testes devem cobrir cada método e fluxo envolvido no desenvolvimento da tarefa.
- Devem validar interações entre serviços internos e externos (como APIs ou bancos de dados).
- Os testes devem ser armazenados na pasta `tests` dentro da pasta do app relacionado à atividade.

### Para o frontend:
- Os testes devem cobrir todos os módulos que contenham lógica, como componentes, hooks e estados gerenciados.
- Devem validar interações com o backend e o comportamento em diferentes cenários de UI/UX.
- Os testes devem ser armazenados na pasta `tests` dentro de uma subpasta específica para o módulo relacionado.

---

## 7.2 - Quem cria, executa e gerencia os testes?

Os testes são criados assim que a tarefa atinge os critérios de aceitação (DoD - Definition of Done). A cobertura de testes serve para:
1. Garantir que as funcionalidades desenvolvidas atendam ao esperado.
2. Assegurar que funcionalidades anteriores não sejam afetadas negativamente.

### Papel dos integrantes:
- **Criação dos testes**: A equipe de desenvolvimento e a equipe de QA (Quality Assurance) elaboram os testes unitários, de integração e validadores.
- **Execução dos testes**: Assim que qualquer branch receber um *push*, os testes devem ser automaticamente executados pelo pipeline CI/CD.

### Decisões baseadas nos resultados:
- **Sucesso nos testes**: Permite o merge do código na branch principal.
- **Falhas nos testes**: A equipe de desenvolvimento é responsável por corrigir os erros identificados antes do próximo merge.

---

# Documentação de Testes de Integração

## 7.3 - Testes de Integração

Os testes de integração são projetados para verificar o comportamento entre diferentes partes do sistema, garantindo que front-end e back-end funcionem corretamente de forma integrada ou individualmente. A seguir, detalham-se os tópicos principais:

### 7.3.1 - Responsabilidades
- **Criação e execução**: O testador (profissional responsável por testes) deve criar e executar os testes de integração, assegurando que cobrem todas as interações relevantes do sistema.  
- **Correção de falhas**:  
  - Deve ser designado um responsável específico para corrigir falhas nos testes de integração, sendo um para o front-end e outro para o back-end.  
  - O prazo para correção varia conforme a complexidade da funcionalidade envolvida, devendo ser negociado entre o time de desenvolvimento e QA.  

---

### 7.3.2 - Execução e Armazenamento
- **Execução automática**:  
  - Os testes de integração devem ser executados automaticamente em eventos como *push* ou *merge request*.  
  - A ferramenta utilizada para executar os gatilhos de testes é o **GitHub Actions**.  

- **Armazenamento estruturado**:  
  - **Backend**: Os testes devem ser armazenados na pasta `tests` do respectivo app, mantendo uma estrutura consistente.  
  - **Frontend**: Os testes devem ser organizados dentro da pasta `tests`, em subpastas específicas para cada módulo.  

---

### 7.3.3 - Cobertura Esperada
Embora opcional, pode ser útil manter este tópico para assegurar consistência e rastreabilidade nos testes de integração. Caso necessário, sugere-se incluir:  
- **Interações críticas**: Validar interações entre APIs, banco de dados e fluxos de usuário essenciais.  
- **Conformidade com restrições**: Garantir que permissões, regras de negócio e restrições sejam respeitadas em todas as interações.  

*Dica*: Mantenha este tópico caso deseje registrar diretrizes mínimas de cobertura ou se o time enfrentar dificuldades frequentes relacionadas à abrangência dos testes.  

---

### 7.3.4 - Erros e Resolução
**Fluxo sugerido para resolução de erros em testes de integração**:
1. **Detecção de falhas**:  
   - Durante a execução automática, falhas nos testes devem ser reportadas automaticamente, utilizando ferramentas como GitHub Actions, com logs detalhados dos erros.  

2. **Relato do problema**:  
   - Criar uma *issue* no repositório correspondente, descrevendo o problema encontrado, incluindo logs e passos para reprodução.  
   - Categorizar o problema (Ex.: falha em endpoint, erro na interação com API, validação de UI).  

3. **Priorizar correção**:  
   - O responsável pelo front-end ou back-end analisa a *issue* e define a prioridade com base na criticidade e impacto da falha.  

4. **Correção e reexecução**:  
   - Após corrigir o problema, os testes são reexecutados automaticamente para validar a solução.  
   - Garantir que novos testes sejam adicionados, se necessário, para cobrir o cenário que ocasionou a falha.

---

# Definition of Done (DoD) para Criação de Testes de Integração

## Pré-requisitos para a criação dos testes

1. **Documentação Completa**:
   - Os critérios de aceitação devem estar documentados e detalhados na task.  
   - Os endpoints, contratos de API (*request/response*) e fluxos do sistema devem estar definidos.  
   - O esquema do banco de dados, se relevante, deve ser compartilhado.  

2. **Disponibilidade do Ambiente**:
   - Um ambiente de *staging* funcional deve estar configurado, contendo o front-end e o back-end integrados.  
   - A base de dados do ambiente deve estar preenchida com dados de teste consistentes e relevantes.  
   - A infraestrutura para execução de testes (ex.: CI/CD, GitHub Actions) deve estar operacional.  

3. **Funcionalidades Desenvolvidas**:
   - As funcionalidades envolvidas na tarefa devem estar implementadas e ter passado pelos testes unitários.  
   - Todas as dependências externas (APIs de terceiros, serviços internos) devem estar simuladas ou disponíveis.  

4. **Alinhamento com o Testador**:
   - O testador deve participar do refinamento da tarefa ou de reuniões relacionadas, garantindo que compreenda os fluxos e restrições necessários.  

---

## Quando o testador pode iniciar os testes de integração

1. **Disponibilidade de Mocks ou Simuladores**:
   - Caso as funcionalidades não estejam prontas, o testador pode começar a desenvolver os testes com base em mocks (ex.: Postman, JSON Server) ou simuladores fornecidos pelos desenvolvedores.  

2. **Fluxo Documentado**:
   - O desenvolvedor deve fornecer diagramas ou uma explicação detalhada do fluxo esperado, incluindo interações entre front-end e back-end.  

3. **Entrega de Contratos**:
   - Para APIs, os contratos devem estar definidos em ferramentas como Swagger, Postman ou GraphQL Playground.  

4. **Checklist do Testador**:
   - O testador deve verificar que possui os seguintes insumos:
     - Acesso ao repositório de código e permissões para criar testes.  
     - Ferramentas de teste configuradas (ex.: Cypress, Jest, etc.).  
     - Scripts para inicialização de ambientes locais, se necessário.  

---

Este DoD garante que o testador tenha os recursos necessários para começar a criação dos testes de integração, mesmo que as funcionalidades ainda estejam em fase de desenvolvimento. Isso reduz gargalos e aumenta a produtividade do time.


