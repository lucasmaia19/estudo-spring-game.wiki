```
use curso;

drop table if exists arquivo;

CREATE TABLE arquivo (
    id int auto_increment not null,
    nome varchar(50) NOT NULL,
    arquivo mediumblob,
    primary key (id)
);

DESC arquivo;

select * from arquivo;

SHOW VARIABLES LIKE "max_allowed_packet"; -- tamanho maximo do upload em bytes

SHOW VARIABLES LIKE "secure_file_priv";   -- diretorio permitido para uplaod

-- INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/Users/Developer/Downloads/porsche-exemplo-amarelo-300K.jpg'));
-- INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/Users/Developer/Downloads/porsche-exemplo-vermelho-950K.jpg'));
-- INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/Users/Developer/Downloads/porsche-exemplo-azul-8M.jpg'));

-- INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/Users/Developer/Downloads/porsche-exemplo-amarelo-300K.jpg'));
INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/ProgramData/MySQL/MySQL Server 8.0/Uploads/porsche-exemplo-amarelo-300K.jpg'));
INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/upload-mysql/porsche-exemplo-amarelo-300K.jpg'));
INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/upload-mysql/porsche-exemplo-azul-8M.jpg'));


INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/upload-mysql/porsche-exemplo-vermelho-950K.jpg'));
INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/upload-mysql/porsche-exemplo-azul-8M.jpg'));
INSERT INTO arquivo (nome, arquivo) VALUES ('teste', LOAD_FILE('C:/upload-mysql/porsche-exemplo-vermelho-950K.jpg'));

select * from arquivo;
```