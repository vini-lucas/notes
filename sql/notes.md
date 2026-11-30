<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8679c487-4083-4dfd-b94e-16b871421b9c" />Ligar servidor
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
