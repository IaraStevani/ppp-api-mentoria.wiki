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

### 3 - Condições de Testes - 


### 4. Missões de Testes Exploratórios
* Missão 1: Fazer uso da Heurística VADER, Escrita em 2016 por Stuart Ashman, para testar Verbs, Authentication/Authorization, DATA , Erros  e Responsiveness na API Rest.

### 5. Testes não - funcionais
* Testes de performance: Medir o tempo de resposta das páginas principais (login, cadastro de paciente, consulta de histórico).






