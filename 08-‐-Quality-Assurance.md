## 8.1 - O que é QA?
**QA**, ou **Quality Assurance (Garantia da Qualidade)**, é uma área focada em garantir que produtos, especialmente de software como o Tupan, atendam aos padrões de qualidade definidos antes de serem lançados ou utilizados. No contexto de desenvolvimento de software, QA envolve a criação de processos, metodologias e testes para verificar se o produto está funcionando como esperado, sem bugs e com desempenho adequado.


## 8.2 - Métricas de Qualidade
As métricas de qualidade são fundamentais para o processo de QA, pois ajudam a medir, monitorar e avaliar a eficácia dos processos de desenvolvimento e garantir que o produto final atenda aos requisitos estabelecidos. Elas fornecem dados quantificáveis para analisar a qualidade do software e identificar áreas que necessitam de melhorias. A seguir estão as métricas utilizadas no desenvolvimento do Tupan com suas respectivas tecnologias. 

## Duplicação (SonarQube)

Mede o percentual de código duplicado no projeto, ou seja, trechos de código idênticos ou quase idênticos. Essencial para reduzir redundâncias

Taxa de duplicação: 5.4%


## Cobertura de Testes (Realizadas com Jest e Pytest)

Front-End: 45.31%

Back-End: 74%

Total: 



## 8.3 - Cenários de Teste
Os cenários de teste são criados pelo QA para gerenciar os testes. Os cenários consistem em uma tabela com: Cenário, Caso de Teste, BDD, Status

Você pode encontrar o cenário de Teste no final do README do Tupan!

[Cenários de Testes](https://github.com/Grupo-Syntax-Squad/Tupan)

`BDD (Behavior-Driven Development)`: O objetivo do BDD é descrever o caso de teste, garantindo que todos tenham uma compreensão comum de como o sistema deve se comportar, focando no comportamento esperado do sistema a partir de uma linguagem comum. Sua estrutura é:

Dado que ... (ex: eu esteja na tela de login)

Quando ... (ex: preencher usuário com e-mail sem @)

Então ... (ex: o sistema deve exibir mensagem de erro "Inclua um @ no endereço de email".)

`Status`: Os casos de teste podem ter os seguintes status:

  :heavy_check_mark: Passou

  :heavy_multiplication_x: Falhou

  :heavy_minus_sign: Bloqueado (Caso o teste dependa que um outro teste seja realizado para que este funcione)


## 8.3 - Ferramentas utilizadas;
`Jest`: Utilizado no Front-End, para testes unitários e de integração, permitindo simular comportamentos e validar saídas do código.

`Pytest`: Framework de testes para Python utilizado no Back-End, que facilitou a criação, organização e execução de testes automatizados.

## 8.4 - Código limpo (clean code);
A garantia da qualidade contribui para o desenvolvimento de um código mais limpo, ou seja, um código consistente e fácil de entender tanto para aquele que o desenvolveu, quanto outros desenvolvedores. Assim é possível reduzir o risco de bugs e facilita o processo de testes e depuração, além das manutenções que seram realizadas no software.

## 8.5 - QA automático;
Rodando testes com Jest

No terminal, após clonar o Front-End do projeto, entre na pasta tupan e execute o seguinte código:
```
npm test
```
Resultado:

![image](https://github.com/user-attachments/assets/2fab5e9c-c89c-486b-8e72-7e99d93c6031)


Rodando testes com Pytest

Para rodar os testes do Pytest, clone o Back-end do projeto, entre na pasta 'src/tupan'. Em seguida, execute o comando 'pytest' ou 'pytest --cov=tupan' para visualizar de forma mais detalhada a execução dos testes.
```
pytest
```
ou
```
pytest --cov=tupan
```
Resultado:

![image](https://github.com/user-attachments/assets/08749b64-3d51-4785-a1fe-9016a8785645)



--------------------------------------





