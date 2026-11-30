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
