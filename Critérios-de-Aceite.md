## Critérios de Aceite - API Rest

US01 - POST /registrar (Registrar usuário: médico ou paciente)
* ✅ Deve validar campos obrigatórios do corpo da requisição (nome, senha, tipo).
* ✅ Deve registrar um novo usuário (médico ou paciente) ao informar dados corretos e retornar 201 (Usuário criado).
* ✅ Deve validar ao informar dados incorretos, ou o campo tipo for diferente de "medico" ou "paciente" e retornar 400 (Dados inválidos).

US02 - POST /login (Login de usuário)
* ✅ Deve autenticar um usuário válido e retornar 200 (Login bem-sucedido) com o Token e o tipo de usuário.
* ✅ Deve retornar 401 (Usuário ou senha inválidos) se o nome ou a senha estiverem incorretos/inválidos.
* ✅ Deve retornar 400 (Usuário ou senha inválidos) se campos obrigatórios (nome, senha) estiverem faltando na requisição.

US03 - POST /pacientes (Registrar paciente)
* ✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
* ✅ Deve registrar um novo Paciente com sucesso e retornar 201 (Paciente criado).
* ✅ Deve validar os campos obrigatórios do paciente, caso não preenchido deve retornar 400 (Nome, idade, IMC e pressão são obrigatórios) .
* ✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.

US04 - GET /pacientes (Buscar lista de pacientes)
✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
✅ Deve retornar 200 (Lista de pacientes) com uma lista de pacientes.
✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.

US05 - GET /pacientes/{id} (Buscar paciente por ID)
✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
✅ Deve retornar 200 (Paciente encontrado) com os dados do Paciente solicitado pelo id.
✅ Deve validar o parâmetro de caminho id como um número inteiro.
✅ Deve retornar 404 (Paciente não encontrado) se o id do paciente não for encontrado.
✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.

US06 - PUT /pacientes/{id} (Atualizar dados do paciente)
✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
✅ Deve atualizar a idade, imc ou pressao de um paciente e retornar 200 (Paciente atualizado).
✅ Deve validar o parâmetro de caminho id como um número inteiro.
✅ Deve validar se os campos de atualização (idade, imc, pressao) são do tipo correto.
✅ Deve retornar 404 (Paciente não encontrado) se o id do paciente não for encontrado.
✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.

US07 - POST /pacientes/{id}/risco (Calcular risco e registrar histórico)
✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
✅ Deve calcular o risco com base nos dados atuais do paciente e retornar 200 (Histórico de risco registrado) com o HistoricoRisco (ALTO/MODERADO/BAIXO).
✅ Deve registrar o resultado do cálculo no histórico do paciente.
✅ Deve validar o parâmetro de caminho id como um número inteiro.
✅ Deve retornar 404 (Paciente não encontrado) se o id do paciente não for encontrado.
✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.


US08 - GET /historico (Buscar histórico do próprio paciente)
✅ Deve ser restrito a médicos, para usuário diferente de médico deve retornar 403 (Acesso restrito a médicos).
✅ Deve retornar 200 (Histórico do paciente) com o histórico de risco (HistoricoRisco) do paciente logado.
✅ Deve retornar uma lista vazia se o paciente não tiver histórico registrado.
✅ Deve retornar 401 (Token não fornecido ou inválido) se o token não for fornecido ou for inválido.
✅ Deve retornar 403 (Acesso restrito a pacientes) se o usuário for um médico.