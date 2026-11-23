TG1 --- Modelo de Caso de Uso
Sistema de Gerenciamento de Biblioteca
Aluno: Bruno Celio Stelzer Ferreira
RA:10353477
![alt](url)
Entrega: Modelo de caso de uso
Versão: 1.0
1. Visão geral do sistema
O Sistema de Gerenciamento de Biblioteca tem como objetivo organizar as
atividades básicas de uma biblioteca, facilitando a consulta ao
catálogo, o controle dos livros e o gerenciamento de empréstimos e
devoluções.

O sistema considera dois atores principais:
- Leitor: pessoa que consulta o catálogo e solicita empréstimos de
  livros.
- Bibliotecário: funcionário responsável por manter o catálogo
  atualizado e registrar empréstimos e devoluções.
Premissas adotadas: esta proposta considera um sistema acadêmico
de escopo básico. As regras abaixo são sugestões iniciais e podem ser
ajustadas conforme as orientações do professor ou as decisões do
projeto.

2. Atores do sistema
  Ator                    Descrição               Principais
responsabilidades
  Leitor                  Pessoa que utiliza os   Consultar livros e
serviços da biblioteca. solicitar empréstimos.
Bibliotecário           Funcionário que         Cadastrar e atualizar
administra as operações livros, registrar
da biblioteca.          empréstimos e
devoluções.

3. Diagrama geral de caso de uso
O diagrama abaixo apresenta os principais casos de uso previstos para o
sistema.
```mermaid
flowchart LR
    leitor[/"Leitor"/]
    bibliotecario[/"Bibliotecário"/]

    subgraph sistema["Sistema de Gerenciamento de Biblioteca"]
        UC1(["Consultar catálogo de livros"])
        UC2(["Solicitar empréstimo"])
        UC3(["Cadastrar livro"])
        UC4(["Atualizar dados de livro"])
        UC5(["Registrar devolução"])
        UC6(["Consultar empréstimos"])
    end

    leitor --- UC1
    leitor --- UC2
    leitor --- UC6

    bibliotecario --- UC1
    bibliotecario --- UC3
    bibliotecario --- UC4
    bibliotecario --- UC2
    bibliotecario --- UC5
    bibliotecario --- UC6
```

4. Relação dos casos de uso
  ID                Caso de uso       Ator(es)          Descrição
resumida
  UC01              Consultar         Leitor,           Permite pesquisar
catálogo de       Bibliotecário     livros
livros                              disponíveis no
acervo.

  UC02              Solicitar         Leitor,           Permite registrar
empréstimo        Bibliotecário     o empréstimo de
um livro para um
leitor.

  UC03              Cadastrar livro   Bibliotecário     Permite incluir
um novo livro no
catálogo.

  UC04              Atualizar dados   Bibliotecário     Permite alterar
de livro                            informações de um
livro cadastrado.

  UC05              Registrar         Bibliotecário     Permite registrar
devolução                           a devolução de um
livro emprestado.
UC06              Consultar         Leitor,           Permite
empréstimos       Bibliotecário     visualizar os
empréstimos
registrados.
5. Especificação de caso de uso --- Bruno Stelzer
UC02 --- Solicitar empréstimo de livro
Responsável pela especificação: Bruno Stelzer
5.1 Identificação
  Campo             Descrição
  Identificador     UC02
Nome              Solicitar empréstimo de livro
Ator principal    Bibliotecário
Ator secundário   Leitor
Objetivo          Registrar a retirada de um livro por um leitor.
Prioridade        Alta
5.2 Pré-condições
- O leitor deve estar cadastrado na biblioteca.
- O livro deve estar cadastrado no catálogo.
- O livro deve estar disponível para empréstimo.
- O leitor não pode possuir um bloqueio que impeça novos empréstimos.
5.3 Pós-condições
- O empréstimo deve ser registrado no sistema.
- O livro deve passar a constar como emprestado.
- A data do empréstimo e a data prevista para devolução devem ficar
  registradas.
5.4 Fluxo principal
1. O leitor solicita o empréstimo de um livro ao bibliotecário.
2. O bibliotecário acessa a função de empréstimo no sistema.
3. O bibliotecário informa ou localiza o cadastro do leitor.
4. O sistema verifica se o leitor está apto a realizar empréstimos.
5. O bibliotecário pesquisa e seleciona o livro solicitado.
6. O sistema verifica a disponibilidade do livro.
7. O sistema apresenta os dados do empréstimo para conferência.
8. O bibliotecário confirma a operação.
9. O sistema registra o empréstimo e atualiza a situação do livro para
   "emprestado".
10. O sistema informa que o empréstimo foi realizado com sucesso.
5.5 Fluxos alternativos
A1 --- Leitor não cadastrado
1. Durante a identificação do leitor, o sistema não encontra um
   cadastro correspondente.
2. O sistema informa que o leitor não está cadastrado.
3. O empréstimo não é realizado.
4. O caso de uso é encerrado.
A2 --- Livro indisponível
1. Durante a consulta, o sistema identifica que o livro já está
   emprestado ou indisponível.
2. O sistema informa a indisponibilidade.
3. O bibliotecário pode selecionar outro livro.
4. Se nenhum outro livro for selecionado, o caso de uso é encerrado sem
   registrar o empréstimo.
A3 --- Leitor com pendência
1. O sistema identifica que o leitor possui uma pendência ou bloqueio
   que impede novos empréstimos.
2. O sistema informa o motivo da restrição.
3. O empréstimo não é realizado até que a situação seja regularizada.
5.6 Exceções
- Falha de comunicação ou indisponibilidade do sistema: a operação
  não deve ser concluída sem confirmação do registro. O sistema deve
  informar que ocorreu um erro.
- Erro ao salvar o empréstimo: o sistema deve informar a falha e
  manter o livro sem alteração indevida de disponibilidade.
5.7 Regras de negócio
- Apenas leitores cadastrados podem realizar empréstimos.
- Um livro não pode ser emprestado para mais de um leitor ao mesmo
  tempo.
- Livros indisponíveis não podem ser emprestados.
- A data prevista para devolução deve ser definida no momento do
  registro.
- Leitores com bloqueios ativos não podem realizar novos empréstimos.
Observação: o prazo de empréstimo, a quantidade máxima de livros
por leitor e as regras de multa não foram definidos nesta
especificação. Esses valores devem ser estabelecidos pelo
grupo/professor caso façam parte do escopo do projeto.

6. Matriz de rastreabilidade
  Requisito/necessidade              Caso de uso relacionado
  Pesquisar livros no acervo         UC01 --- Consultar catálogo de livros
Registrar a retirada de um livro   UC02 --- Solicitar empréstimo
Adicionar livros ao catálogo       UC03 --- Cadastrar livro
Corrigir informações de livros     UC04 --- Atualizar dados de livro
Registrar a entrega de um livro    UC05 --- Registrar devolução
Visualizar empréstimos             UC06 --- Consultar empréstimos
7. Considerações finais
O modelo apresenta os principais atores e funcionalidades de um sistema
básico de gerenciamento de biblioteca. A especificação detalha o
processo de solicitação de empréstimo, incluindo condições necessárias,
fluxo principal, alternativas e regras de negócio.

