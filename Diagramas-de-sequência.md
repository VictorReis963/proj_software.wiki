# Diagrama de sequencia 

## Representante


<img width="1905" height="1833" alt="diagrama_sequencia_avaliacao pdf" src="https://github.com/user-attachments/assets/095fd6f9-1580-4aab-9747-1d5b405bad3d" />

### Breve descrição
Este diagrama modela o processo de validação e aprovação de um novo afiliado pelo sistema. Ele foca na interação do representante da ONG com o sistema.
* RepresentanteRMS (Ator)
     > Inicia as ações (solicitar lista, abrir detalhes, aprovar/rejeitar).
* TelaRepresentante (Boundary)
     > Interface de usuário; recebe comandos do ator e exibe resultados.
* AvaliacaoController (Controller)
     > Coordena o fluxo; recebe comandos da tela e delega ao serviço.
* AvaliacaoService (Service)
     > Contém a lógica de negócio; coordena a busca de dados e a atualização de status.
* DAOs (Database)
     > Camada de persistência; responsável por interagir diretamente com o banco de dados (SQL).

###Fluxo Principal

1.Listagem de Pendentes: O Representante solicita a lista. O fluxo passa pela Tela → Controller → Service, que usa o AfiliacaoDAO para buscar os registros. O retorno é uma List<Afiliacao> que é exibida na tela.

2.Abertura de Detalhes: Para ver um candidato, o Service orquestra uma busca complexa, chamando múltiplos DAOs (CandidatoDAO, PessoaFisicaDAO, etc.) para montar um objeto composto (DadosCompletosCandidato). Este DTO é retornado ao Controller e exibido na Tela.

3.Decisão (Aprovar/Rejeitar): O Representante envia a decisão. O Service é responsável por duas ações críticas:
Persistir o registro da decisão na tabela Validacao usando o ValidacaoDAO (retorna Sucesso).

4.Atualizar o status da Afiliacao usando o AfiliacaoDAO (retorna Sucesso).

5.O fluxo finaliza com uma mensagem de sucesso exibida ao Representante.

## Afiliado

<img width="1664" height="1804" alt="diagrama_sequencia_cadastro pdf" src="https://github.com/user-attachments/assets/16f8ed26-02b7-451e-986d-9a30f69bdb04" />


### Breve descrição
Este diagrama ilustra o processo completo de registro de um novo candidato no sistema, desde a entrada de dados até a criação da solicitação de afiliação.

*Usuário (Ator)
> Fornece os dados e inicia o processo de cadastro.
*TelaCadastro (Boundary)
> Interface de usuário; coleta os dados e os envia ao controlador.
*CadastroController (Controller)
> Organiza o fluxo de cadastro, chamando o serviço em etapas.
*CadastroService (Service)
>Cérebro do processo; cria os objetos de modelo (Entidades) e coordena a persistência no banco via DAOs.
*DAOs (Database)
>Camada de persistência; executa os comandos SQL para gravar os dados.

###Fluxo Principal

1. Dados Pessoais e Perfil: O Controller chama o Service para processar os dados. O Service cria as entidades (PessoaFisica, Perfil, Candidato) e as insere no banco através dos respectivos DAOs.

2.O PerfilDAO é notável por retornar o idGerado (chave primária), que é essencial para vincular as próximas entidades (Candidato, Habilidade, Interesse).

3.Cadastro de Habilidades e Interesses (LOOP): O diagrama mostra que, para cada item, o Service cria o objeto e o persiste via DAO. O uso de um loop indica que essa sequência se repete para cada habilidade/interesse fornecido pelo usuário. O retorno esperado é sucesso.

4.Registro de Afiliação: Após todos os dados do candidato estarem no banco, o Service cria a entidade Afiliacao com o status inicial de pendente (false) e a persiste, finalizando o registro do candidato.

5.Finalização: O Service retorna a confirmação (cadastroConcluido) ao Controller, que instrui a Tela a exibir a mensagem de sucesso ao Usuário.