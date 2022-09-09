## Criação de Usuário
- Um usuário já logado do tipo _INSPETORIA_ entra no painel de criação de Gestores (**/users/gestores**) para cadastrar um _GESTOR_
  - (Alternativamente, pro cadastro de um sub-gestor, um usuário logado do tipo _GESTOR_ entra no painel de criação de Sub-Gestores (**/users/usuarios**) para cadastrar um _GESTOR_SUB_.
- Os seguintes campos são preenchidos para o usuário sendo cadastrado:
  - Nome
  - CPF (deve ser único)
  - E-mail (deve ser único e será usado para o envio e recuperação de senha)
- Caso os campos estejam válidos. O usuário é cadastrado e um novo item é registrado na tabela **Users** com os dados informados.
- Um item também é cadastrado na tabela **PasswordRecovery** com o ID do usuário recém cadastrado, e o campo expirationDate em branco (ou seja, não possui data de expiração).
- Automaticamente, um e-mail éenviado para o e-mail do usuário informado conténdo um link para que o usuário possa definir a sua senha. O link gerado possui a seguinte estrutura: **/auth/definir-senha/$TOKEN**
  - O valor **$TOKEN** é substituido por um JWT gerado pelo backend conténdo apenas o ID do item **PasswordRecovery** cadastrado na etapa anterior como payload.
- O usuário, ao visualizar o seu e-mail, clica no link informado acima e é direcionado para uma página onde pode definir sua senha através de um formulário.
- Ao preencher o formulário e enviar sua senha, o seu Usuário correspondente é atualizado no banco de dados com a senha informada (criptografada etc) e o item do PasswordRecovery que foi gerado é deletado do banco (soft-delete!!!).

### Notas
- Caso o mesmo usuário tente usar o mesmo link de definição de senha uma segunda vez, após já ter definido a sua senha, ele não conseguirá enviar o formulário novamente pois o item do PasswordRecovery (referenciado na payload do JWT do link) já foi removido/invalidado.
- Caso ocorra alguma falha no envio do e-mail, o usuário pode recorrer da seguitne forma:
  1. Acessar a tela de Login do sistema e clicar na opção "RECUPERAR SENHA".
  2. Preencher o seu e-mail e submeter o formulário.
    - Caso realmente exista um usuário com o e-mail informado no formulário, um novo e-mail será disparado para o e-mail informado com um novo link para definição de senha
      - Nota: os links anteriores serão invalidados. Isso é feito deletando todos os outros items de **PasswordRecovery** associados àquele usuário.