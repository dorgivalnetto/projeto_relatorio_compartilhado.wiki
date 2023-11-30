Coloquei o projeto no GitHub: https://github.com/dorgivalnetto/projeto_relatorio_compartilhado

Adicionei vocês com o email da UFCA. As ferramentas que eu estava utilizando: VS Code, Mysql Workbench e o PHP 8.2.1

Desculpem a demora em compartilhar o projeto

Acabei esquecendo de colocar a divisão de tarefas:

## *Nathaniel - desenvolvimento da interface gráfica. A minha sugestão é Laravel, porque é baseada em PHP. Se quiser utilizar JavaScript pode ser o React.js ou Angular. Mas você pode escolher a tecnologia que tem mais conhecimento.

## * Pedro Lopes - criação do Banco de Dados usando o MySQL. Será necessário criar tabelas para as permissões de acesso (eu comecei a fazer uma tabela que tem essas permissões, mas precisamos adequar para a nossa necessidade). Teremos diferentes níveis de acesso, por exemplo, a Chefe da CGA deve conseguir visualizar todos os relatórios, conseguir criar usuários. Como se fosse um administrador. Porque o relatório é vinculado a essa Coordenadoria. Precisamos implementar as operações básicas, como inserção, atualização e consulta. Além de armazenar as informações do relatório.

## *PH - fica com a parte do desenvolvimento do backend. Pode ser PHP puro ou algum framework, como Laravel. A arquitetura do projeto segue o MVC. Temos, inclusive, essa divisão nos diretórios. Usamos o Composer (como gerenciador de dependências).  Precisamos implementar as regras de negócio, os fluxos por onde o relatório tramita (eu e Paola vamos fazer isso amanhã com a CGA e a pró-Reitora), validações e processamento de dados (Qualquer dúvida sobre os procedimentos pode me procurar ou Paola). A parte da segurança e da autenticação já está funcionando

**Para todos: Tentem automatizar o máximo o preenchimento dos campos. Se houver algum dado que o usuário já adicionou no nosso banco de dados, vamos tentar recuperar essa informação para evitar que ele preencha novamente e possa introduzir alguma inconsistência nos dados. Recursos como lista de opções, validações de campos, autocomplete. Ele pode ir confirmando ou editar, se houver algum erro nas informações carregadas do banco.

Esqueci de dizer que cadastrei vocês no banco de dados com o email institucional e a senha mudar123. Essa pode ser o padrão para todos os usuários no primeiro acesso. Se alguém não conseguir acessar, pode pedir para outro colega que adicione e lhe dê a permissão .

Precisamos ver como conseguir os dados (nome, email, matrícula, tipo) de todos os servidores e estudantes da UFCA.

Depois nos preocupamos com os testes, integração, implantação, documentação...