- Por padrão o usuário login = FOLHAADM, senha=FOLHACLI estará criado.
- Somente usuário conectado e administrador pode criar outro usuário.
- Permite alteração da senha do usuário conectado.
- Em caso de perca da senha do usuário FOLHAADM, é possível resetar, inserindo login= FOLHARESET, senha=FOLHARESET.
- Usuário sem funcionário é considerado ADM.
- Usuários ADM, podem:
   - Cadastrar outros usuários, alterar os seus dados.

Fluxo principal login
- Pessoa acessa pagina principal
- Pessoa informa o login e senha
- Pessoa e redirecionada para o dashboard

Fluxo principal logout
- Pessoa clica em "sair".
- Sistema pergunta se tem certeza.
   - Se sim, Sistema faz logout
   - Se não, Sistema ignora.
- Pessoa e redirecionada para a pagina principal

Fluxo principal cadastro
- Pessoa acessa o menu: Cadastros -> Usuário.
- Pessoa e redirecionada para lista de usuários.
   - Pessoa clica em "Novo".
   - Pessoa informa os dados.
   - Pessoa clica em "Salvar".
   - Sistema verifica se os dados estão corretos
      - Se sim, sistema salva usuário e retorna a lista com uma box de mensagem de sucesso.
      - Se não, sistema cria uma box informando o motivo do erro e retorna para o cadastro.

Fluxo principal alteração
- Pessoa acessa o menu: Cadastros -> Usuário.
- Pessoa e redirecionada para lista de usuários.
   - Pessoa clica em "Alterar" ao lado da linha do registro do usuário.
   - Pessoa informa os dados.
   - Pessoa clica em "Salvar".
   - Sistema verifica se os dados estão corretos
      - Se sim, sistema salva usuário e retorna a lista com uma box de mensagem de sucesso.
      - Se não, sistema cria uma box informando o motivo do erro e retorna para o cadastro.

Fluxo principal inativação.
- Pessoa acessa o menu: Cadastros -> Usuário.
- Pessoa e redirecionada para lista de usuários.
   - Pessoa clica em "Inativar"
   - Sistema pergunta se tem certeza.
      - Se sim, Sistema inativa o usuário.
      - Se não, Sistema ignora.

