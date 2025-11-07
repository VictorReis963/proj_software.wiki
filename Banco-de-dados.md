## MER (SQL SERVER)

### Diagrama sequencial (2 caso- Representante)

<img width="1200" height="710" alt="Untitled" src="https://github.com/user-attachments/assets/f0d4aea9-a6fc-4d06-8c94-b79c52622e70" />

### diagrama de sequencia (visão do afiliado)
<img width="1200" height="594" alt="Representante (Aprova afiliação) (1)" src="https://github.com/user-attachments/assets/27554219-eaec-4bc5-ae1e-42977292aab9" />







## banco de dados
### banco de dados criados 

### tabelas listadas (ambos os casos)
<img width="330" height="521" alt="image" src="https://github.com/user-attachments/assets/8c7d01ab-826a-4bbd-8e1e-26031fb425cd" />

### MER CASO 1 (USUARIO)
LEGENDA
<img width="416" height="315" alt="image" src="https://github.com/user-attachments/assets/ead1fe75-879d-472f-9d8f-fe088a24511a" />


<img width="2160" height="1297" alt="MER_REPRESENTANTE (1)" src="https://github.com/user-attachments/assets/ed201a73-c518-46b5-88d2-fe52e1310a1d" />

### MER CASO 2 (REPRESENTANTE)
<img width="3009" height="863" alt="MER_REP" src="https://github.com/user-attachments/assets/4c6843c6-3534-4f9a-87eb-851023fbfc78" />

### código de criação caso 1

USE RedeMaisSocial;
GO

-- ENTIDADE
CREATE TABLE dbo.Entidade (
    id_entidade INT IDENTITY(1,1) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
GO

-- LOCALIZACAO
CREATE TABLE dbo.Localizacao (
    id_localizacao INT IDENTITY(1,1) PRIMARY KEY,
    tipoGeo VARCHAR(50),-- (tipo de residencia)
    logradouro VARCHAR(100),
    numero VARCHAR(20),
    complemento VARCHAR(50),
    codigoPostal VARCHAR(20),
    cidade VARCHAR(50),
    estado VARCHAR(50),
    pais VARCHAR(50),
    id_entidade INT NOT NULL,
    CONSTRAINT FK_Localizacao_Entidade FOREIGN KEY (id_entidade)
        REFERENCES dbo.Entidade(id_entidade)
);
GO

-- PESSOA FISICA
CREATE TABLE dbo.PessoaFisica (
    cpf VARCHAR(14) PRIMARY KEY,
    nome VARCHAR(100),
    data_nascimento DATE,
    sexo VARCHAR(15),
    nacionalidade VARCHAR(50),
    estado_civil VARCHAR(30),
    profissao VARCHAR(50)
);
GO

-- FORMACAO
CREATE TABLE dbo.Formacao (
    id_formacao INT IDENTITY(1,1) PRIMARY KEY,
    descricao VARCHAR(200),
    data_conclusao DATE,
    cpf VARCHAR(14) NOT NULL,
    CONSTRAINT FK_Formacao_PessoaFisica FOREIGN KEY (cpf)
        REFERENCES dbo.PessoaFisica(cpf)
);
GO

-- PESSOA JURIDICA
CREATE TABLE dbo.PessoaJuridica (
    cnpj VARCHAR(18) PRIMARY KEY,
    nome_legal VARCHAR(100),
    nome_organizacional VARCHAR(100),
    estado_registro VARCHAR(50),
    registro_companhia VARCHAR(50),
    cpf_representante VARCHAR(14) NULL,
    CONSTRAINT FK_PessoaJuridica_PessoaFisica FOREIGN KEY (cpf_representante)
        REFERENCES dbo.PessoaFisica(cpf)
);
GO

-- CERTIDAO NEGATIVA
CREATE TABLE dbo.CertidaoNegativa (
    id_certidao INT IDENTITY(1,1) PRIMARY KEY,
    estado BIT,
    cpf VARCHAR(14) NOT NULL,
    CONSTRAINT FK_Certidao_PessoaFisica FOREIGN KEY (cpf)
        REFERENCES dbo.PessoaFisica(cpf)
);
GO

-- PERFIL
CREATE TABLE dbo.Perfil (
    id_perfil INT IDENTITY(1,1) PRIMARY KEY,
    dados TEXT NULL
);
GO

-- HABILIDADE
CREATE TABLE dbo.Habilidade (
    id_habilidade INT IDENTITY(1,1) PRIMARY KEY,
    data DATE,
    status VARCHAR(30),
    descricao TEXT,
    id_perfil INT NOT NULL,
    CONSTRAINT FK_Habilidade_Perfil FOREIGN KEY (id_perfil)
        REFERENCES dbo.Perfil(id_perfil)
);
GO

-- INTERESSE
CREATE TABLE dbo.Interesse (
    id_interesse INT IDENTITY(1,1) PRIMARY KEY,
    data DATE,
    status VARCHAR(30),
    descricao TEXT,
    id_perfil INT NOT NULL,
    CONSTRAINT FK_Interesse_Perfil FOREIGN KEY (id_perfil)
        REFERENCES dbo.Perfil(id_perfil)
);
GO

-- CANDIDATO
CREATE TABLE dbo.Candidato (
    id_candidato INT IDENTITY(1,1) PRIMARY KEY,
    email VARCHAR(100),
    telefone VARCHAR(20),
    cpf VARCHAR(14) NULL,
    id_perfil INT NULL,
    CONSTRAINT FK_Candidato_PessoaFisica FOREIGN KEY (cpf)
        REFERENCES dbo.PessoaFisica(cpf),
    CONSTRAINT FK_Candidato_Perfil FOREIGN KEY (id_perfil)
        REFERENCES dbo.Perfil(id_perfil)
);
GO

-- AFILIACAO
CREATE TABLE dbo.Afiliacao (
    id_afiliacao INT IDENTITY(1,1) PRIMARY KEY,
    data_solicitacao DATE,
    status BIT,
    id_candidato INT NOT NULL,
    CONSTRAINT FK_Afiliacao_Candidato FOREIGN KEY (id_candidato)
        REFERENCES dbo.Candidato(id_candidato)
);
GO

-- VALIDACAO
CREATE TABLE dbo.Validacao (
    id_validacao INT IDENTITY(1,1) PRIMARY KEY,
    link VARCHAR(250),
    status BIT,
    data_validacao DATE,
    id_afiliacao INT NULL,
    CONSTRAINT FK_Validacao_Afiliacao FOREIGN KEY (id_afiliacao)
        REFERENCES dbo.Afiliacao(id_afiliacao)
);
GO

-- CONSENTIMENTO
CREATE TABLE dbo.Consentimento (
    id_consentimento INT IDENTITY(1,1) PRIMARY KEY,
    data_aceite DATE,
    status BIT,
    id_afiliacao INT NOT NULL UNIQUE,
    CONSTRAINT FK_Consentimento_Afiliacao FOREIGN KEY (id_afiliacao)
        REFERENCES dbo.Afiliacao(id_afiliacao)
);
GO

-- ITEM TERMO
CREATE TABLE dbo.ItemTermo (
    id_item INT IDENTITY(1,1) PRIMARY KEY,
    descricao TEXT,
    aceite BIT,
    id_consentimento INT NOT NULL,
    CONSTRAINT FK_ItemTermo_Consentimento FOREIGN KEY (id_consentimento)
        REFERENCES dbo.Consentimento(id_consentimento)
);
GO

-- VIRTUAL (contato online)
CREATE TABLE dbo.Virtual (
    id_virtual INT IDENTITY(1,1) PRIMARY KEY,
    email VARCHAR(100),
    telefone VARCHAR(20),
    id_localizacao INT NULL,
    CONSTRAINT FK_Virtual_Localizacao FOREIGN KEY (id_localizacao)
        REFERENCES dbo.Localizacao(id_localizacao)
);
GO


### código de criação de tabelas caso 2 (exceto aquelas que são reutilizadas do caso 1) 

USE RedeMaisSocial;
GO


-- CASO 2: APROVA AFILIAÇÃO
-- ==============================

-- REPRESENTANTE RMS
CREATE TABLE dbo.RepresentanteRMS (
    id_representante INT IDENTITY(1,1) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL,
    login VARCHAR(50) NOT NULL UNIQUE,
    senha VARCHAR(100) NOT NULL
);
GO

-- ONG
CREATE TABLE dbo.Ong (
    id_ong INT IDENTITY(1,1) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    informacoes_contato VARCHAR(200),
    cnpj VARCHAR(18) NULL,  -- Pode se relacionar com PessoaJuridica
    CONSTRAINT FK_Ong_PessoaJuridica FOREIGN KEY (cnpj)
        REFERENCES dbo.PessoaJuridica(cnpj)
);
GO

-- CAMPANHA
CREATE TABLE dbo.Campanha (
    id_campanha INT IDENTITY(1,1) PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    descricao TEXT,
    data_inicio DATE,
    data_fim DATE,
    id_ong INT NOT NULL,
    CONSTRAINT FK_Campanha_Ong FOREIGN KEY (id_ong)
        REFERENCES dbo.Ong(id_ong)
);
GO


-- ASSOCIAÇÃO ENTRE REPRESENTANTE RMS E AFILIAÇÃO
CREATE TABLE dbo.RepresentanteAfilia (
    id_representante INT NOT NULL,
    id_afiliacao INT NOT NULL,
    data_aprovacao DATE,
    aprovado BIT,
    CONSTRAINT PK_RepresentanteAfilia PRIMARY KEY (id_representante, id_afiliacao),
    CONSTRAINT FK_RepresentanteAfilia_Representante FOREIGN KEY (id_representante)
        REFERENCES dbo.RepresentanteRMS(id_representante),
    CONSTRAINT FK_RepresentanteAfilia_Afiliacao FOREIGN KEY (id_afiliacao)
        REFERENCES dbo.Afiliacao(id_afiliacao)
);
GO

-- HISTORICO DE OPERAÇÕES (PRINCIPALMENTE DO REPRESENTANTE
CREATE TABLE dbo.LogSistema (
    id_log INT IDENTITY(1,1) PRIMARY KEY,
    operacao VARCHAR(100),
    data_execucao DATETIME DEFAULT GETDATE(),
    id_representante INT NULL,
    CONSTRAINT FK_LogSistema_Representante FOREIGN KEY (id_representante)
        REFERENCES dbo.RepresentanteRMS(id_representante)
);
GO

