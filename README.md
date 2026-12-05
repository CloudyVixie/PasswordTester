# PasswordTester

Aplicação educativa que analisa características de uma senha e apresenta uma pontuação acompanhada de sugestões para reduzir padrões previsíveis.

O projeto demonstra conceitos introdutórios de segurança da informação e análise de senhas. Não substitui ferramentas profissionais de avaliação.

## Funcionalidades

- Avalia comprimento e variedade de caracteres.
- Identifica algumas sequências previsíveis e repetições.
- Apresenta uma pontuação de 0 a 10 e sugestões.
- Exibe estimativas teóricas de tempo para cenários online e offline.
- Permite analisar até cinco senhas por sessão.
- Disponibiliza um formulário de participação com registro no MariaDB.

A análise acontece no navegador. A senha digitada não é enviada ao servidor nem gravada no banco de dados. O banco registra somente os dados preenchidos no formulário de participação.

## Tecnologias

- HTML
- CSS
- JavaScript
- Node.js
- Express
- MariaDB

## Como executar

É necessário ter Node.js e MariaDB instalados.

### 1. Instalar dependências

Na pasta do projeto:

```bash
npm install
```

### 2. Criar o banco

Execute no MariaDB:

```sql
CREATE DATABASE IF NOT EXISTS epa3110;
USE epa3110;

CREATE TABLE participantes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    idade INT NOT NULL,
    sexo ENUM('Masculino', 'Feminino', 'Não binário') NOT NULL
);
```

### 3. Configurar a conexão

Confira as credenciais em `backend/config.js` e ajuste-as para o ambiente local.

### 4. Iniciar

```bash
npm start
```

A aplicação ficará disponível em [http://localhost:3000](http://localhost:3000).

## Limitações das estimativas

A pontuação utiliza critérios simplificados. As estimativas de tempo são aproximações e dependem de fatores como algoritmo de hash, hardware, limites de tentativa e método de ataque.

O cenário offline apresentado utiliza uma referência específica de desempenho para NTLM e RTX 4090. Não representa a velocidade de quebra de qualquer senha ou hash.

## Uso de inteligência artificial

Textos da interface e estilos CSS tiveram auxílio de inteligência artificial. A lógica da aplicação foi organizada para demonstrar o funcionamento da análise.

## Licença

Consulte o arquivo [LICENSE](LICENSE), caso disponível no repositório.
