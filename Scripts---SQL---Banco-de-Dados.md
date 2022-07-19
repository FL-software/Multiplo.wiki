# Banco:

```
CREATE DATABASE multiplo;
```

# Tabela Acesso:

```
CREATE TABLE multiplo.Acesso(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPerfil INT NOT NULL,
    IDMenu INT NOT NULL
);

ALTER TABLE multiplo.Acesso
    ADD CONSTRAINT acesso_FK_1
    FOREIGN KEY (IDPerfil)
    REFERENCES Perfil(ID);

ALTER TABLE multiplo.Acesso
    ADD CONSTRAINT acesso_FK_2
    FOREIGN KEY (IDMenu)
    REFERENCES Menu(ID);
```

# Tabela Aliado:

```
CREATE TABLE multiplo.Aliado(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagemUsuarioA INT NOT NULL,
    IDPersonagemUsuarioB INT NOT NULL
);

ALTER TABLE multiplo.Aliado
    ADD CONSTRAINT aliado_FK_1
    FOREIGN KEY (IDPersonagemUsuarioA)
    REFERENCES PersonagemUsuario(ID);

ALTER TABLE multiplo.Aliado
    ADD CONSTRAINT aliado_FK_2
    FOREIGN KEY (IDPersonagemUsuarioB)
    REFERENCES PersonagemUsuario(ID);
```

# Tabela Capitulo:

```
CREATE TABLE multiplo.Capitulo(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Titulo VARCHAR(20),
    Texto VARCHAR(150),
    Ativo BIT NOT NULL,
    IDHistoria INT NOT NULL
);

ALTER TABLE multiplo.Capitulo
    ADD CONSTRAINT capitulo_FK_1
    FOREIGN KEY (IDHistoria)
    REFERENCES Historia(ID);
```

# Tabela Cenario:

```
CREATE TABLE multiplo.Cenario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Descricao VARCHAR(150),
    Ativo BIT NOT NULL,
    IDJogo INT NOT NULL
);

ALTER TABLE multiplo.Cenario
    ADD CONSTRAINT cenario_FK_1
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);
```

# Tabela Grimório:

```
CREATE TABLE multiplo.Grimorio(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagemUsuario INT NOT NULL,
    IDMagia INT NOT NULL
);

ALTER TABLE multiplo.Grimorio
    ADD CONSTRAINT grimorio_FK_1
    FOREIGN KEY (IDPersonagemUsuario)
    REFERENCES PersonagemUsuario(ID);

ALTER TABLE multiplo.Grimorio
    ADD CONSTRAINT grimorio_FK_2
    FOREIGN KEY (IDMagia)
    REFERENCES Magia(ID);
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
    ADD CONSTRAINT historia_FK_1
    FOREIGN KEY (IDCenario)
    REFERENCES Cenario(ID);
```

# Tabela Inventário:

```
CREATE TABLE multiplo.Inventario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagemUsuario INT NOT NULL,
    IDItem INT NOT NULL
);

ALTER TABLE multiplo.Inventario
    ADD CONSTRAINT inventario_FK_1
    FOREIGN KEY (IDPersonagemUsuario)
    REFERENCES PersonagemUsuario(ID);

ALTER TABLE multiplo.Inventario
    ADD CONSTRAINT inventatio_FK_2
    FOREIGN KEY (IDItem)
    REFERENCES Item(ID);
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

# Tabela ItemJogo:

```
CREATE TABLE multiplo.ItemJogo(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDItem INT NOT NULL,
    IDJogo INT NOT NULL
);

ALTER TABLE multiplo.ItemJogo
    ADD CONSTRAINT itemaJogo_FK_1
    FOREIGN KEY (IDItem)
    REFERENCES Item(ID);

ALTER TABLE multiplo.ItemJogo
    ADD CONSTRAINT itemJogo_FK_2
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);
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

# Tabela Log:

```
CREATE TABLE multiplo.Log(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Acao VARCHAR(20),
    Descricao VARCHAR(1000),
    DataAcao VARCHAR(20),
    Entidade VARCHAR(20),
    Chave VARCHAR(20),
    IDUsuario INT NOT NULL
);

ALTER TABLE multiplo.Log
    ADD CONSTRAINT log_FK_1
    FOREIGN KEY (IDUsuario)
    REFERENCES Cenario(ID);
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

# Tabela MagiaJogo:

```
CREATE TABLE multiplo.MagiaJogo(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDMagia INT NOT NULL,
    IDJogo INT NOT NULL
);

ALTER TABLE multiplo.MagiaJogo
    ADD CONSTRAINT magiaJogo_FK_1
    FOREIGN KEY (IDMagia)
    REFERENCES Magia(ID);

ALTER TABLE multiplo.MagiaJogo
    ADD CONSTRAINT magiaJogo_FK_2
    FOREIGN KEY (IDJogo)
    REFERENCES Jogo(ID);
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
    REFERENCES Jogo(ID);
```

# Tabela Participacao:

```
CREATE TABLE multiplo.Participacao(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagemUsuario INT NOT NULL,
    IDPartida INT NOT NULL
);

ALTER TABLE multiplo.Participacao
    ADD CONSTRAINT participacao_FK_1
    FOREIGN KEY (IDPersonagemUsuario)
    REFERENCES PersonagemUsuario(ID);

ALTER TABLE multiplo.Participacao
    ADD CONSTRAINT participacao_FK_2
    FOREIGN KEY (IDPartida)
    REFERENCES Partida(ID);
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
    Ativo BIT NOT NULL 
);
```

# Tabela PersonagemUsuario:

```
CREATE TABLE multiplo.PersonagemUsuario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagem INT NOT NULL,
    IDUsuario INT NOT NULL
);

ALTER TABLE multiplo.PersonagemUsuario
    ADD CONSTRAINT personagemUsuario_FK_1
    FOREIGN KEY (IDPersonagem)
    REFERENCES Personagem(ID);

ALTER TABLE multiplo.PersonagemUsuario
    ADD CONSTRAINT personagemUsuario_FK_2
    FOREIGN KEY (IDUsuario)
    REFERENCES Usuario(ID);
```

# Tabela Participacao:

```
CREATE TABLE multiplo.PersonagemPosicao(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Ativo BIT NOT NULL,
    IDPersonagemUsuario INT NOT NULL,
    IDPosicao INT NOT NULL
);

ALTER TABLE multiplo.PersonagemPosicao
    ADD CONSTRAINT personagemPosicao_FK_1
    FOREIGN KEY (IDPersonagemUsuario)
    REFERENCES PersonagemUsuario(ID);

ALTER TABLE multiplo.PersonagemPosicao
    ADD CONSTRAINT personagemPosicao_FK_2
    FOREIGN KEY (IDPosicao)
    REFERENCES Posicao(ID);
```

# Tabela Posicao:

```
CREATE TABLE multiplo.Posicao(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    X INT,
    Y INT,
    Ativo BIT NOT NULL,
    IDTabuleiro INT NOT NULL
);

ALTER TABLE multiplo.Posicao
    ADD CONSTRAINT posicao_FK_1
    FOREIGN KEY (IDTabuleiro)
    REFERENCES Tabuleiro(ID);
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

# Tabela Usuario:

```
CREATE TABLE multiplo.Usuario(
    ID INT NOT NULL PRIMARY KEY AUTO_INCREMENT,
    Nome VARCHAR(20),
    Login VARCHAR(150),
    Senha VARCHAR(150),
    Ativo BIT NOT NULL,
    IDPerfil INT NOT NULL
);

ALTER TABLE multiplo.Usuario
    ADD CONSTRAINT usuario_FK_1
    FOREIGN KEY (IDPerfil)
    REFERENCES Perfil(ID);
```