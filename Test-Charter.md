## Test Charters para a API de Risco de Saúde

### US01 - POST /registrar
* Explore o processo de registro de usuários 
* Com diferentes tipos de usuário (medico, paciente) 
* Para descobrir se a API lida corretamente com as regras de validação e restrições de campos obrigatórios.

### US02 - POST /login
* Explore o processo de login de usuário 
* Com credenciais válidas e inválidas 
* Para descobrir se o sistema de autenticação gera o token JWT corretamente e se os códigos de erro (401) são retornados apropriadamente.

### US03 - POST /pacientes
* Explore a criação de um novo paciente 
* Com o token de um médico e dados extremos (idade, imc, pressão) 
* Para descobrir se a restrição de acesso a médicos está funcionando e se há validação de limites para os dados clínicos.

### US04 - GET /pacientes
* Explore a busca de todos os pacientes 
* Com tokens de diferentes tipos de usuário (médico e paciente) 
* Para descobrir se apenas o médico tem permissão para visualizar a lista completa e se a lista é formatada corretamente.

### US05 - GET /pacientes/{id}
* Explore a visualização de um paciente específico 
* Com IDs válidos e inválidos 
* Para descobrir se as permissões de acesso (apenas médico) são aplicadas e se o status 404 Not Found é retornado corretamente.

### US06 - PUT /pacientes/{id}
* Explore a atualização dos dados de um paciente 
* Com tokens de médico e paciente, e valores nulos ou de tipo incorreto 
* Para descobrir se apenas o médico pode alterar os dados.

### US07 - POST /pacientes/{id}/risco
* Explore o cálculo e registro do risco de saúde 
* Com pacientes que se enquadrem nos critérios de risco ALTO, MODERADO e BAIXO 
* Para descobrir se o algoritmo de cálculo está funcionando conforme o esperado e se o histórico é salvo corretamente.

### US08 - GET /historico
* Explore a visualização do histórico de risco 
* Com tokens de paciente e médico 
* Para descobrir se a restrição de acesso a pacientes está funcionando e se o histórico retornado pertence apenas ao usuário logado.