# link video
https://youtu.be/tXGGGTVCkqY

# Descrição Técnica do Projeto – Caso 1 (Cadastro de Candidato)

O projeto implementa o processo completo de cadastro de candidatos no sistema Rede Mais Social, utilizando uma arquitetura em camadas (Model, DAO, Service e Controller) e persistência de dados em SQL Server/JDBC.

Ele é responsável por orquestrar todas as etapas necessárias para registrar um novo candidato, desde o recebimento dos dados até sua gravação nas tabelas do banco.
A seguir, descrevem-se suas principais funcionalidades e componentes:

### 1. Estrutura em Camadas
1.1. Model (Domínio)

Contém classes que representam as entidades do Caso 1:

PessoaFisica – armazena os dados pessoais do usuário (cpf, nome, sexo etc.).

Perfil – representa o perfil associado ao candidato.

Candidato – conecta Pessoa Física e Perfil.

Habilidade – lista de competências do candidato.

Interesse – interesses declarados pelo usuário.

Afiliacao – requisição formal de entrada na plataforma.

Esses objetos refletem diretamente a estrutura das tabelas do banco.

### 2. Persistência de Dados (DAO)

Cada entidade possui um DAO responsável pela comunicação com o banco via JDBC.

Funções principais dos DAOs:

inserir(...) — grava uma nova instância no SQL Server.

gerenciar chaves primárias geradas automaticamente (ex.: PerfilDAO e CandidatoDAO retornam IDs gerados).

executar INSERTs parametrizados utilizando PreparedStatement.

abrir e fechar conexões de forma segura com try-with-resources.

Essa camada garante isolamento total entre regras de negócio e acesso ao banco.

### 3. Regras de Negócio (Service)

A classe CadastroService centraliza o fluxo completo do Caso 1:

Salvar Pessoa Física

Criar Perfil do Candidato

Criar o Candidato associando pessoa + perfil

Registrar habilidades (loop)

Registrar interesses (loop)

Gerar solicitação de afiliação

Ela é responsável por:

garantir a ordem correta das operações,

vincular entidades usando IDs gerados,

propagar exceções controladamente,

representar fielmente o fluxo do diagrama de sequência UML do Caso 1.

### 4. Camada Controller

O CadastroController representa a interface entre:

interface do usuário (UI),

serviço interno.

Ele recebe os dados de entrada, valida minimamente e aciona o método:

service.cadastrarCandidatoCompleto(...)


Essa camada corresponde ao elemento <<controller>> no diagrama UML.

### 5. Banco de Dados SQL Server

O SQL Server armazena todas as informações persistidas pelo Caso 1.
As tabelas utilizadas são:

PessoaFisica

Perfil

Candidato

Habilidade

Interesse

Afiliacao

Chaves primárias, estrangeiras e relacionamentos seguem o MER.

A classe ConnectionFactory encapsula toda a lógica de conexão JDBC, garantindo padronização e centralização.

### 6. Principais Funcionalidades

✔ Cadastro completo de um usuário
✔ Criação automática de perfis e vínculos
✔ Registro de habilidades e interesses
✔ Integração total com SQL Server via JDBC
✔ Arquitetura organizada e extensível
✔ Fluxo aderente ao diagrama de sequência UML do Caso 1

### 7. Benefícios Técnicos

Modularidade entre camadas

Fácil manutenção e evolução

Redução de acoplamento entre regras de negócio e banco

Aderência a boas práticas de Engenharia de Software

Base sólida para implementação do Caso 2 (Representante) posteriormente
