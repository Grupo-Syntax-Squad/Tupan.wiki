### Acesso à máquina AWS via terminal
Acesse a máquina remota (AWS) onde o projeto está hospedado.
No seu terminal local, execute:
```bash
ssh -i "caminho/para/sua_chave.pem" user@ip-da-maquina
```

### Verificação do ambiente
Após o acesso, verifique o status dos contêineres existentes para garantir que o ambiente esteja funcionando corretamente.
```bash
sudo docker ps
```

### Atualização manual do código fonte
Faça o pull das últimas alterações no repositório Git (geralmente no diretório onde a aplicação está hospedada).
```bash
cd /usr/Tupan-Back
sudo git pull origin main
```

### Construção e atualização dos contêineres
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

### Migrações do banco de dados
Execute as migrações do banco de dados (no contêiner da aplicação Django) para aplicar quaisquer alterações no modelo.
```bash
docker exec -it web python src/tupan/manage.py migrate
```

### Coletar arquivos estáticos
Colete os arquivos estáticos do Django, necessários para o backend servir corretamente o conteúdo estático.
```bash
docker exec -it web python src/tupan/manage.py collectstatic --noinput
```

### Reiniciar os serviços
Passo 8: Reinicie o serviço para garantir que todas as atualizações estejam sendo aplicadas.
```bash
docker-compose restart
```

### Verificação do deploy
Verifique se todos os serviços (banco de dados, backend e, futuramente, frontend) estão funcionando corretamente, acessando o servidor pela porta configurada (geralmente 80 ou 443 para HTTPS).
Para verificar os logs, você pode rodar:
```bash
docker-compose logs
```

### Configuração do frontend (Em breve)
Quando o frontend estiver integrado, ele será adicionado ao docker-compose.yml e você pode construir o frontend com:
```bash
npm run build
```
E adicioná-lo ao serviço Nginx para servir o frontend da aplicação.

### Acesso do Cliente ao Produto Final
Após garantir que o backend e o frontend estão funcionando corretamente, o cliente pode acessar o produto através do domínio configurado (com SSL habilitado, se aplicável).

Certifique-se de que o servidor web (Nginx ou outro)está devidamente configurado para redirecionar as requisições para os contêineres corretos (backend e frontend).
Esse processo cobre o ciclo básico de deploy do backend e banco de dados, com preparação para a adição do frontend.