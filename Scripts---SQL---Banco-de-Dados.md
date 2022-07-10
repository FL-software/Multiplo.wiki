# Banco:

```
CREATE DATABASE multiplo;
```

# Tabela Historia:

```
CREATE TABLE multiplo.Historia(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDCenario INT NOT NULL
);

ALTER TABLE multiplo.Historia
    ADD CONSTRAINT historia
    FOREIGN KEY (IDCenario)
    REFERENCES Cenario(ID);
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
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);
```

# Tabela Personagem:

```
CREATE TABLE multiplo.Personagem(
 ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
 Nome VARCHAR(20),
 Descricao VARCHAR(150),
 Imagem VARCHAR(15),
 Tipo VARCHAR(30),
 Faccao VARCHAR(30),
 Ativo BIT NOT NULL );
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

# Tabela Cenario:

```
CREATE TABLE multiplo.Cenario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);# MySQL returned an empty result set (i.e. zero rows).


ALTER TABLE multiplo.Cenario
    ADD CONSTRAINT cenario_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);# MySQL returned an empty result set (i.e. zero rows).

```
# Tabela Partida:

```
CREATE TABLE multiplo.Partida(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);


ALTER TABLE multiplo.Partida
    ADD CONSTRAINT partida_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);# MySQL returned an empty result set (i.e. zero rows).

```
# Tabela Tabuleiro:

```
CREATE TABLE multiplo.Tabuleiro(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);


ALTER TABLE multiplo.Tabuleiro
    ADD CONSTRAINT tabuleiro_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);

```

# Tabela Cenario:

```
CREATE TABLE multiplo.Cenario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);# MySQL returned an empty result set (i.e. zero rows).


ALTER TABLE multiplo.Cenario
    ADD CONSTRAINT cenario_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);# MySQL returned an empty result set (i.e. zero rows).

```
# Tabela Partida:

```
CREATE TABLE multiplo.Partida(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);


ALTER TABLE multiplo.Partida
    ADD CONSTRAINT partida_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);# MySQL returned an empty result set (i.e. zero rows).

```
# Tabela Tabuleiro:

```
CREATE TABLE multiplo.Tabuleiro(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);


ALTER TABLE multiplo.Tabuleiro
    ADD CONSTRAINT tabuleiro_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);

```