## 7.1 - Como escrever um bom teste
Um bom teste deve abrangir as possibilidades de falha e acerto de do trecho testado, considerando as possibilidades e restrições descritas na tarefa, de forma que garanta a acertividade e verifique o respeito as retrições.
O teste unitário sempre deve ser sobre a menor unidade possível, o metódo.
Para o backend o testes deve ser feito em cada método envolvido no desenvolvimento da task.
Para o frontend o teste deve envolver todos os módulos que contém lógica.

## 7.2 - Quem cria os teste e quem os executa e quando?

Os testes são criados a partir do momento em que a task, supostamente atinge os critérios de aceitação para sua conclusão, neste caso o DoD. A cobertura de testes serve para garantir que as funcionalidades desenvolvidas estão de acordo com o esperado e que as funcionalidades anteriores não deixem de funcionar também. Neste sentindo, a equipe de testes elabora os testes validadores, assim que qualquer branch receber um push, os testes deverão ser executados e o resultado irá definir se o código será aceito ou não.