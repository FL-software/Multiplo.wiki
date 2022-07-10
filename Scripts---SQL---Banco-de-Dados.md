# Banco:

```
CREATE DATABASE multiplo;
```

# Tabela Item:

```
CREATE TABLE multiplo.Item(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
);
```

# Tabela Jogo:

```
CREATE TABLE multiplo.Jogo (
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
);
```

# Tabela Magia:

```
CREATE TABLE multiplo.Magia(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
);
```

# Tabela Menu:

```
CREATE TABLE multiplo.Menu(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
);
```

# Tabela Perfil:

```
CREATE TABLE multiplo.Perfil(
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);
```

# Tabela Regra:

```
CREATE TABLE multiplo.Regra(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);

ALTER TABLE multiplo.Regra
    ADD CONSTRAINT regra_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);
```

# Tabela Personagem:

```
create table multiplo.Personagem(
 ID int not null primary key Auto_increment,
 Nome varchar(20),
 Descricao varchar(150),
 Imagem varchar(15),
 Tipo varchar(30),
 Faccao varchar(30),
 Ativo BIT NOT NULL );
```