# API: cadastrarUsuario.php

Está função da API requer os seguintes valores pelo metodo **POST**:   
* Nome [_name_cad_]   
* E-mail [_email_cad_]   
* Sexo [_gender_cad_]   
* Senha [_password_cad_]   
* Confirmação de Senha [_password_cad_conf_]    

## Retorno:    
A função irá retornar, no formato padrão, os seguintes valores:    
* 0 - Cadastrado com sucesso   
* 1 - Erro MySQL   
* 2 - Senha é diferente da confirmação   
   
### Erros MySQL comuns:   
Caso algum erro MySQL aconteça, irá retornar o erro MySQL (**error**) e o codigo (**error_cod**).    

* 1062 - Chave primaria já existe (E-mail já cadastrado)