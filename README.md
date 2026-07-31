# Back-end

# ---------------- INTRODUÇÃO ao Back-end -_-_-_-_-_-_-_-_-_-_



## Back-end
É a estrutura interna que garante o funcionamento de um sistema. Ele gerencia o processamento de dados, executa as regras dos sistemas e também cuida do armazenamento das informações. O seu foco está em regras de negócio, segurança, velocidade e banco de dados. Ele processa os dados recebidos, calcula informações e valida se o usuário tem permissão para acessar algo e salva os dados com segurança.

## API
API significa Interface de Programação de Aplicações. E ela funciona como a ponte de comunicação entre o Front-end e o Back-end ou em dois sistemas diferentes. E o seu papel principal é conectar e transportar dados de forma padronizada. A API ela recebe as requisições do usuário, valida as ações, aciona a lógica necessária e entrega a resposta final ao cliente.

## Front-end
É a camada visual e interativa da aplicação, onde o usuário navega e consome o produto. É inteiramente focado em UI (Interface do Usuário) e UX (Experiência do Usuário). Como roda direto no navegador do cliente, seus arquivos de apresentação são públicos e podem ser inspecionados (pela tecla F12).



## Pacotes 
  Os Pacotes são blocos de código prontos criados para facilitar tarefas comuns, e já os Gerenciadores de Pacotes ex: npm e pip, eles são os programas que baixam, atualizam e organizam esses pacotes no seu projeto de uma forma automática, e para organizarmos e instalarmos essas ferramentas, usamos os gerenciadores de pacotes.

   CRUD: É o responsável por criar, ler, atualizar e deletar dados de forma padronizada. E essas são as quatro ações fundamentais que a API executa no banco de dados quando o usuário interage com o sistema.
   
   
  Validação: É para checar informações (ex: e-mail ) antes de tentar salvar no banco. E o API ele funciona como um filtro para evitar que dados errados ou quebrados entrem no sistema.


  Autenticação: Ela é quem checa o login e a senha para ter certeza de quem realmente é a pessoa, e garante que só pessoas autorizadas consigam ver e mexer em coisas secretas(pessoais).
  

 Segurança: É o responsável para proteger as informações, ela tranca os dados com (criptografia e tokens) para que ninguém consiga espionar ou roubar as informações enquanto navega pela internet.
 

 Organização: Ela cria endereços organizados e fáceis de achar. E se o sistema precisa mexer nos usuários, ele vai para usuários e se for nos produtos, vai para /produtos.
 
 

  ## Comandos
  

   O Npx (Node Package Executer), é uma ferramenta que executa pacotes diretamente do npm, sem precisar instalá-los de forma fixa no computador. E se o pacote não estiver na máquina, ele abaixa temporariamente, roda e depois apaga.

   Chalk: Ele é usado para estilizar e colorir textos que são exibidos no terminal. Assim facilitando para ver se ocorreu erros e também avisos nos registro do Back-end.

   O CD é um comando que é usado para navegar entre as pastas do computador(entrar nas pastas) e também usado para sair das pastas.
   
   Mkdir é um comando do terminal que é usado para criar uma nova pasta ou diretório aonde você vai guardar os arquivos do seu projeto.

   

  ## Outros comandos: 
  
 npm init -y: Ele cria arquivo package.json, que é a base e o começo do projeto. E o -y serve para aceitar todas as configurações padrão automaticamente, sem fazer perguntas.
 

 npm install <pacote>: Ele baixa e instala um pacote específico no projeto, guardando os arquivos na pasta node_modules e salvando o nome dele no package.json.
 

npm update: Atualiza os pacotes instalados no projeto para as suas versões mais recentes (package.json).


npm start: Executa o comando ou a script principal do projeto que foi definido dentro do arquivo package.json (usado para rodar e ligar a aplicação).


npm i figlet: Ele baixa e instala o pacote Figlet no projeto e serve para criar títulos e também letreiros estilizados e com caracteres no terminal, assim deixando o projeto mais bonito e profissional.
