<html>
<body>
<!--StartFragment-->
<table role="table">
--
  | <thead>
  | <tr>
  | <th><strong>Aspecto</strong></th>
  | <th><strong>Descrição</strong></th>
  | </tr>
  | </thead>
  | <tbody>
  | <tr>
  | <td><strong>Função</strong></td>
  | <td>Permite que um usuário autenticado acesse o sistema fornecendo suas credenciais (e-mail e senha).</td>
  | </tr>
  | <tr>
  | <td><strong>Atores</strong></td>
  | <td>Usuário</td>
  | </tr>
  | <tr>
  | <td><strong>Pré-condições</strong></td>
  | <td>- O usuário deve possuir cadastrado no sistema.<br>- O servidor deve estar disponível para login.</td>
  | </tr>
  | <tr>
  | <td><strong>Pós-Condição</strong></td>
  | <td>- O usuário é autenticado e ganha acesso às funcionalidades do sistema.<br>
  | </td>
  | </tr>
  | <tr>
  | <td><strong>Fluxo Principal</strong></td>
  | <td>1. O usuário acessa a página de login do sistema.<br>2. O sistema apresenta os campos para inserção de e-mail e senha.<br>3. O sistema valida as credenciais fornecidas.<br>4. Se as credenciais estiverem corretas, o sistema autentica o usuário e redireciona para a página inicial ou dashboard.</td>
  | </tr>
  | <tr>
  | <td><strong>Fluxo Alternativo</strong></td>
  | <td>1. O usuário opta por fazer login utilizando suas credenciais de uma conta de terceiros (ex.: Google, Facebook).<br>1.1. O sistema redireciona o usuário para a página de autenticação da plataforma escolhida.<br>1.2. Após a autenticação bem-sucedida na plataforma externa, o sistema autentica o usuário e redireciona para a página inicial</td>
  | </tr>
  | <tr>
  | <td><strong>Fluxo de Exceção</strong></td>
  | <td>1. Se as credenciais fornecidas estiverem incorretas, o sistema exibe uma mensagem de erro indicando que o e-mail ou a senha estão inválidos.<br>1.1. O sistema oferece ao usuário a opção de tentar novamente ou de recuperar a senha.<br>2. Se o usuário esquecer a senha, ele pode clicar em "Esqueci minha senha" e seguir o fluxo de recuperação.</td>
  | </tr>
  | </tbody>
  | </table>
  | <hr>

<!--EndFragment-->
</body>
</html>