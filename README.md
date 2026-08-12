🎬 Catálogo de Filmes em Python & Flask
Este repositório contém uma aplicação web simples desenvolvida em Python utilizando o framework Flask. O projeto foi criado para estruturar um catálogo contendo informações sobre 6 grandes clássicos do cinema.

📌 Visão Geral
A aplicação disponibiliza rotas HTTP para listar todos os filmes cadastrados ou consultar as informações individuais de cada obra através de um identificador.

🎥 Filmes Cadastrados
A Origem (Inception, 2010) — Direção: Christopher Nolan

Interestelar (Interstellar, 2014) — Direção: Christopher Nolan

O Poderoso Chefão (The Godfather, 1972) — Direção: Francis Ford Coppola

Pulp Fiction: Tempo de Violência (Pulp Fiction, 1994) — Direção: Quentin Tarantino

Matrix (The Matrix, 1999) — Direção: Lana Wachowski, Lilly Wachowski

Clube da Luta (Fight Club, 1999) — Direção: David Fincher

🚀 Endpoints da Aplicação
GET /movies Retorna a lista completa contendo os 6 filmes com suas respectivas informações (ID, título em português, título original, ano de lançamento, diretor e gênero).

GET /movies/<id> Retorna os detalhes de um filme específico com base no ID informado na URL (aceita valores de 1 a 6).

🛠️ Informações Armazenadas por Filme
Para cada filme no catálogo, são mantidos os seguintes dados:

ID: Identificador único numérico (1 a 6)

Título: Nome do filme em português

Título Original: Nome do filme no idioma original

Ano: Ano de lançamento nos cinemas

Diretor: Nome do diretor ou diretores da obra

Gênero: Categoria principal do filme

⚙️ Como Executar o Projeto
Pré-requisitos
Python 3 instalado no sistema.

Biblioteca Flask instalada.

Passo a Passo
Clone o repositório para a sua máquina local.

Acesse a pasta do projeto pelo terminal.

Certifique-se de ter o Flask instalado executando pip install flask.

Execute o arquivo principal da aplicação utilizando python app.py.

Acesse as rotas pelo navegador ou cliente de requisições no endereço http://127.0.0.1:5000/movies.

⚠️ Tratamento de Erros
404 Not Found: Retornado caso o usuário tente acessar um ID que não exista no catálogo (fora do intervalo de 1 a 6) ou uma rota não mapeada.
