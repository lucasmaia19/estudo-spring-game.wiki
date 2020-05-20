* Alguns tipos de Linguagem SQL:

DDL - Linguagem de Definição de Dados, está relacionado com a estrutura da tabela (CREATE, ALTER, DROP)

DML - Linguagem de Manipulação de Dados, está relacionado com a manipulação de registros que ficam na tabela (INSERT, UPDATE, DELETE)
***
### Comandos básicos:
* Criar Banco de Dados
```
create database nomedobancodedados;
```
* Criar tabela
```
create table nomedatabela ( 
tabela tipodedado,
tabela tipodedado, 
tabela tipodedado, 
);
```
Exemplo:
```
CREATE TABLE pessoas ( 
nome VARCHAR(30),
nascimento DATE,
sexo CHAR(1),
peso FLOAT,
altura FLOAT, 
nacionalidade VARCHAR(20)
);
```






* Tipo de dados mais comuns:

INT(inteiro), FLOAT(real), BOOLEAN(logico), DATE(data/tempo), VARCHAR(texto pequeno), TEXT(texto longo), BLOB(armazena qualquer tipo de binário (imagem)), SET(defini valores).

* Deleta um Banco de Dados
```
drop database nomedobancodedados;
```
* Inserir dados
```
insert into nomedatabela
(tabela,tabela, tabela, tabela)
values
('NomeInserido', 'NomeInserido', 'NomeInserido', 'NomeInserido');
```
Exemplo: 
```
INSERT INTO pessoas
(nome, nascimento, sexo, peso, altura, nacionalidade)
VALUES
('Lucas', '2001-03-01', 'Masculino', '72,0', '1,80', 'Americano'); 
```
* Adicionar nova coluna 
```
ALTER TABLE nomedatabela
ADD COLUMN nomedacoluna tipodedado;
```
* Deletar uma coluna
```
alter table nomedatabela
drop column nomedacoluna;
```
* Bloqueia repetições 
```
ALTER TABLE nomedatabela
ADD PRIMARY KEY (id);
```
* Atualizar ou modificar um dado
```
UPDATE nomedatabela
SET ... = 'nome do que vai ser atualizado'
WHERE ... = '...';
``` 
Exemplo:
```
UPDATE cursos
SET nome = 'HTML5'
WHERE ID = '1'; 
```

* Apagar linhas da minha tabela
```
delete from cursos
where id = 'o que ira deletar'
```
* Apagar todos os registros
```
truncate table cursos;
```
*  Relacionamento entre duas tabelas
```
foreign key
```
