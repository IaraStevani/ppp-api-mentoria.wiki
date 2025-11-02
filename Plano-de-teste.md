## Plano e Estratégia de Testes Adaptada para a API de Risco de Saúde

### 1. Épico e Estimativa Geral de Esforço em Testes
Calcular o risco de um paciente desenvolver uma condição de saúde (ex: diabetes, risco cardiovascular), com base em dados de entrada (idade, IMC, pressão) - Estimativa difícil

### 2. User Stories e Estimativa de Esforço em Testes
* US01 - POST /registrar - 6 horas
* US02 - POST /login - 6 horas
* US03 - POST /pacientes - 4 horas
* US04 - GET /pacientes,3 horas
* US05 - GET /pacientes/{id} - 2 horas
* US06 - PUT /pacientes/{id} - 3 horas
* US07 - POST /pacientes/{id}/risco - 18 horas
* US08 - GET /historico - 6 horas

### 3 - Condições de Testes - (Heurística VADER - Escrita em 2016 por Stuart Ashman)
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


### 4. Missões de Testes Exploratórios
* Missão 1: Fazer uso da Heurística VADER, Escrita em 2016 por Stuart Ashman, para testar Verbs, Authentication/Authorization, DATA , Erros  e Responsiveness na API Rest.

### 5. Testes não - funcionais
* Testes de performance: Medir o tempo de resposta das páginas principais (login, cadastro de paciente, consulta de histórico).






