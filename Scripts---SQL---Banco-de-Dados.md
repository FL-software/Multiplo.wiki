Banco:

create database multiplo;

Tabela Item:

create table multiplo.Item(
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);

Tabela Jogo:

create table multiplo.Jogo (
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);

Tabela Magia:

create table multiplo.Magia(
ID int not null primary key Auto_increment,
Nome varchar(20),
Descricao varchar(150),
Ativo bit not null
);

Tabela Menu:

create table multiplo.Menu(
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);

Tabela Perfil:

create table multiplo.Perfil(
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null
);

Tabela Regra:

create table multiplo.Regra(
    ID int not null primary key Auto_increment,
    Nome varchar(20),
    Descricao varchar(150),
    Ativo bit not null,
    IDJogo int not null
);

alter table multiplo.Regra
    add constraint regra_FK_1
    foreign key (IDJogo)
    references Jogo(ID);