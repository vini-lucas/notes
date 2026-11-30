Ligar servidor
```
sudo mariadb
```

Listar bancos de dados
```
SHOW DATABASES;
```

Criar banco de dados
```
CREATE DATABASE nome_do_banco;
```

Acessar o banco de dados desejado
```
USE nome_do_banco;
```

Síntaxe exemplo para criar uma tabela
```
CREATE TABLE usuarios (id INT AUTO_INCREMENT PRIMARY KEY NOT NULL, nome VARCHAR(45) NOT NULL, cpf VARCHAR(11) NOT NULL, endereco VARCHAR (220) NULL);
```

Mostrar detalhes das colunas de determinada tabela
```
SHOW COLUMNS FROM nome_da_tabela;
```

Alterar alguma coisa na ESTRUTURA da tabela, como por ex. adicionar uma coluna (usa-se AFTER para inserir a coluna depois de alguma coluna X escolhida)
```
ALTER TABLE nome_da_tabela ADD COLUMN nome_da_coluna VARCHAR(45) NOT NULL AFTER cpf;
```

Descobrir o número da porta do banco de dados:
```
SHOW GLOBAL VARIABLES LIKE 'port';
```

Ligar servidor php (na pasta do projeto):
```
php -S localhost:8000
```

Mudar a senha de um usuário do MariaDB ou MySQL (fazer com o usuário localhost e 127.0.0.1):
```
ALTER USER 'lucas'@'localhost' IDENTIFIED BY 'nova_senha';
ALTER USER 'lucas'@'127.0.0.1' IDENTIFIED BY 'nova_senha';
```

Criar um novo usuário no banco de dados já com senha (fazer com 127.0.0.1 também):
```
CREATE USER 'lucas'@'localhost' IDENTIFIED BY '1234';
```

Usá-lo para atualizar o banco de dados e aplicar de imediato as aplicações realizadas:
```
FLUSH PRIVILEGES;
```

Os usuários do MariaDB/MySQL ficam em mysql.user, deste modo é desta forma que podemos listá-los:
```
SELECT User, Host FROM mysql.user;
```
