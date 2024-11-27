# Documentação de Testes

## 7.1 O que são os Testes de Software

Os testes de software consistem em um conjunto de práticas destinadas a verificar, validar e avaliar a qualidade de um sistema ou aplicação. O objetivo principal é identificar defeitos ou inconsistências no software antes de sua entrega ao usuário final, assegurando que ele funcione conforme o esperado.

De modo geral, os testes de software são classificados em três principais categorias:

- **Testes Funcionais**: Verificam se o software atende aos requisitos especificados, validando funcionalidades específicas do sistema.
- **Testes Não Funcionais**: Avaliam aspectos como desempenho, escalabilidade, usabilidade e segurança, que não estão diretamente ligados às funcionalidades, mas são cruciais para a qualidade geral do software.
- **Testes de Manutenção**: Garantem que alterações no sistema, como correções de bugs ou melhorias, não introduzam novos problemas.

Os testes podem ser realizados de forma automatizada, utilizando ferramentas específicas, ou manualmente, dependendo da complexidade e do contexto do projeto. Eles são aplicados em diversas etapas do ciclo de desenvolvimento, incluindo testes unitários (validam partes isoladas do código), testes de integração (verificam interações entre módulos), testes de sistema (analisam o sistema completo) e testes de aceitação (validação final com o cliente).

---

## 7.2 Como e Quais Testes Serão Implementados no Projeto Tupan

O projeto Tupan adotará tanto testes unitários quanto testes de integração. Este documento define padrões para a criação e execução dos testes, incluindo quem será responsável, quando os testes devem ser criados, os recursos necessários, os fluxos e as diretrizes para lidar com falhas, e as responsabilidades pela resolução de problemas.

---

# Diretrizes para Implementação de Testes - Projeto Tupan

## 7.3. Introdução

Este documento estabelece os padrões e diretrizes para o processo de testes no projeto Tupan, abrangendo testes unitários e de integração.

---

## 7.4. Padrões para Criação de Testes

### 7.4.1. Responsabilidade pela Criação
- **Desenvolvedores**: Responsáveis pelos testes unitários das funcionalidades que implementarem.
- **Testadores**: Responsáveis pelos testes de integração, garantindo a validação das interações entre módulos.

### 7.4.2. Momento de Criação
- Os testes devem ser criados logo após a definição dos critérios de aceitação das User Stories, preferencialmente antes da conclusão da funcionalidade (prática de TDD, quando aplicável). Nos casos de testes unitários é importante testar a menor parte testável, o **método**. 

### 7.4.3. Recursos Necessários
- Documentação detalhada dos requisitos.
- Critérios de aceitação bem definidos.
- Ferramentas e ambientes de teste configurados adequadamente.

---

## 7.5. Padrões para Execução de Testes

### 7.5.1. Responsabilidade pela Execução
- **Testes Unitários**: Executados automaticamente por meio de pipelines de integração contínua (GitHub Actions) após um pull request para a branch `develop`.
- **Testes de Integração**: Executados automaticamente por meio de pipelines de integração contínua (GitHub Actions) após um pull request para a branch `main` ou, se necessário, de forma manual pelos testadores.

A pipeline que executa os testes unitários está configurada no arquivo `.github/workflows/unit_test.yaml` em todos os repositórios do projeto Tupan.

A pipeline que executa os testes de integração está configurada no arquivo `.github/workflows/inter_test.yaml` em todos os repositórios do projeto Tupan.

### 7.5.2. Comportamento em Caso de Erros
- **Erros detectados**:
  - Logs detalhados serão gerados para facilitar a análise.
  - Testadores notificarão as equipes responsáveis pelos erros identificados nos testes de integração.

---

## 7.6. Fluxos e Diretrizes do Processo de Testes

### 7.6.1. Gerenciamento de Falhas

- **Responsabilidades**:
  - **Testes Unitários**: O desenvolvedor responsável pela funcionalidade corrigirá os problemas.
  - **Testes de Integração**: Testadores fará a análise dos erros ocorridos e notificará o devido responsável pelo frontend ou backend, dependendo da origem do erro.

### 7.6.2. Correção de Erros nos Testes de Integração

A responsabilidade pela correção de erros identificados nos testes de integração será atribuída a um único responsável em cada área (frontend e backend), que será notificado pelos testadores sempre que um erro for detectado.

### 7.6.3. Acompanhamento e Correções
- Falhas devem ser documentadas como issues no GitHub para rastreamento e priorização.
- **Detalhes da Issue**:
  - Critérios de aceitação da tarefa em que o teste falhou.
  - Logs de execução do teste para facilitar a análise.

Após as correções, os testes devem ser reexecutados para garantir que o problema foi resolvido sem introduzir novos erros.

---

## 7.7. Ambiente de Teste - Projeto Tupan

### 7.7.1. Configuração Geral do Ambiente
Os testes serão organizados com uma estrutura clara e ferramentas específicas para o backend e frontend.

---

### 7.7.2. Backend

#### 7.7.2.1. Biblioteca Utilizada
- **Pytest**: Framework para criação e execução dos testes.

#### 7.7.2.2. Estrutura de Diretórios
Os testes de cada app serão armazenados em uma pasta dedicada, dentro do respectivo diretório do app.

##### Exemplo de Estrutura:
```
/src
    /tupan
        /usuarios
            __init__.py
            admin.py
            views.py
            urls.py
            serializers.py
            /tests
                test_views.py
                test_urls.py
```

---

### 7.7.3. Frontend

#### 7.7.3.1. Biblioteca Utilizada
- **Jest**: Framework para criação e execução dos testes.

#### 7.7.3.2. Estrutura de Diretórios
Os testes serão organizados em uma pasta dedicada dentro de `src`, com subpastas para escopos específicos.

##### Exemplo de Estrutura:

```
/src
    /app
    /components
        /alertas
            confirmacao.tsx
        /estacao
            estacao.tsx
    /hooks
    /tests
        /estacao
            adicionarEstacao.test.ts
            integracaoEstacoes.test.ts
```

> **Nota**: Testes fora das subpastas abrangem múltiplos escopos.