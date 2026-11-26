Nome: Bruno Celio Stelzer Ferreira

Ra: 10353477

1. Introdução

1.1. Propósito e escopo do produto
Este documento apresenta os requisitos do Sistema de Gerenciamento de Biblioteca, desenvolvido para organizar informações sobre livros, leitores, bibliotecários e empréstimos.

O sistema permitirá consultar o catálogo, solicitar empréstimos, cadastrar e atualizar livros, registrar devoluções e consultar empréstimos, facilitando o controle do acervo e reduzindo registros manuais.

O escopo considera os seis casos de uso definidos no projeto. Regras como prazos, limites de empréstimos e multas ainda precisam ser validadas.

2. Descrição Geral

2.1. Perspectiva do produto
O sistema será um software independente para auxiliar nas atividades de uma biblioteca, organizando seus dados e operações.

Não foram definidas integrações obrigatórias com outros sistemas.

2.2. Funções do produto
- Consultar o catálogo de livros.
- Solicitar e registrar empréstimos.
- Cadastrar novos livros.
- Atualizar dados dos livros.
- Registrar devoluções.
- Consultar empréstimos.

2.3. Usuários e características de uso
Leitor: poderá consultar o catálogo, solicitar empréstimos por meio do bibliotecário e consultar seus próprios empréstimos.

Bibliotecário: poderá consultar o catálogo, cadastrar e atualizar livros, registrar empréstimos e devoluções e consultar os registros.

As permissões adicionais ainda deverão ser definidas.

2.4. Ambiente Operacional
O ambiente de funcionamento, incluindo sistema operacional, navegador e requisitos de hardware, ainda não foi definido e deverá ser estabelecido antes 
da implementação.

3. Requisitos de interface externa

3.1. Interface de usuário
A interface deverá apresentar as funções de acordo com o tipo de usuário, com campos para entrada de dados e mensagens sobre os resultados das operações.

O bibliotecário terá acesso às funções administrativas, enquanto o leitor poderá consultar o catálogo e seus próprios empréstimos.

Os detalhes visuais e de usabilidade serão definidos posteriormente.

3.2. Interface de hardware
Não foram definidas interfaces específicas com dispositivos externos. Os requisitos dos equipamentos serão estabelecidos na implantação.

3.3. Interface de software
Não foram definidas integrações obrigatórias com bancos de dados, APIs ou ferramentas externas. Essas tecnologias serão escolhidas na etapa de projeto técnico.

3.4. Interface de comunicação
Os protocolos e serviços de comunicação ainda não foram definidos e serão estabelecidos caso o sistema seja disponibilizado em rede.

4. Recursos do sistema

4.1. Consultar catálogo de livros (UC01)
Descrição e prioridade

Permitir que leitores e bibliotecários pesquisem os livros cadastrados.

Prioridade: Alta.

Sequência de Estímulo/Resposta
1. O usuário acessa a consulta ao catálogo.
2. O sistema apresenta as opções de pesquisa.
3. O usuário informa os critérios de busca.
4. O sistema realiza a pesquisa.
5. O sistema apresenta os resultados ou informa que nenhum livro foi encontrado.
Requisitos funcionais
- REQ-01.1 — Permitir pesquisas no catálogo.
- REQ-01.2 — Apresentar os dados dos livros encontrados.
- REQ-01.3 — Informar quando não houver resultados.

4.2. Solicitar empréstimo (UC02)
Descrição e prioridade

Permitir que o bibliotecário registre o empréstimo de um exemplar após verificar o cadastro do leitor e a disponibilidade do livro.

Prioridade: Alta.

Sequência de Estímulo/Resposta
1. O leitor solicita o empréstimo ao bibliotecário.
2. O bibliotecário localiza o cadastro do leitor.
3. O sistema verifica se o leitor está apto a realizar empréstimos.
4. O bibliotecário seleciona o exemplar.
5. O sistema verifica sua disponibilidade.
6. O bibliotecário confirma a operação.
7. O sistema registra o empréstimo e atualiza a situação do exemplar.
Requisitos funcionais
- REQ-02.1 — Permitir localizar o cadastro do leitor.
- REQ-02.2 — Impedir empréstimos para leitores não cadastrados.
- REQ-02.3 — Verificar bloqueios ou pendências do leitor.
- REQ-02.4 — Permitir selecionar um exemplar cadastrado.
- REQ-02.5 — Impedir empréstimos de exemplares indisponíveis.
- REQ-02.6 — Apresentar os dados para conferência.
- REQ-02.7 — Registrar o empréstimo e atualizar a situação do exemplar.
- REQ-02.8 — Informar o resultado da operação.

4.3. Cadastrar livro (UC03)
Descrição e prioridade

Permitir que o bibliotecário cadastre novos livros no catálogo.

Prioridade: Alta.

Sequência de Estímulo/Resposta
1. O bibliotecário acessa o cadastro.
2. O sistema apresenta os campos necessários.
3. O bibliotecário informa os dados.
4. O sistema valida as informações.
5. O sistema registra o livro e confirma o cadastro.
Requisitos funcionais
- REQ-03.1 — Disponibilizar a função de cadastro de livros.
- REQ-03.2 — Permitir informar título, ISBN, editora e ano de publicação.
- REQ-03.3 — Permitir associar autores e categorias.
- REQ-03.4 — Validar os campos obrigatórios.
- REQ-03.5 — Informar o resultado do cadastro.

4.4. Atualizar dados de livro (UC04)
Descrição e prioridade

Permitir que o bibliotecário altere as informações de livros cadastrados.

Prioridade: Média.

Sequência de Estímulo/Resposta
1. O bibliotecário acessa a função de atualização.
2. Pesquisa e seleciona o livro.
3. O sistema apresenta os dados atuais.
4. O bibliotecário realiza as alterações.
5. O sistema valida e salva as informações.
6. O sistema confirma a atualização.
Requisitos funcionais
- REQ-04.1 — Permitir pesquisar e selecionar livros.
- REQ-04.2 — Apresentar os dados atuais do livro.
- REQ-04.3 — Permitir alterar os campos editáveis.
- REQ-04.4 — Validar os dados antes de salvar.
- REQ-04.5 — Registrar as alterações e informar o resultado.

4.5. Registrar devolução (UC05)
Descrição e prioridade

Permitir que o bibliotecário registre a devolução de exemplares emprestados.

Prioridade: Alta.

Sequência de Estímulo/Resposta
1. O bibliotecário acessa a função de devolução.
2. Localiza o empréstimo ou exemplar.
3. O sistema apresenta os dados.
4. O bibliotecário confirma a devolução.
5. O sistema registra a data e atualiza as situações do empréstimo e do exemplar.
6. O sistema confirma a operação.
Requisitos funcionais
- REQ-05.1 — Permitir localizar empréstimos ativos.
- REQ-05.2 — Apresentar os dados do empréstimo.
- REQ-05.3 — Permitir confirmar a devolução.
- REQ-05.4 — Registrar a data da devolução.
- REQ-05.5 — Atualizar o status do empréstimo e do exemplar.
- REQ-05.6 — Informar o resultado da operação.

4.6. Consultar empréstimos (UC06)
Descrição e prioridade

Permitir consultar os registros de empréstimos conforme as permissões de cada usuário.

Prioridade: Média.

Sequência de Estímulo/Resposta
1. O usuário acessa a consulta de empréstimos.
2. O sistema identifica o tipo de usuário.
3. O sistema busca os registros permitidos.
4. O sistema apresenta os resultados ou informa que não existem registros.
Requisitos funcionais
- REQ-06.1 — Disponibilizar a consulta para leitores e bibliotecários.
- REQ-06.2 — Permitir que leitores consultem seus próprios empréstimos.
- REQ-06.3 — Permitir que bibliotecários consultem os registros necessários.
- REQ-06.4 — Apresentar datas e status dos empréstimos.
- REQ-06.5 — Informar quando não houver registros.

5. Requisitos não funcionais
- RNF-01 — Usabilidade: A interface deverá ser simples e compreensível para leitores e bibliotecários.
- RNF-02 — Segurança: O acesso às informações deverá respeitar as permissões de cada usuário.
- RNF-03 — Integridade dos dados: O sistema deverá manter os registros consistentes, impedindo dois empréstimos ativos para o mesmo exemplar.
- RNF-04 — Confiabilidade: O sistema deverá informar corretamente os resultados das operações.
- RNF-05 — Desempenho: O tempo máximo de resposta deverá ser definido conforme o ambiente de implantação.
- RNF-06 — Compatibilidade: Os sistemas operacionais, navegadores e dispositivos suportados deverão ser definidos antes da implantação.

6. Modelos de análise
Os modelos relacionados ao projeto são:
- Diagrama de caso de uso: apresenta os atores e as funcionalidades do sistema (TG1).
- Especificação de caso de uso UC02: descreve o processo de solicitação de empréstimo (TG1).
- Diagrama de sequência UC02: representa a interação entre o ator e o sistema (TG3).
- Modelo de domínio: apresenta as entidades Livro, Exemplar, Autor, Categoria, Leitor, Bibliotecário e Empréstimo, com seus atributos e relacionamentos.