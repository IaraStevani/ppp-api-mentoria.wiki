## Heurística VADER - Escrita em 2016 por Stuart Ashman

US01 - POST /registrar
* CT1 - Verbs: O verbo POST deve permitir registrar usuário médico ou paciente
* CT2 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT3 - Erros: Verificar retorno status code 200 (sucesso) / 400 (dados inválidos)
* CT4 - VADER: Verificar tempo de resposta ao registrar usuário

US02 - POST /login
* CT1 - Verbs: O verbo POST deve permitir realizar login
* CT2 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT3 - Erros: Verificar retorno status code 200 (sucesso) / 400 (dados inválidos)
* CT4 - VADER: Verificar tempo de resposta ao realizar login

US03 - POST /pacientes
* CT1 - Verbs: O verbo POST deve permitir realizar login
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por médico
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 201 (sucesso) / 400 (dados inválidos) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a médicos)
* CT4 - VADER: Verificar tempo de resposta ao registrar paciente

US04 - GET /pacientes
* CT1 - Verbs: O verbo GET deve permitir buscar pacientes
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por médico
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 200 (sucesso) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a médicos)
* CT4 - VADER: Verificar tempo de resposta ao buscar pacientes

US05 - GET /pacientes/{id}
* CT1 - Verbs: O verbo GET deve permitir buscar paciente
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por médico
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 200 (sucesso) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a médicos) / 404 (Paciente não encontrado)
* CT4 - VADER: Verificar tempo de resposta ao buscar paciente por ID

US06 - PUT /pacientes/{id}
* CT1 - Verbs: O verbo PUT deve permitir atualizar dados do paciente
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por médico
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 200 (sucesso) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a médicos) / 404 (Paciente não encontrado)
* CT4 - VADER: Verificar tempo de resposta ao atualizar dados do paciente

US07 - POST /pacientes/{id}/risco
* CT1 - Verbs: O verbo POST deve permitir calcular risco e registrar histórico
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por médico
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 200 (sucesso) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a médicos) / 404 (Paciente não encontrado)
* CT4 - VADER: Verificar tempo de resposta ao calcular risco e registrar histórico

US08 - GET /historico 
* CT1 - Verbs: O verbo GET deve permitir buscar histórico do paciente
* CT2 - Authentication testar sem enviar o token, invalido ou expirado. Authorization verificar acesso permitido apenas por paciente
* CT3 - DATA : Mandar string em campo INT e vice-versa. Verificar se não tem dado a mais ou faltando do que consta na especificação da API (swagger)
* CT4 - Erros: Verificar retorno status code 200 (sucesso) / 401 (Token não fornecido ou inválido / 403 (Acesso restrito a paciente)
* CT4 - VADER: Verificar tempo de resposta ao  buscar histórico do paciente