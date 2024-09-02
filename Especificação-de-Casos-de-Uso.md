<html>
    <body>
        <!--StartFragment-->
        <div class="markdown-heading">
            <h3 class="heading-element">UC-01: Login no sistema</h3>
            <a id="user-content-uc-01-login-no-sistema" class="anchor" aria-label="Permalink: UC-01: Login no sistema" href="#uc-01-login-no-sistema">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que um usuário autenticado acesse o sistema fornecendo suas credenciais (e-mail e senha).</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>
                        - O usuário deve possuir cadastrado no sistema.<br />
                        - O servidor deve estar disponível para login.
                    </td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>- O usuário é autenticado e ganha acesso às funcionalidades do sistema.<br /></td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de login do sistema.<br />
                        2. O sistema apresenta os campos para inserção de e-mail e senha.<br />
                        3. O sistema valida as credenciais fornecidas.<br />
                        4. Se as credenciais estiverem corretas, o sistema autentica o usuário e redireciona para a página inicial ou dashboard.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>
                        1. O usuário opta por fazer login utilizando suas credenciais de uma conta de terceiros (ex.: Google, Facebook).<br />
                        1.1. O sistema redireciona o usuário para a página de autenticação da plataforma escolhida.<br />
                        1.2. Após a autenticação bem-sucedida na plataforma externa, o sistema autentica o usuário e redireciona para a página inicial
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>
                        1. Se as credenciais fornecidas estiverem incorretas, o sistema exibe uma mensagem de erro indicando que o e-mail ou a senha estão inválidos.<br />
                        1.1. O sistema oferece ao usuário a opção de tentar novamente ou de recuperar a senha.<br />
                        2. Se o usuário esquecer a senha, ele pode clicar em "Esqueci minha senha" e seguir o fluxo de recuperação.
                    </td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-02: Cadastrar Cliente</h3>
            <a id="user-content-uc-02-cadastrar-no-sistema" class="anchor" aria-label="Permalink: UC-02: Cadastrar no sistema" href="#uc-02-cadastrar-no-sistema">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que um novo usuário se cadastre no sistema fornecendo suas informações.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O sistema está disponível para cadastro.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>O usuário é cadastrado no sistema e pode logar.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de cadastro do sistema.<br />
                        2. O sistema apresenta os campos para o usuário inserir suas informações (nome, e-mail, senha, documento).<br />
                        3. O sistema valida as informações inseridas.<br />
                        4. Se as informações estiverem corretas, o sistema cria uma nova conta de usuário e exibe uma mensagem de sucesso.<br />
                        5. O usuário é redirecionado para a página de login.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>
                        1. O usuário opta por fazer cadastro usando suas credenciais da conta do Google ou outra plataforma.<br />
                        2. Após o cadastro bem-sucedido, o sistema redireciona o usuário de volta para o aplicativo.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>
                        1. Se as informações fornecidas estiverem incorretas ou incompletas, o sistema exibe uma mensagem de erro indicando os campos que precisam ser corrigidos.<br />
                        1.1. O sistema oferece ao usuário a opção de tentar novamente ou de redefinir as informações.
                    </td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-03: Consultar OC</h3>
            <a id="user-content-uc-03-consultar-oc" class="anchor" aria-label="Permalink: UC-03: Consultar OC" href="#uc-03-consultar-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário consulte as ordens de compra registradas no sistema.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado no sistema e ter realizado ordens de compra previamente.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>O usuário visualiza a lista de ordens de compra (OC) registradas.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de consulta de OC.<br />
                        2. O sistema exibe as OC registradas.<br />
                        3. O usuário pode selecionar uma OC específica para ver detalhes adicionais.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se não houver OC registrada no sistema, o sistema exibe uma mensagem informando que não há registros disponíveis.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-03: Permitir o envio de ordem de compra (OC)</h3>
            <a id="user-content-uc-04-permitir-o-envio-de-oc" class="anchor" aria-label="Permalink: UC-04: Permitir o envio de OC" href="#uc-04-permitir-o-envio-de-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário envie uma nova ordem de compra (OC) no sistema.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado no sistema.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>A nova OC é registrada no sistema e fica pronta para execução.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de envio de OC.<br />
                        2. O sistema exibe um formulário para o envio de OC.<br />
                        3. O usuário preenche os campos obrigatórios.<br />
                        4. O sistema registra a OC e exibe uma confirmação de sucesso.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se houver erros nas informações fornecidas, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-05: Modificação da ordem de compra</h3>
            <a id="user-content-uc-05-modificar-oc" class="anchor" aria-label="Permalink: UC-05: Modificar OC" href="#uc-05-modificar-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário modifique uma ordem de compra existente.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado e autorizado a modificar OC. A OC deve estar em um estado que permita modificações (não executada).</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>A OC é atualizada com as novas informações fornecidas pelo usuário.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de consulta de OC.<br />
                        2. O sistema exibe as OC disponíveis.<br />
                        3. O usuário seleciona a OC que deseja modificar.<br />
                        4. O sistema exibe um formulário com as informações atuais da OC.<br />
                        5. O usuário edita os campos desejados<br />
                        6. O sistema atualiza a OC e exibe uma mensagem de confirmação.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se a OC não puder ser modificada (por erro do sistema ou qualquer motivo que seja), o sistema exibe uma mensagem informando que a modificação não é permitida.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-08: Permitir o envio de OC por gatilho</h3>
            <a id="user-content-uc-06-permitir-o-envio-de-oc-por-gatilho" class="anchor" aria-label="Permalink: UC-06: Permitir o envio de OC por gatilho" href="#uc-06-permitir-o-envio-de-oc-por-gatilho">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário envie uma ordem de compra que será enviada automaticamente quando os gatilhos forem atendidos.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar logado.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>A OC por gatilho é configurada e aguarda os gatilhos para ser enviada.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de envio de OC por gatilho.<br />
                        2. O sistema exibe um formulário para o envio de OC com campos adicionais para a definição dos gatilhos.<br />
                        3. O usuário preenche os campos necessários e define condições do gatilho. <br />
                        6. O sistema registra a OC por gatilho e exibe uma confirmação.<br />
                        6. A OC fica pendente no sistema, aguardando as condições definidas.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se houver erros nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-04: Cancelamento da ordem de compra</h3>
            <a id="user-content-uc-07-cancelar-a-oc" class="anchor" aria-label="Permalink: UC-07: Cancelar a OC" href="#uc-07-cancelar-a-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário cancele uma ordem de compra.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado e autorizado a cancelar OC. A OC deve estar em um estado que permita o cancelamento.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>A OC é cancelada e removida da lista de OC ativas.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário acessa a página de consulta de OC.<br />
                        2. O sistema exibe as OCs.<br />
                        3. O usuário seleciona a OC que deseja cancelar.<br />
                        4. O sistema cancela a OC e exibe uma mensagem de confirmação.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>
                        1. O usuário pode optar por não cancelar a OC após visualizar a confirmação.<br />
                        1.1. O sistema mantém a OC original e retorna para a lista de OC.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se a OC não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-06: Permitir consulta de status da OC</h3>
            <a id="user-content-uc-08-permitir-consulta-de-status-da-oc" class="anchor" aria-label="Permalink: UC-08: Permitir consulta de status da OC" href="#uc-08-permitir-consulta-de-status-da-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário consulte o status de uma ordem de compra.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar autenticado no sistema.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>O usuário visualiza o status atual da OC consultada.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário acessa a página de consulta de OC.<br />
                        2. O sistema exibe as OC registradas.<br />
                        3. O sistema exibe o status atual da OC (ex.: pendente, executada, cancelada).
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se não houver OC registrada no sistema, o sistema mostra uma mensagem informando que não há registros.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-07: Consultar histórico de OC</h3>
            <a id="user-content-uc-09-consultar-histórico-de-oc" class="anchor" aria-label="Permalink: UC-09: Consultar histórico de OC" href="#uc-09-consultar-histórico-de-oc">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th><strong>Aspecto</strong></th>
                    <th><strong>Descrição</strong></th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário consulte o histórico de OC registradas no sistema.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado no sistema e ter realizado OCs previamente.</td>
                </tr>
                <tr>
                    <td><strong>Pós-Condição</strong></td>
                    <td>O usuário visualiza o histórico de OC registradas.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O sistema exibe o histórico das OC registradas.<br />
                        2. O sistema exibe os detalhes da OC selecionada.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>Não há.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se não houver OC no histórico, o sistema exibe uma mensagem informando que não há registros.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-10: Gerenciar acessos e usuários da plataforma</h3>
            <a id="user-content-uc-10-gerenciar-acessos-e-usuários-da-plataforma" class="anchor" aria-label="Permalink: UC-10: Gerenciar acessos e usuários da plataforma" href="#uc-10-gerenciar-acessos-e-usuários-da-plataforma">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que a equipe de suporte gerencie os acessos e usuários da plataforma.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário e Suporte</td>
                </tr>
                <tr>
                    <td><strong>Pré-condições</strong></td>
                    <td>O usuário deve estar autenticado como administrador do sistema.</td>
                </tr>
                <tr>
                    <td><strong>Pós-condições</strong></td>
                    <td>As mudanças nos acessos e usuários são aplicadas conforme as ações do administrador.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O administrador acessa a página de gerenciamento de usuários.<br />
                        2. O sistema exibe a lista de usuários cadastrados e suas permissões.<br />
                        3. O administrador seleciona a ação desejada (criar, modificar, remover).<br />
                        4. O sistema exibe um formulário ou confirmação, dependendo da ação escolhida.<br />
                        5. O administrador preenche os campos necessários ou confirma a ação.<br />
                        6. O sistema aplica as mudanças e exibe uma mensagem de confirmação.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo Alternativo</strong></td>
                    <td>
                        1. O administrador pode optar por não realizar a ação.<br />
                        2. O sistema não aplica as mudanças.<br />
                        3. O administrador é retornado para a visão de lista de usuários.
                    </td>
                </tr>
                <tr>
                    <td><strong>Fluxo de Exceção</strong></td>
                    <td>1. Se ocorrer um erro durante a ação (por exemplo, o usuário já existe ou não pode ser removido), o sistema exibe uma mensagem de erro e permite que o administrador altere as informações ou cancele a ação.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-11: Consultar valores de abertura, fechamento, máxima e mínima diária</h3>
            <a
                id="user-content-uc-11-consultar-métricas-de-abertura-fechamento-máxima-e-mínima-diária"
                class="anchor"
                aria-label="Permalink: UC-11: Consultar métricas de abertura, fechamento, máxima e mínima diária"
                href="#uc-11-consultar-métricas-de-abertura-fechamento-máxima-e-mínima-diária"
            >
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário consulte as métricas diárias de ações, como preço de abertura, fechamento, máxima e mínima.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário e B3</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado no sistema.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>O usuário visualiza as métricas diárias das ações consultadas.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário seleciona a ação e intervalo de data.<br />
                        2. O sistema exibe as métricas diárias da ação selecionada (abertura, fechamento, máxima, mínima) segundo dados fornecidos pela <strong>B3</strong>.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Não há.</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se não houver dados para a ação selecionada, o sistema exibe uma mensagem informando que não há métricas.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-15: Cotação das ações em carteira</h3>
            <a id="user-content-uc-12-cotar-ações-em-carteira" class="anchor" aria-label="Permalink: UC-12: Cotar ações em carteira" href="#uc-12-cotar-ações-em-carteira">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário obtenha cotações atualizadas das ações em sua carteira.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário e B3</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado no sistema e ter uma carteira de ações cadastrada.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>O usuário visualiza as cotações atualizadas das ações em sua carteira.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O sistema exibe a lista de ações presentes na carteira.<br />
                        2. O usuário solicita a cotação atualizada das ações.<br />
                        3. O sistema exibe as cotações atualizadas.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se não houver ações, o sistema exibe uma mensagem informando que a carteira está vazia.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-18: Permitir o envio de ordem de vendas (OV)</h3>
            <a id="user-content-uc-13-efetuar-ov" class="anchor" aria-label="Permalink: UC-13: Efetuar OV" href="#uc-13-efetuar-ov">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário efetue uma ordem de venda (OV) no sistema.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado no sistema.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>A OV é registrada no sistema e fica disponível para execução.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário acessa a página de envio de OV.<br />
                        2. O sistema exibe um formulário para o envio de OV.<br />
                        3. O usuário preenche o formulário.<br />
                        4. Se as informações estiverem corretas, o sistema registra a OV e exibe uma confirmação de sucesso.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Nenhum</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se houver erros nas informações, o sistema exibe um erro e permite que o usuário corrija os dados.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-11: Permitir o envio de OV por gatilho</h3>
            <a id="user-content-uc-14-permitir-o-envio-de-ov-por-gatilho" class="anchor" aria-label="Permalink: UC-14: Permitir o envio de OV por gatilho" href="#uc-14-permitir-o-envio-de-ov-por-gatilho">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário configure uma ordem de venda que será enviada automaticamente quando determinadas condições forem atendidas (gatilhos).</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>A OV por gatilho é configurada e ficará aguardando as condições definidas para ser enviada.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário acessa a página de envio de OV por gatilho.<br />
                        2. O sistema exibe um formulário para o envio de OV com campos adicionais para a definição dos gatilhos.<br />
                        3. O usuário define as condições de gatilho.<br />
                        4. O sistema valida as informações.<br />
                        5. Se as informações estiverem corretas, o sistema registra a OV por gatilho e exibe uma confirmação.<br />
                        6. A OV fica pendente no sistema, aguardando as condições definidas.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Nenhum</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se possuir erros nas informações fornecidas ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-09: Permitir modificação de ordem de vendas (OV)</h3>
            <a id="user-content-uc-15-modificar-ov" class="anchor" aria-label="Permalink: UC-15: Modificar OV" href="#uc-15-modificar-ov">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><strong>Função</strong></td>
                    <td>Permite que o usuário modifique uma OV existente.</td>
                </tr>
                <tr>
                    <td><strong>Atores</strong></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><em>Pré-condições</em>*</td>
                    <td>O usuário deve estar logado e ter uma OV existente para modificar.</td>
                </tr>
                <tr>
                    <td><strong>Pós-condições</strong></td>
                    <td>A OV é atualizada com as novas informações.</td>
                </tr>
                <tr>
                    <td><strong>Fluxo Principal</strong></td>
                    <td>
                        1. O usuário seleciona a OV a ser modificada.<br />
                        2. O usuário altera as informações necessárias.<br />
                        3. O sistema salva as alterações.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>Não há</td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se possuir erros nas informações ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-16: Cancelamento da OV</h3>
            <a id="user-content-uc-16-cancelar-ov" class="anchor" aria-label="Permalink: UC-16: Cancelar OV" href="#uc-16-cancelar-ov">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário cancele uma ordem de venda.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado e a OV deve estar em um estado que permita o cancelamento (não executada).</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>A OV é cancelada e removida.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário acessa a página de consulta de OV.<br />
                        2. O sistema exibe as OV disponíveis.<br />
                        3. O usuário seleciona a OV que deseja cancelar.<br />
                        4. O sistema exibe uma confirmação de cancelamento.<br />
                        5. O usuário confirma o cancelamento.<br />
                        6. O sistema cancela a OV e exibe uma mensagem de confirmação.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>
                        1. O usuário pode optar por não cancelar a OV após visualizar a confirmação.<br />
                        2. O sistema mantém a OV original e retorna para a lista de OVs.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se a OV não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido.</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-12: Permitir consulta de status de OV</h3>
            <a id="user-content-uc-17-permitir-consulta-de-status-de-ov" class="anchor" aria-label="Permalink: UC-17: Permitir consulta de status de OV" href="#uc-17-permitir-consulta-de-status-de-ov">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><em>Função</em></td>
                    <td>Permite que o usuário consulte o status atual de uma OV.</td>
                </tr>
                <tr>
                    <td><em>Atores</em></td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td><em>Pré-condições</em></td>
                    <td>O usuário deve estar logado e ter acesso à OV.</td>
                </tr>
                <tr>
                    <td><em>Pós-condições</em></td>
                    <td>O usuário visualiza o status atual da OV.</td>
                </tr>
                <tr>
                    <td><em>Fluxo Principal</em></td>
                    <td>
                        1. O usuário seleciona a OV para consulta.<br />
                        2. O sistema exibe o status atual da OV.
                    </td>
                </tr>
                <tr>
                    <td><em>Fluxos Alternativos/Exceções</em></td>
                    <td>Não há</td>
                </tr>
            </tbody>
        </table>
        <hr />
        <div class="markdown-heading">
            <h3 class="heading-element">UC-13: Consultar histórico de OV</h3>
            <a id="user-content-uc-18-consultar-histórico-de-ov" class="anchor" aria-label="Permalink: UC-18: Consultar histórico de OV" href="#uc-18-consultar-histórico-de-ov">
                <svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true">
                    <path
                        d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"
                    ></path>
                </svg>
            </a>
        </div>
        <table role="table">
            <thead>
                <tr>
                    <th>Aspecto</th>
                    <th>Descrição</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td>Função</td>
                    <td>Permite que o usuário consulte o histórico de OVs feitas.</td>
                </tr>
                <tr>
                    <td>Atores</td>
                    <td>Usuário</td>
                </tr>
                <tr>
                    <td>Pré-condições</td>
                    <td>O usuário deve estar logado no sistema.</td>
                </tr>
                <tr>
                    <td>Pós-Condição</td>
                    <td>O usuário visualiza o histórico de OV registradas.</td>
                </tr>
                <tr>
                    <td>Fluxo Principal</td>
                    <td>
                        1. O usuário acessa a página de consulta do histórico de OV.<br />
                        2. O sistema exibe o histórico das OV registradas.<br />
                        3. O usuário pode selecionar uma OV específica para ver detalhes adicionais.<br />
                        4. O sistema exibe os detalhes da OV selecionada.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo Alternativo</td>
                    <td>
                        1. O usuário pode usar filtros de busca para encontrar uma OV específica no histórico.<br />
                        2. O sistema exibe as OV filtradas de acordo com os critérios de busca do usuário.
                    </td>
                </tr>
                <tr>
                    <td>Fluxo de Exceção</td>
                    <td>1. Se não houver OV registrada no histórico, o sistema exibe uma mensagem informando que não há registros disponíveis.</td>
                </tr>
            </tbody>
        </table>

        <!--EndFragment-->
    </body>
</html>
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que um usuário autenticado acesse o sistema fornecendo suas credenciais (e-mail e senha).</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>
                - O usuário deve possuir cadastrado no sistema.<br />
                - O servidor deve estar disponível para login.
            </td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>- O usuário é autenticado e ganha acesso às funcionalidades do sistema.<br /></td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de login do sistema.<br />
                2. O sistema apresenta os campos para inserção de e-mail e senha.<br />
                3. O sistema valida as credenciais fornecidas.<br />
                4. Se as credenciais estiverem corretas, o sistema autentica o usuário e redireciona para a página inicial ou dashboard.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>
                1. O usuário opta por fazer login utilizando suas credenciais de uma conta de terceiros (ex.: Google, Facebook).<br />
                1.1. O sistema redireciona o usuário para a página de autenticação da plataforma escolhida.<br />
                1.2. Após a autenticação bem-sucedida na plataforma externa, o sistema autentica o usuário e redireciona para a página inicial
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>
                1. Se as credenciais fornecidas estiverem incorretas, o sistema exibe uma mensagem de erro indicando que o e-mail ou a senha estão inválidos.<br />
                1.1. O sistema oferece ao usuário a opção de tentar novamente ou de recuperar a senha.<br />
                2. Se o usuário esquecer a senha, ele pode clicar em "Esqueci minha senha" e seguir o fluxo de recuperação.
            </td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que um novo usuário se cadastre no sistema fornecendo suas informações.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O sistema está disponível para cadastro.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>O usuário é cadastrado no sistema e pode logar.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de cadastro do sistema.<br />
                2. O sistema apresenta os campos para o usuário inserir suas informações (nome, e-mail, senha, documento).<br />
                3. O sistema valida as informações inseridas.<br />
                4. Se as informações estiverem corretas, o sistema cria uma nova conta de usuário e exibe uma mensagem de sucesso.<br />
                5. O usuário é redirecionado para a página de login.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>
                1. O usuário opta por fazer cadastro usando suas credenciais da conta do Google ou outra plataforma.<br />
                2. Após o cadastro bem-sucedido, o sistema redireciona o usuário de volta para o aplicativo.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>
                1. Se as informações fornecidas estiverem incorretas ou incompletas, o sistema exibe uma mensagem de erro indicando os campos que precisam ser corrigidos.<br />
                1.1. O sistema oferece ao usuário a opção de tentar novamente ou de redefinir as informações.
            </td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário consulte as ordens de compra registradas no sistema.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado no sistema e ter realizado ordens de compra previamente.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>O usuário visualiza a lista de ordens de compra (OC) registradas.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de consulta de OC.<br />
                2. O sistema exibe as OC registradas.<br />
                3. O usuário pode selecionar uma OC específica para ver detalhes adicionais.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>Não há</td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se não houver OC registrada no sistema, o sistema exibe uma mensagem informando que não há registros disponíveis.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário envie uma nova ordem de compra (OC) no sistema.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado no sistema.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>A nova OC é registrada no sistema e fica pronta para execução.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de envio de OC.<br />
                2. O sistema exibe um formulário para o envio de OC.<br />
                3. O usuário preenche os campos obrigatórios.<br />
                4. O sistema registra a OC e exibe uma confirmação de sucesso.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>Não há</td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se houver erros nas informações fornecidas, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário modifique uma ordem de compra existente.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado e autorizado a modificar OC. A OC deve estar em um estado que permita modificações (não executada).</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>A OC é atualizada com as novas informações fornecidas pelo usuário.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de consulta de OC.<br />
                2. O sistema exibe as OC disponíveis.<br />
                3. O usuário seleciona a OC que deseja modificar.<br />
                4. O sistema exibe um formulário com as informações atuais da OC.<br />
                5. O usuário edita os campos desejados<br />
                6. O sistema atualiza a OC e exibe uma mensagem de confirmação.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>Não há</td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se a OC não puder ser modificada (por erro do sistema ou qualquer motivo que seja), o sistema exibe uma mensagem informando que a modificação não é permitida.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário envie uma ordem de compra que será enviada automaticamente quando os gatilhos forem atendidos.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar logado.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>A OC por gatilho é configurada e aguarda os gatilhos para ser enviada.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de envio de OC por gatilho.<br />
                2. O sistema exibe um formulário para o envio de OC com campos adicionais para a definição dos gatilhos.<br />
                3. O usuário preenche os campos necessários e define condições do gatilho. <br />
                6. O sistema registra a OC por gatilho e exibe uma confirmação.<br />
                6. A OC fica pendente no sistema, aguardando as condições definidas.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>Não há</td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se houver erros nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário corrija os dados.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário cancele uma ordem de compra.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado e autorizado a cancelar OC. A OC deve estar em um estado que permita o cancelamento.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>A OC é cancelada e removida da lista de OC ativas.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário acessa a página de consulta de OC.<br />
                2. O sistema exibe as OCs.<br />
                3. O usuário seleciona a OC que deseja cancelar.<br />
                4. O sistema cancela a OC e exibe uma mensagem de confirmação.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>
                1. O usuário pode optar por não cancelar a OC após visualizar a confirmação.<br />
                1.1. O sistema mantém a OC original e retorna para a lista de OC.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se a OC não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário consulte o status de uma ordem de compra.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar autenticado no sistema.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>O usuário visualiza o status atual da OC consultada.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário acessa a página de consulta de OC.<br />
                2. O sistema exibe as OC registradas.<br />
                3. O sistema exibe o status atual da OC (ex.: pendente, executada, cancelada).
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Não há</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se não houver OC registrada no sistema, o sistema mostra uma mensagem informando que não há registros.</td>
        </tr>
    </tbody>
</table>
<hr />

<table role="table">
    <thead>
        <tr>
            <th><strong>Aspecto</strong></th>
            <th><strong>Descrição</strong></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário consulte o histórico de OC registradas no sistema.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado no sistema e ter realizado OCs previamente.</td>
        </tr>
        <tr>
            <td><strong>Pós-Condição</strong></td>
            <td>O usuário visualiza o histórico de OC registradas.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O sistema exibe o histórico das OC registradas.<br />
                2. O sistema exibe os detalhes da OC selecionada.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>Não há.</td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se não houver OC no histórico, o sistema exibe uma mensagem informando que não há registros.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que a equipe de suporte gerencie os acessos e usuários da plataforma.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário e Suporte</td>
        </tr>
        <tr>
            <td><strong>Pré-condições</strong></td>
            <td>O usuário deve estar autenticado como administrador do sistema.</td>
        </tr>
        <tr>
            <td><strong>Pós-condições</strong></td>
            <td>As mudanças nos acessos e usuários são aplicadas conforme as ações do administrador.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O administrador acessa a página de gerenciamento de usuários.<br />
                2. O sistema exibe a lista de usuários cadastrados e suas permissões.<br />
                3. O administrador seleciona a ação desejada (criar, modificar, remover).<br />
                4. O sistema exibe um formulário ou confirmação, dependendo da ação escolhida.<br />
                5. O administrador preenche os campos necessários ou confirma a ação.<br />
                6. O sistema aplica as mudanças e exibe uma mensagem de confirmação.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo Alternativo</strong></td>
            <td>
                1. O administrador pode optar por não realizar a ação.<br />
                2. O sistema não aplica as mudanças.<br />
                3. O administrador é retornado para a visão de lista de usuários.
            </td>
        </tr>
        <tr>
            <td><strong>Fluxo de Exceção</strong></td>
            <td>1. Se ocorrer um erro durante a ação (por exemplo, o usuário já existe ou não pode ser removido), o sistema exibe uma mensagem de erro e permite que o administrador altere as informações ou cancele a ação.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário consulte as métricas diárias de ações, como preço de abertura, fechamento, máxima e mínima.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário e B3</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado no sistema.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>O usuário visualiza as métricas diárias das ações consultadas.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário seleciona a ação e intervalo de data.<br />
                2. O sistema exibe as métricas diárias da ação selecionada (abertura, fechamento, máxima, mínima) segundo dados fornecidos pela <strong>B3</strong>.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Não há.</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se não houver dados para a ação selecionada, o sistema exibe uma mensagem informando que não há métricas.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário obtenha cotações atualizadas das ações em sua carteira.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário e B3</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado no sistema e ter uma carteira de ações cadastrada.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>O usuário visualiza as cotações atualizadas das ações em sua carteira.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O sistema exibe a lista de ações presentes na carteira.<br />
                2. O usuário solicita a cotação atualizada das ações.<br />
                3. O sistema exibe as cotações atualizadas.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Não há</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se não houver ações, o sistema exibe uma mensagem informando que a carteira está vazia.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário efetue uma ordem de venda (OV) no sistema.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado no sistema.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>A OV é registrada no sistema e fica disponível para execução.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário acessa a página de envio de OV.<br />
                2. O sistema exibe um formulário para o envio de OV.<br />
                3. O usuário preenche o formulário.<br />
                4. Se as informações estiverem corretas, o sistema registra a OV e exibe uma confirmação de sucesso.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Nenhum</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se houver erros nas informações, o sistema exibe um erro e permite que o usuário corrija os dados.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário configure uma ordem de venda que será enviada automaticamente quando determinadas condições forem atendidas (gatilhos).</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>A OV por gatilho é configurada e ficará aguardando as condições definidas para ser enviada.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário acessa a página de envio de OV por gatilho.<br />
                2. O sistema exibe um formulário para o envio de OV com campos adicionais para a definição dos gatilhos.<br />
                3. O usuário define as condições de gatilho.<br />
                4. O sistema valida as informações.<br />
                5. Se as informações estiverem corretas, o sistema registra a OV por gatilho e exibe uma confirmação.<br />
                6. A OV fica pendente no sistema, aguardando as condições definidas.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Nenhum</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se possuir erros nas informações fornecidas ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><strong>Função</strong></td>
            <td>Permite que o usuário modifique uma OV existente.</td>
        </tr>
        <tr>
            <td><strong>Atores</strong></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><em>Pré-condições</em>*</td>
            <td>O usuário deve estar logado e ter uma OV existente para modificar.</td>
        </tr>
        <tr>
            <td><strong>Pós-condições</strong></td>
            <td>A OV é atualizada com as novas informações.</td>
        </tr>
        <tr>
            <td><strong>Fluxo Principal</strong></td>
            <td>
                1. O usuário seleciona a OV a ser modificada.<br />
                2. O usuário altera as informações necessárias.<br />
                3. O sistema salva as alterações.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>Não há</td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se possuir erros nas informações ou nas condições de gatilho, o sistema exibe uma mensagem de erro e permite que o usuário as corrija.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário cancele uma ordem de venda.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado e a OV deve estar em um estado que permita o cancelamento (não executada).</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>A OV é cancelada e removida.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário acessa a página de consulta de OV.<br />
                2. O sistema exibe as OV disponíveis.<br />
                3. O usuário seleciona a OV que deseja cancelar.<br />
                4. O sistema exibe uma confirmação de cancelamento.<br />
                5. O usuário confirma o cancelamento.<br />
                6. O sistema cancela a OV e exibe uma mensagem de confirmação.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>
                1. O usuário pode optar por não cancelar a OV após visualizar a confirmação.<br />
                2. O sistema mantém a OV original e retorna para a lista de OVs.
            </td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se a OV não puder ser cancelada (por exemplo, já foi executada), o sistema exibe uma mensagem informando que o cancelamento não é permitido.</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><em>Função</em></td>
            <td>Permite que o usuário consulte o status atual de uma OV.</td>
        </tr>
        <tr>
            <td><em>Atores</em></td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td><em>Pré-condições</em></td>
            <td>O usuário deve estar logado e ter acesso à OV.</td>
        </tr>
        <tr>
            <td><em>Pós-condições</em></td>
            <td>O usuário visualiza o status atual da OV.</td>
        </tr>
        <tr>
            <td><em>Fluxo Principal</em></td>
            <td>
                1. O usuário seleciona a OV para consulta.<br />
                2. O sistema exibe o status atual da OV.
            </td>
        </tr>
        <tr>
            <td><em>Fluxos Alternativos/Exceções</em></td>
            <td>Não há</td>
        </tr>
    </tbody>
</table>
<hr />
<table role="table">
    <thead>
        <tr>
            <th>Aspecto</th>
            <th>Descrição</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Função</td>
            <td>Permite que o usuário consulte o histórico de OVs feitas.</td>
        </tr>
        <tr>
            <td>Atores</td>
            <td>Usuário</td>
        </tr>
        <tr>
            <td>Pré-condições</td>
            <td>O usuário deve estar logado no sistema.</td>
        </tr>
        <tr>
            <td>Pós-Condição</td>
            <td>O usuário visualiza o histórico de OV registradas.</td>
        </tr>
        <tr>
            <td>Fluxo Principal</td>
            <td>
                1. O usuário acessa a página de consulta do histórico de OV.<br />
                2. O sistema exibe o histórico das OV registradas.<br />
                3. O usuário pode selecionar uma OV específica para ver detalhes adicionais.<br />
                4. O sistema exibe os detalhes da OV selecionada.
            </td>
        </tr>
        <tr>
            <td>Fluxo Alternativo</td>
            <td>
                1. O usuário pode usar filtros de busca para encontrar uma OV específica no histórico.<br />
                2. O sistema exibe as OV filtradas de acordo com os critérios de busca do usuário.
            </td>
        </tr>
        <tr>
            <td>Fluxo de Exceção</td>
            <td>1. Se não houver OV registrada no histórico, o sistema exibe uma mensagem informando que não há registros disponíveis.</td>
        </tr>
    </tbody>
</table>
