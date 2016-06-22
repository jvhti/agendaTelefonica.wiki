# API: deletarContato.php

Está função da API requer os seguintes valores pelo metodo **GET**:   
* ID do Contato [_cont_id_]   


## Retorno:    
A função irá retornar, no formato padrão, os seguintes valores:    
* 0 - Cadastrado com sucesso   
* 1 - Erro MySQL   
* 2 - Usuário não logado   
* 3 - O contato não existe ou não é do usuário.
* 4 - ID do contato não enviado.

   
### Erros MySQL comuns:   
Caso algum erro MySQL aconteça, irá retornar o erro MySQL (**error**) e o codigo (**error_cod**).    

* xxx - Nenhum até o momento