# Jogo de Adivinhação com Flask

Este é um simples jogo de adivinhação desenvolvido utilizando o framework Flask. O jogador deve adivinhar uma senha criada aleatoriamente, e o sistema fornecerá feedback sobre o número de letras corretas e suas respectivas posições.

### Instalação e execução

O número de instâncias do backend é definido na hora de subir os containers com `--scale backend=N`:

```bash
git clone https://github.com/jcabralc/pucminas-CON-guess_game.git
cd pucminas-CON-guess_game
docker compose up --build -d --scale backend=2
```

Para alterar a quantidade em um ambiente já em execução:

```bash
docker compose up -d --scale backend=3 --no-recreate
```

Para acompanhar os logs:

```bash
docker compose logs -f
```

Parar os serviços:

```bash
docker compose down
```

Parar e remover o volume do banco (apaga os dados persistidos):

```bash
docker compose down -v
```

### URL de acesso

Após subir os containers, acesse o jogo em:

**http://localhost:8080**

O NGINX serve o frontend React e encaminha as requisições da API (`/api/*`) para o backend Flask.

### Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)


### Acesso ao banco de dados pelo container

O Postgres não expõe porta no host; o acesso é feito pelo container `guess_game_db` (serviço `db_postgres`).

Entrar no cliente `psql`:

```bash
docker exec -it guess_game_db psql -U postgres -d postgres
```

Comandos úteis dentro do `psql`:

```sql
\dt                          -- listar tabelas
\d game                      -- estrutura da tabela game
SELECT * FROM game;          -- ver todos os jogos
SELECT game_id, attempts FROM game ORDER BY game_id;
\q                           -- sair
```


### Arquitetura e decisões de design

A aplicação é dividida em três serviços orquestrados pelo Docker Compose:

| Serviço | Imagem / Build | Função |
|---------|----------------|--------|
| `db_postgres` | `postgres:15-alpine` | Banco de dados persistente |
| `backend` | `Dockerfile` (Python 3.12) | API Flask (escalável com `--scale backend=N`) |
| `frontend` | `frontend/Dockerfile` (Node 18 + NGINX) | Frontend React + proxy reverso |

**Rede:** todos os serviços compartilham a rede bridge `guess_game_network`, permitindo comunicação interna por nome de serviço (ex.: `db_postgres`, `backend`).

**Volume:** o Postgres utiliza o volume nomeado `postgres_data`, mapeado em `/var/lib/postgresql/data`, garantindo persistência dos dados mesmo após recriação do container.

**Resiliência:** todos os serviços possuem `restart: always`, reiniciando automaticamente em caso de falha. O Postgres possui `healthcheck`; os backends só iniciam após o banco estar pronto (`depends_on` com `condition: service_healthy`).

**Proxy reverso e balanceamento de carga:** o container `frontend` executa o NGINX, que:
- serve os arquivos estáticos do React em `/`;
- encaminha `/api/` para o hostname `backend:5000`. O NGINX usa o resolver DNS interno do Docker (`127.0.0.11`) para resolver dinamicamente todas as instâncias criadas com `--scale backend=N`, distribuindo as requisições em round-robin sem listar cada container manualmente.

**Frontend e API:** durante o build do React, a variável `REACT_APP_BACKEND_URL=/api` é definida, fazendo com que o frontend chame o backend via proxy NGINX, sem expor a porta do Flask externamente.

### Atualização de componentes

Cada componente pode ser atualizado trocando a versão da imagem ou reconstruindo o build, sem alterar o código-fonte da aplicação.

**Banco de dados** — altere a tag da imagem em `docker-compose.yml`:

```yaml
db_postgres:
  image: postgres:16-alpine  # nova versão
```

**Backend** — altere a versão base no `Dockerfile`:

```dockerfile
FROM python:3.12-slim
```

Depois reconstrua (mantendo o número de réplicas desejado):

```bash
docker compose up --build -d --scale backend=2
```

**Frontend / NGINX** — altere as tags em `frontend/Dockerfile`:

```dockerfile
FROM node:18.17.0-alpine AS build_stage
# ...
FROM nginx:1.25-alpine
```

Depois reconstrua:

```bash
docker compose up --build -d frontend
```

**Escalar o backend:** aumente ou reduza instâncias apenas com `--scale`, sem alterar arquivos de configuração:

```bash
docker compose up -d --scale backend=5 --no-recreate
```

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
