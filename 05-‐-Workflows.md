## 5.1 - O que são Workflows

Workflows são automações configuradas no GitHub Actions para realizar uma série de tarefas ou operações em um repositório, como compilar, testar, revisar e até mesmo implantar o código. Utilizando arquivos YAML, eles permitem definir uma sequência de ações executadas automaticamente em resposta a eventos específicos, como o envio de código (*push*), a criação de um pull request, ou uma ação programada. Com workflows, é possível construir pipelines de CI/CD (*Continuous Integration/Continuous Delivery*), garantindo a consistência e a qualidade das entregas.

## 5.2 - Nossos workflows e suas configurações

Em nosso projeto, configuramos alguns workflows personalizados para atender às nossas necessidades. Os principais são:

- **Workflow de Integração Contínua**:
  - **Objetivo**: Garantir que o código seja testado sempre que um novo commit for adicionado ao repositório principal.
  - **Configuração**: É ativado em eventos de push e pull requests, e executa testes automatizados em diferentes ambientes.

- **Workflow de Deploy Contínuo**:
  - **Objetivo**: Facilitar o processo de deploy para o ambiente de produção ou staging.
  - **Configuração**: É acionado manualmente ou em determinados eventos, como o merge em uma branch específica (ex.: `main`), e executa uma série de ações de construção e implantação.

## 5.3 - Justificativas para usá-los

Usamos esses workflows para:

1. **Automatizar tarefas repetitivas**: tarefas que ocorrem com frequência (como testes e deploys) são automatizadas, economizando tempo e reduzindo a possibilidade de erro humano.
2. **Assegurar a qualidade do código**: os workflows de testes ajudam a identificar problemas rapidamente, garantindo que apenas código funcional seja adicionado ao repositório principal.
3. **Reduzir o tempo de entrega**: com automação de deploy, conseguimos reduzir o tempo entre desenvolvimento e lançamento, facilitando atualizações rápidas e frequentes.
4. **Facilitar a colaboração em equipe**: os workflows oferecem uma estrutura padronizada, permitindo que todos os membros da equipe trabalhem de maneira integrada e com menos fricções.
