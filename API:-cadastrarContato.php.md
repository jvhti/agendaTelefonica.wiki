# API: cadastrarContato.php

Está função da API requer os seguintes valores pelo metodo **POST**:   
* Nome [_nome_] 
* Função [_function_]  (Salvar ou Editar)    
* Sobrenome [_sobrenome_]   
* Foto [_foto_]   
* E-mail [_email_]   
* Telefones [_telefones_]   
* Estado [_estado_]   
* Cidade [_cidade_]   
* Endereço [_endereco_]   
* Bairro [_bairro_]    
* Notas [_notas_]    

## Retorno:    
A função irá retornar, no formato padrão, os seguintes valores:    
* 0 - Cadastrado com sucesso   
* 1 - Erro MySQL   
* 2 - Usuário não logado   
* 3 - ID do contato não especificado.   
* 4 - Contato não é do Usuário ou não existe.   
   
### Erros MySQL comuns:   
Caso algum erro MySQL aconteça, irá retornar o erro MySQL (**error**) e o codigo (**error_cod**).    

* xxx - Nenhum até o momento