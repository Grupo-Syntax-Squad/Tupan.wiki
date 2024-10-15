## 6.1 - Motivações

Para o deploy do projeto, a escolha de tecnologias como AWS, Linux, Django e Docker é estratégica, garantindo escalabilidade, segurança e eficiência, especialmente considerando que o cliente já possui familiaridade com Linux. Vamos aos pontos principais:

### 6.1.1 - AWS (Amazon Web Services)
A AWS é uma plataforma em nuvem líder no mercado, oferecendo uma infraestrutura robusta e escalável. Com ela, podemos facilmente aumentar ou reduzir recursos de acordo com a demanda do projeto, pagando apenas pelo que for utilizado. Além disso, a AWS oferece uma ampla gama de serviços, como gerenciamento de banco de dados e redes virtuais, que podem ser integrados para aprimorar o desempenho e a segurança do sistema.

### 6.1.2 - Linux
Como o cliente já utiliza Linux, a escolha desse sistema operacional como base no servidor traz vantagens claras. O Linux é conhecido por sua estabilidade, segurança e flexibilidade, permitindo total controle do ambiente de desenvolvimento e produção. Além disso, a compatibilidade com diversas ferramentas de código aberto, como Docker e Django, é um benefício que facilita a manutenção e a configuração da aplicação.

### 6.1.3 - Django
O Django é um framework web de alto nível para Python, ideal para desenvolver aplicações rapidamente, com foco em segurança e escalabilidade. Ele vem com várias funcionalidades integradas, como autenticação e proteção contra ataques comuns, o que acelera o desenvolvimento e reduz o risco de vulnerabilidades. Django é amplamente utilizado por grandes empresas, sendo uma escolha sólida para garantir uma aplicação performática e segura.

### 6.1.4 - Docker
O Docker permite criar contêineres que isolam a aplicação e suas dependências, garantindo que o ambiente de desenvolvimento seja idêntico ao de produção. Isso reduz a probabilidade de erros causados por inconsistências entre diferentes ambientes. Além disso, com Docker, podemos gerenciar a aplicação, o banco de dados e, futuramente, o frontend de forma independente, facilitando atualizações, escalabilidade e manutenção do sistema.

Em conjunto, essas tecnologias oferecem um ambiente robusto, seguro e escalável, com uma infraestrutura gerenciada pela AWS, a confiabilidade do Linux, a eficiência do Django e a flexibilidade do Docker.

## 6.2 - Acesso à máquina AWS
Acesse a máquina remota (AWS) onde o projeto está hospedado via terminal.
No seu terminal local, execute:
```bash
ssh -i "caminho/para/sua_chave.pem" user@ip-da-maquina
```

### 6.2.1 - Verificação do ambiente
Após o acesso, verifique o status dos contêineres existentes para garantir que o ambiente esteja funcionando corretamente.
```bash
sudo docker ps
```

### 6.2.2 - Atualização manual do código fonte
Faça o pull das últimas alterações no repositório Git (geralmente no diretório onde a aplicação está hospedada).
```bash
cd /usr/Tupan-Back
sudo git pull origin main
```

### 6.2.3 - Construção e atualização dos contêineres
Caso necessário, reconstrua as imagens do Docker (especialmente após mudanças no código ou nas dependências).

```bash
docker-compose down
```
```bash
docker-compose build
```

Suba os contêineres novamente.
```bash
docker-compose up -d
```
O arquivo docker-compose.yml deve conter definições para o backend e banco de dados, além do frontend quando ele for integrado.

### 6.2.4 - Migrações do banco de dados
Execute as migrações do banco de dados (no contêiner da aplicação Django) para aplicar quaisquer alterações no modelo.
```bash
docker exec -it web python src/tupan/manage.py migrate
```

### 6.2.5 - Coletar arquivos estáticos
Colete os arquivos estáticos do Django, necessários para o backend servir corretamente o conteúdo estático.
```bash
docker exec -it web python src/tupan/manage.py collectstatic --noinput
```

### 6.2.6 - Reiniciar os serviços
Reinicie o serviço para garantir que todas as atualizações estejam sendo aplicadas.
```bash
docker-compose restart
```

### 6.2.7 - Verificação do deploy
Verifique se todos os serviços (banco de dados, backend e, futuramente, frontend) estão funcionando corretamente, acessando o servidor pela porta configurada (geralmente 80 ou 443 para HTTPS).
Para verificar os logs, você pode rodar:
```bash
docker-compose logs
```

### 6.2.8 - Configuração do frontend (Em breve)
Quando o frontend estiver integrado, ele será adicionado ao docker-compose.yml e você pode construir o frontend com:
```bash
npm run build
```
E adicioná-lo ao serviço Nginx para servir o frontend da aplicação.

### 6.2.9 - Acesso do Cliente ao Produto Final
Após garantir que o backend e o frontend estão funcionando corretamente, o cliente pode acessar o produto através do domínio configurado (com SSL habilitado, se aplicável).

Certifique-se de que o servidor web (Nginx ou outro)está devidamente configurado para redirecionar as requisições para os contêineres corretos (backend e frontend).
Esse processo cobre o ciclo básico de deploy do backend e banco de dados, com preparação para a adição do frontend.