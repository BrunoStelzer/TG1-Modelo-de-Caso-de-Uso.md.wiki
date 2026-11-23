Modelo de Negócio --- Modelagem de Domínio
Sistema de Gerenciamento de Biblioteca
Responsável: Bruno Stelzer
Tipo de entrega: Modelo de negócio --- modelagem de domínio
Ferramenta de diagramação: diagrams.net (draw.io)
. Objetivo
A modelagem de domínio representa os principais conceitos do Sistema de
Gerenciamento de Biblioteca e os relacionamentos entre eles. O modelo
serve para organizar as informações que o sistema precisa controlar,
como livros, exemplares, leitores, funcionários e empréstimos.

<img width="792" height="526" alt="image" src="https://github.com/user-attachments/assets/f6913ffa-be8e-41df-b52b-4034cec50fe2" />


Arquivo do diagrama: Modelo-de-Dominio-Biblioteca.drawio
. Descrição das entidades
  Entidade                Descrição               Principais atributos
  Livro                   Representa a obra       idLivro, titulo, ISBN,
cadastrada no catálogo. editora, anoPublicacao

  Exemplar                Representa cada cópia   idExemplar,
física de uma obra.     codigoPatrimonio,
situacao

  Autor                   Representa o autor de   idAutor, nome
uma ou mais obras.      

  Categoria               Classifica os livros    idCategoria, nome,
por assunto ou gênero.  descricao

  Leitor                  Representa a pessoa que idLeitor, nome, email,
utiliza os serviços da  telefone
biblioteca.             

  Bibliotecário           Representa o            idBibliotecario, nome,
funcionário responsável matricula
por operações da
biblioteca.             
Empréstimo              Registra a retirada de  idEmprestimo,
um exemplar por um      dataEmprestimo,
leitor.                 dataPrevistaDevolucao,
dataDevolucao, status
. Relacionamentos e cardinalidades
  Relacionamento          Cardinalidade           Explicação
  Livro --- Exemplar      1 para 1..*            Um livro cadastrado
pode possuir um ou
vários exemplares
físicos. Cada exemplar
pertence a um único
livro.

  Livro --- Autor         * para 1..*           Um livro pode ter um ou
mais autores, e um
autor pode estar
relacionado a vários
livros.


  Livro --- Categoria     * para 1               Cada livro pertence a
uma categoria; uma
categoria pode
classificar vários
livros.

  Leitor --- Empréstimo   1 para 0..*            Um leitor pode realizar
vários empréstimos ao
longo do tempo. Cada
empréstimo está
associado a um leitor.

  Bibliotecário ---       1 para 0..*            Um bibliotecário pode
Empréstimo                                      registrar vários
empréstimos. Cada
empréstimo é registrado
por um bibliotecário.
Exemplar --- Empréstimo 1 para 0..*            Um exemplar pode
aparecer em vários
empréstimos ao longo do
tempo. Cada registro de
empréstimo corresponde
a um exemplar.
. Regras de negócio consideradas
1. Todo exemplar deve estar associado a um livro cadastrado.
2. Um livro pode possuir vários exemplares.
3. Cada exemplar possui uma situação, como disponível, emprestado ou
   indisponível.
4. Um empréstimo deve estar associado a um leitor, a um exemplar e ao
   bibliotecário que realizou o registro.
5. Um exemplar não pode estar em dois empréstimos ativos ao mesmo
   tempo.
. A data de devolução deve ser preenchida quando o exemplar for
   devolvido.
7. O histórico de empréstimos deve ser mantido para consulta.
6. Considerações finais
A modelagem separa a obra bibliográfica de suas cópias físicas,
permitindo controlar individualmente a disponibilidade de cada exemplar.
Também organiza os registros de leitores, funcionários, autores,
categorias e empréstimos, formando uma estrutura inicial para o
desenvolvimento do sistema.

