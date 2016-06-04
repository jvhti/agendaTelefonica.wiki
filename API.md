# API
A API se baseia em requisições RPC (implementação básica). 
Existem diversas funções que podem ser chamadas através de requisições HTTP.  

## Funções/Arquivos
* [cadastrarUsuario.php](https://github.com/jvhti/agendaTelefonica/wiki/API:-cadastrarUsuario.php)
* cadastrarContato.php
* listarContato.php
* excluirContato.php
* [login.php](https://github.com/jvhti/agendaTelefonica/wiki/API:-Login.php)
* logout.php

As funções retornam JSON's estruturados da seguinte forma:  
`{"error": null,"error_cod": null,"return_code": 0}`   
O **valor de error sempre será null** quando não houver nenhum erro.   
   
Cada função/arquivo tem uma lista de retorno, isto é, o que ele vai retornar quando algo acontecer. Porém todos seguem um padrão.   
* **0** - **Função executada com sucesso**   
* **1** - **Erro genérico** (ver documentação específica)   