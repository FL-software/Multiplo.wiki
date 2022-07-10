--Banco:

create database multiplo;

--Tabela Jogo:

create table multiplo.Jogo (
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo BIT NOT NULL
);

--Tabela Item:

create table multiplo.Item(
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo BIT NOT NULL
);

--Tabela Magia:

create table multiplo.Magia(
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo BIT NOT NULL
);

--Tabela Menu:

create table multiplo.Menu(
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo BIT NOT NULL
);

--Tabela Perfil:

create table multiplo.Perfil(
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo BIT NOT NULL
);