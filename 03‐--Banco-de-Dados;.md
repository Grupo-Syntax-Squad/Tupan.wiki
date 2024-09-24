# 3.1 - Modelo de Dados

Este modelo de dados representa um sistema de monitoramento com usuários, medições de parâmetros em estações e alertas configuráveis para certos parâmetros.

## 3.2 - Tabelas e Descrições

### 3.2.1 - 1. **usuario**
Tabela que armazena informações sobre os usuários do sistema.

| Coluna    | Tipo      | Descrição                                             |
|-----------|-----------|-------------------------------------------------------|
| `id`      | int (PK)  | Identificador único do usuário.                       |
| `email`   | varchar   | Endereço de email do usuário (não nulo).              |
| `senha`   | varchar   | Senha do usuário (não nulo).                          |
| `criado`  | timestamp | Data e hora de criação do usuário.                    |
| `alterado`| timestamp | Data e hora da última modificação dos dados do usuário.|
| `ativo`   | boolean   | Indicador se o usuário está ativo.                    |

---

### 3.2.2 - 2. **estacao**
Tabela que representa as estações que estão sendo monitoradas.

| Coluna        | Tipo      | Descrição                                                 |
|---------------|-----------|-----------------------------------------------------------|
| `id`          | int (PK)  | Identificador único da estação.                           |
| `nome`        | varchar   | Nome da estação.                                           |
| `endereco_id` | int (FK)  | Chave estrangeira para o endereço da estação.              |
| `topico`      | varchar   | Tópico de comunicação para a estação (ex. MQTT).           |
| `criado`      | timestamp | Data e hora de criação da estação.                         |
| `alterado`    | timestamp | Data e hora da última modificação das informações.         |
| `ativo`       | timestamp | Indicador se a estação está ativa.                         |

---

### 3.2.3 - 3. **endereco**
Tabela que armazena os endereços das estações.

| Coluna        | Tipo      | Descrição                                  |
|---------------|-----------|--------------------------------------------|
| `id`          | int (PK)  | Identificador único do endereço.           |
| `logradouro`  | varchar   | Nome do logradouro (rua, avenida, etc.).   |
| `cep`         | int       | Endereço CEP da estação                    |
| `bairro`      | varchar   | Bairro onde está localizada a estação.     |
| `cidade`      | varchar   | Cidade onde está localizada a estação.     |
| `estado`      | varchar   | Estado onde está localizada a estação.     |
| `numero`      | char      | Número do local.                           |
| `complemento` | varchar   | Complemento do endereço (opcional).        |
| `criado`      | timestamp | Data e hora de criação do endereço.        |
| `alterado`    | timestamp | Data e hora da última alteração.           |

---

### 3.2.4 - 4. **tipo_parametro**
Tabela que define os parâmetros monitorados nas estações.

| Coluna      | Tipo        | Descrição                                     |
|-------------|-------------|-----------------------------------------------|
| `id`        | int (PK)    | Identificador único do tipo de parâmetro.     |
| `nome`      | varchar     | Nome do parâmetro (ex.: temperatura, pressão).|
| `fator`     | decimal     | Fator de conversão para o parâmetro.          |
| `offset`    | decimal     | Valor de offset para ajustar medições.        |
| `unidade`   | varchar     | Unidade de medida do parâmetro (ex.: °C, Pa). |
| `nome_json` | varchar     | Nome do campo no arquivo JSON de medição.     |
| `criado`    | timestamp   | Data e hora de criação do tipo de parâmetro.  |

---

### 3.2.5 - 5. **estacao_parametro**
Tabela de relacionamento entre estações e seus parâmetros.

| Coluna           | Tipo        | Descrição                                          |
|------------------|-------------|----------------------------------------------------|
| `id`             | int (PK)    | Identificador único da relação estação-parâmetro.  |
| `estacao_id`     | int (FK)    | Chave estrangeira para a tabela `estacao`.         |
| `parametro_id`   | int (FK)    | Chave estrangeira para a tabela `tipo_parametro`.  |

---

### 3.2.6 - 6. **medicao**
Tabela que armazena as medições de parâmetros realizadas nas estações.

| Coluna                | Tipo        | Descrição                                             |
|-----------------------|-------------|-------------------------------------------------------|
| `id`                  | int (PK)    | Identificador único da medição.                       |
| `timestamp`           | timestamp   | Data e hora em que a medição foi realizada.           |
| `dados`               | varchar     | Valor medido em formato texto.                        |
| `estacao_parametro_id`| int (FK)    | Chave estrangeira para a tabela `estacao_parametro`.   |

---

### 3.2.7 - 7. **alerta**
Tabela que armazena os alertas configurados para monitoramento de parâmetros.

| Coluna                    | Tipo        | Descrição                                  |
|---------------------------|-------------|--------------------------------------------|
| `id`                      | int (PK)    | Identificador único do alerta.             |
| `nome`                    | varchar     | Nome do alerta (ex.: Alerta de temperatura).|
| `condicao`                | char        | Condição para o alerta (ex.: >, <, =).     |
| `ativo`                   | boolean     | Indicador se o alerta está ativo.          |
| `estacao_parametro_id`     | int (FK)    | Chave estrangeira para a tabela `estacao_parametro`.|

---

### 3.2.8 - 8. **historico_alerta**
Tabela que armazena o histórico dos alertas gerados.

| Coluna           | Tipo        | Descrição                                      |
|------------------|-------------|-----------------------------------------------|
| `id`             | int (PK)    | Identificador único do histórico de alertas.  |
| `timestamp`      | timestamp   | Data e hora em que o alerta foi registrado.   |
| `medicao_id`     | int (FK)    | Chave estrangeira para a tabela `medicao`.    |
| `alerta_id`      | int (FK)    | Chave estrangeira para a tabela `alerta`.     |

---

### 3.3 - Relacionamentos

- **usuario** e **endereco** têm relacionamentos um-para-muitos com **estacao**.
- **estacao_parametro** faz a ligação entre **estacao** e **tipo_parametro**.
- **medicao** é ligada a **estacao_parametro** e **historico_alerta**.
- **alerta** está associado a **estacao_parametro**, e **historico_alerta** mantém o registro dos alertas gerados.

---

Essa documentação deve ajudar a entender a estrutura do banco de dados e como os diferentes componentes se conectam.