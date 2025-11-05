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

### 3 - Condições de Testes e Camada (API)
US01 - Registrar usuário
* CT1 - Registrar usuário com dados válidos deve criar novo usuário com sucesso
* CT2 - Registrar usuário com campos obrigatórios ausentes deve retornar erro de validação

US02 - Login
* CT1 - Login com credenciais corretas deve permitir o acesso
* CT2 - Login com senha incorreta deve negar acesso e retornar mensagem de erro
* CT3 - Login com usuário inexistente deve retornar erro de usuário não encontrado

US03 - Registrar paciente (apenas médico)
* CT1 - Registrar paciente com dados válidos e token de médico deve criar paciente com sucesso
* CT2 - Registrar paciente sem token deve retornar erro de autenticação
* CT3 - Registrar paciente com token de paciente deve retornar erro de permissão
* CT4 - Registrar paciente com dados inválidos deve retornar erro de validação

US04 - Buscar pacientes (apenas médico)
* CT1 - Buscar pacientes com token de médico deve retornar lista de pacientes
* CT2 - Buscar pacientes sem token deve retornar erro de autenticação
* CT3 - Buscar pacientes com token de paciente deve retornar erro de permissão

US05 - Buscar paciente por ID (apenas médico)
* CT1 - Buscar paciente existente com token de médico deve retornar dados do paciente
* CT2 - Buscar paciente inexistente deve retornar erro de não encontrado
* CT3 - Buscar paciente sem token deve retornar erro de autenticação
* CT4 - Buscar paciente com token de paciente deve retornar erro de permissão

US06 - Atualizar paciente (apenas médico)
* CT1 - Atualizar paciente existente com dados válidos e token de médico deve atualizar com sucesso
* CT2 - Atualizar paciente inexistente deve retornar erro de não encontrado
* CT3 - Atualizar paciente sem token deve retornar erro de autenticação
* CT4 - Atualizar paciente com token de paciente deve retornar erro de permissão

US07 - Calcular risco e registrar histórico (apenas médico)
* CT1 - Calcular risco de paciente existente com token de médico deve registrar histórico com sucesso
* CT2 - Calcular risco de paciente inexistente deve retornar erro de não encontrado
* CT3 - Calcular risco sem token deve retornar erro de autenticação
* CT4 - Calcular risco com token de paciente deve retornar erro de permissão

US08 - Buscar histórico do paciente (apenas paciente)
* CT1 - Buscar histórico com token de paciente deve retornar histórico do paciente
* CT2 - Buscar histórico sem token deve retornar erro de autenticação
* CT3 - Buscar histórico com token de médico deve retornar erro de permissão 


### 4. Missões de Testes Exploratórios
* Missão 1: Fazer uso da Heurística VADER, Escrita em 2016 por Stuart Ashman, para testar Verbs, Authentication/Authorization, DATA , Erros  e Responsiveness na API Rest.

### 5. Testes não - funcionais
* Testes de performance: Medir o tempo de resposta das páginas principais (login, cadastro de paciente, consulta de histórico).

### 6. Automação de teste
- Testes de API automatizados com mocha, chai e supertest
- Testes de performance automatizados com k6

### 7. Mapeamento dos dados de teste
- Swagger: resources\swagger.json

### 8. Defeitos conhecidos
ID 1 - Relatório de Bug: Autenticação Incorreta Exigida nos Endpoints de Registro e Login (Swagger)






