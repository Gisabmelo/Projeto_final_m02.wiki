🎯  **Visão Geral**

Como leitor cadastrado, quero registrar, buscar e trocar livros com outros leitores, de forma que a quantidade disponível do livro seja reduzida a cada troca, para que o sistema reflita a disponibilidade real dos livros.

✅ **Principais Funcionalidades**
1. 📌 **Cadastro de Leitor**

Como usuário,
Quero me cadastrar informando nome, senha e (opcionalmente) um livro com quantidade,
Para ter acesso ao sistema e realizar trocas de livros.

**Critérios de Aceitação:**

Deve ser possível registrar: nome, senha, livro (opcional) e quantidade.

Não deve permitir cadastros com nomes duplicados.

A senha deve ser armazenada de forma segura (ex: hash).

2. 🔐 **Login de Leitor**

Como leitor cadastrado,
Quero fazer login usando meu nome e senha,
Para receber um token de autenticação (JWT) e poder usar as demais funcionalidades.

**Critérios de Aceitação:**

* Login deve ser realizado com nome e senha.

* Se válido, retorna token JWT.

* Se inválido, retorna status HTTP 401.

3. 📕 **Cadastro de Livros:**

Como leitor autenticado,
Quero cadastrar um livro informando título, autor e quantidade,
Para disponibilizá-lo para troca com outros leitores.

**Critérios de Aceitação:**

* Apenas usuários autenticados podem cadastrar.

* Todos os campos são obrigatórios.

* O livro criado deve ser associado ao leitor dono.

4. 🔍 **Busca/Listagem de Livros:**

Como leitor,
Quero visualizar todos os livros disponíveis no sistema,
Para escolher qual desejo solicitar para troca.

Critérios de Aceitação:

* Deve listar todos os livros com: id, título, autor, quantidade, e dono (leitor).

* Pode permitir busca por título, autor ou leitor.

5. 🔄 **Troca de Livros:**

Como leitor autenticado,
Quero solicitar a troca de um livro usando seu id,
Para que a quantidade seja reduzida e o sistema registre que fiz a troca.

Endpoint sugerido:
POST /books/{id}/exchange

**Critérios de Aceitação:**

* O usuário deve estar autenticado.

* Se o livro existir e a quantidade for maior que 0:

* Reduz quantidade em 1.

* Retorna mensagem de sucesso e estado atualizado do livro.

* Se a quantidade for 0:

* Retorna erro Livro indisponível para troca.

* Se o livro não existir:

* Retorna 404.

📂 **Fluxo resumido do usuário:**

1. ✅ Registrar-se como leitor

2. 🔑 Fazer login e obter token JWT

3. 📘 Cadastrar seus próprios livros (opcional)

4. 👀 Visualizar livros de outros leitores disponíveis para troca

5. 🔁 Solicitar troca de um livro (quantidade decrementa automaticamente)


✅ **Critérios Gerais de Aceite (DoR/DoD):**

✔ API deve retornar respostas em formato JSON.

✔ Todas as rotas protegidas exigem token via Authorization: Bearer <token>.

✔ Senhas devem ser criptografadas.

✔ Livro com quantidade 0 não pode ser trocado.

✔ Logs de erro devem ser registrados no backend.