# diagrama de sequencia 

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