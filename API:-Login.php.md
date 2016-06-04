# API: Login.php

Está função da API requer os seguintes valores pelo metodo **POST**:   
* E-mail [_email_in_]   
* Senha [_password_in_]    
Caso o login seja realizado com sucesso será iniciado uma **SESSION** com o email logado ($_SESSION['email']).

## Retorno:    
A função irá retornar, no formato padrão, os seguintes valores:    
* 0 - Logado com sucesso   
* 1 - Erro MySQL   
* 2 - O Usuário já está logado (já existe uma session)   
* 3 - Login ou senha incorretos
   
Caso algum erro MySQL aconteça, irá retornar o erro MySQL (**error**) e o codigo (**error_cod**).    