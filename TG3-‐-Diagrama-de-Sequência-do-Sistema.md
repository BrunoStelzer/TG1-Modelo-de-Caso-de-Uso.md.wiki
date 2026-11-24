TG3 — Diagrama de Sequência do Sistema

Sistema de Gerenciamento de Biblioteca

Aluno: Bruno Celio Stelzer Ferreira

Ra:10353477

Caso de uso: UC02 — Solicitar empréstimo de livro
Versão: 1.0
. Objetivo
Este documento apresenta o diagrama de sequência do sistema referente ao caso de uso UC02 — Solicitar empréstimo de livro, especificado individualmente no TG1.

O diagrama representa as interações entre o ator e a fronteira do sistema, sem detalhar componentes internos, classes, banco de dados ou métodos.
. Participantes
- Bibliotecário: ator principal, responsável por operar a função de empréstimo no sistema.
- Sistema de Gerenciamento de Biblioteca: fronteira do sistema, que recebe as solicitações e apresenta as respostas ao bibliotecário.
O leitor participa do processo solicitando o empréstimo ao bibliotecário, conforme descrito no TG1. Como essa solicitação acontece fora do sistema, ela não é representada como uma mensagem enviada à fronteira do sistema.

. Diagrama de sequência — UC02
```mermaid
sequenceDiagram
    actor Bibliotecario as Bibliotecário
    participant Sistema as Sistema de Gerenciamento de Biblioteca

    Bibliotecario->>Sistema: Acessa a função de empréstimo
    Sistema-->>Bibliotecario: Solicita a identificação do leitor
    Bibliotecario->>Sistema: Informa ou localiza o leitor

    alt Leitor não cadastrado
        Sistema-->>Bibliotecario: Informa que o leitor não está cadastrado
        Note over Bibliotecario,Sistema: O empréstimo não é realizado e o caso de uso é encerrado
    else Leitor cadastrado
        alt Leitor possui pendência ou bloqueio
            Sistema-->>Bibliotecario: Informa o motivo da restrição
            Note over Bibliotecario,Sistema: O empréstimo não é realizado até a regularização
        else Leitor apto para empréstimo
            Sistema-->>Bibliotecario: Solicita a identificação do livro
            Bibliotecario->>Sistema: Pesquisa e seleciona o livro

            alt Livro indisponível
                Sistema-->>Bibliotecario: Informa que o livro está indisponível
                opt Bibliotecário seleciona outro livro
                    Bibliotecario->>Sistema: Pesquisa e seleciona outro livro
                    Sistema-->>Bibliotecario: Apresenta a disponibilidade do livro selecionado
                end
                Note over Bibliotecario,Sistema: Se nenhum outro livro for selecionado, o caso de uso é encerrado sem empréstimo
            else Livro disponível
                Sistema-->>Bibliotecario: Apresenta os dados do empréstimo para conferência
                Bibliotecario->>Sistema: Confirma a operação

                alt Falha de comunicação ou erro ao salvar
                    Sistema-->>Bibliotecario: Informa que ocorreu um erro e que o empréstimo não foi confirmado
                else Registro realizado com sucesso
                    Sistema-->>Bibliotecario: Confirma o empréstimo e informa a data prevista para devolução
                end
            end
        end
    end
```
. Descrição das interações
Fluxo principal
1. O bibliotecário acessa a função de empréstimo.
2. O sistema solicita a identificação do leitor.
3. O bibliotecário informa ou localiza o leitor.
4. O sistema verifica se o leitor está apto a realizar empréstimos.
5. O sistema solicita a identificação do livro.
6. O bibliotecário pesquisa e seleciona o livro.
7. O sistema verifica a disponibilidade e apresenta os dados do empréstimo.
8. O bibliotecário confirma a operação.
9. O sistema registra o empréstimo, atualiza a situação do livro para "emprestado" e confirma a operação.
Fluxos alternativos e exceções
- A1 — Leitor não cadastrado: o sistema informa que não encontrou o cadastro e o empréstimo não é realizado.
- A2 — Livro indisponível: o sistema informa a indisponibilidade. O bibliotecário pode selecionar outro livro; se não selecionar, o caso de uso é encerrado sem registrar o empréstimo.
- A3 — Leitor com pendência: o sistema informa o motivo da restrição e não permite concluir o empréstimo.
- Exceção — Falha de comunicação ou erro ao salvar: o sistema informa que ocorreu um erro e não confirma o empréstimo.

. Considerações finais
O diagrama apresenta a interação externa do caso de uso UC02, mostrando as mensagens trocadas entre o bibliotecário e o Sistema de Gerenciamento de Biblioteca. Foram contemplados o fluxo principal, os fluxos alternativos e as exceções descritas na especificação do TG1.

