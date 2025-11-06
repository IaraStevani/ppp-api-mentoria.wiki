## Requisitos Funcionais

### RF: Autenticação JWT
* Todas as rotas protegidas exigem autenticação via token JWT (bearer).

### RF: Cadastro e Login
* POST /registrar: Cadastro de usuário (médico ou paciente).
* POST /login: Login de usuário, retorna token JWT.

### RF: Paciente
* POST /pacientes: Cadastro de paciente (apenas médico).
* GET /pacientes: Listagem de pacientes (apenas médico).
* GET /pacientes/{id}: Buscar paciente por ID (apenas médico).
* PUT /pacientes/{id}: Atualizar dados do paciente (apenas médico).

### RF: Risco de Saúde
* POST /pacientes/{id}/risco: Calcula risco e registra histórico (apenas médico).
* Riscos possíveis: ALTO, MODERADO, BAIXO (baseado em idade, IMC, pressão).

### RF: Histórico
* GET /historico: Buscar histórico do paciente (apenas paciente).

### RF: Validações e Respostas
* Validação de dados obrigatórios.
* Respostas apropriadas para sucesso (200, 201), erro de validação (400), autenticação (401), autorização (403), e não encontrado (404).

## Requisitos Não Funcionais

### RNF: Performance
* Testes de carga simulam múltiplos usuários.
* Thresholds de performance:
* 90% das requisições devem responder em menos de 10ms.
* Nenhuma requisição pode ultrapassar 10ms.
* Taxa de erro menor que 1%.

### RNF: Segurança
* Uso obrigatório de autenticação JWT.
* Restrições de acesso por tipo de usuário (médico/paciente).

### RNF: Confiabilidade
* Testes automatizados para os endpoints principais (login, cadastro, cálculo de risco, histórico).
* Validação de respostas e status HTTP.


### RNF: Padronização
* Uso de JSON para requisições e respostas.