## Sintaxe Gherkin para a API de Risco de Saúde

### Funcionalidade: Registro de usuário
Cenário: Registro Bem-Sucedido
* Dado que a regra de negócio exige nome, senha e tipo usuário
* Quando uma nova identidade é submetida 
* Então a identidade deve ser persistida com sucesso
* E o sistema deve confirmar a criação com o código 201

Cenário: Registro com falha
* Dado que uma identidade é informada faltando campo obrigatório
* Quando uma tentativa de submissão de nova identidade com o campo obrigatório vazio
* Então o sistema deve rejeitar a criação
* E o código de resposta deve ser 401

### Funcionalidade: Autenticação de Usuários
Cenário: Login e Fornecimento de Acesso
* Dado que a identidade está cadastrada com credenciais válidas
* Quando é feita uma tentativa de autenticação com as credenciais corretas
* Então o sistema deve validar a identidade e fornecer uma chave de acesso (token)
* E o código de resposta deve ser 200 OK

Cenário: Falha de autenticação
* Dado que existe uma identidade cadastrada no sistema
* Quando é feita uma tentativa de autenticação com credenciais que não correspondem
* Então o sistema deve falhar a autenticação
* E o sistema deve retornar um código de status 401 

### Funcionalidade: Registro de paciente
Cenário: Criação de Registro de paciente feita pelo Médico
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* Quando um novo registro de paciente é enviado com todos os dados vitais obrigatórios (nome, idade, imc, pressao)
* Então o sistema deve criar o registro do paciente
* E o sistema deve retornar a representação completa do novo registro com o código 201

Cenário: Tentativa de Criação por Paciente
* Dado que o solicitante é uma identidade autenticada com papel "paciente"
* Quando essa identidade tenta criar um novo registro de paciente
* Então o acesso deve ser negado devido à insuficiência de permissão
* E o sistema deve reportar um código de status 403 

### Funcionalidade: Consulta por pacientes
Cenário: Acesso Autorizado à Lista Global
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* Quando o médico requisita a lista global de pacientes
* Então o sistema deve retornar a lista completa dos registros de pacientes
* E o código de resposta deve ser 200 OK

Cenário: Acesso Negado à Lista Global
* Dado que o solicitante é uma identidade autenticada com papel "paciente"
* Quando o paciente requisita a lista global de pacientes
* Então o acesso deve ser negado devido à regra de permissão
* E o código de resposta deve ser 403 

### Funcionalidade: Consulta de paciente
Cenário: Médico Acessa Registro Específico
* Dado que o solicitante é uma identidade com papel "medico"
* E que o Registro de Paciente de existe no sistema
* Quando o médico solicita a consulta do Paciente 
* Então o sistema deve fornecer os dados do Paciente 
* E o código de resposta deve ser 200 

Cenário: Consulta com ID Não Existente
* Dado que o solicitante é uma identidade autenticada
* Quando é solicitada a consulta para um ID de paciente que não existe
* Então o sistema deve reportar que o recurso não foi encontrado
* E o código de resposta deve ser 404

### Funcionalidade: Atualização do paciente
Cenário: Atualização Bem-Sucedida de Dados Vitais
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* E que o Paciente existe no sistema com dados atuais
* Quando o médico envia uma requisição para atualizar o Paciente, alterando seu IMC e Pressão
* Então o registro do Paciente deve ser atualizado no sistema
* E o sistema deve retornar o registro atualizado confirmando as novas informações com código 200

Cenário: Validação de Dados na Atualização
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* Quando o médico tenta atualizar um paciente que não existe
* Então o sistema deve reportar que o recurso não foi encontrado
* E o código de resposta deve ser 404


### Funcionalidade: Calcular Risco
Cenário: Cálculo de Risco e Persistência de Histórico
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* E que o Paciente tem dados atuais que resultam em Risco "ALTO"
* Quando é solicitada a avaliação de risco para o paciente
* Então o sistema deve calcular o nível de risco "ALTO" e persistir o resultado no histórico
* E o sistema deve retornar o novo registro de histórico com o código 200

## Funcionalidade: Consulta de Histórico Pessoal
Cenário: Paciente Acessa Seu Próprio Histórico
* Dado que o solicitante é uma identidade autenticada com papel "paciente"
* E que essa identidade possui registros anteriores de avaliação de risco
* Quando a identidade solicita seu histórico
* Então o sistema deve retornar apenas os registros de "HistoricoRisco" associados àquela identidade
* E o código de resposta deve ser 200 OK

Cenário: Médico Tenta Acessar Histórico 
* Dado que o solicitante é uma identidade autenticada com papel "medico"
* Quando o médico tenta requisitar o endpoint de histórico (recurso específico do paciente)
* Então o sistema deve aplicar a regra de permissão do endpoint e negar o acesso
* E o código de resposta deve ser 403 