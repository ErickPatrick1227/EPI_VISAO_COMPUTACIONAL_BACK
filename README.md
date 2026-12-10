# SafeVision — Back-end (EPI Visão Computacional)

Back-end da API **SafeVision**: sistema de visão computacional que registra e acompanha infrações de uso de EPI (Equipamento de Proteção Individual) captadas por câmeras. O serviço de visão computacional (Python) envia as infrações detectadas, e esta API cuida de autenticação, armazenamento, consulta e alertas.

> Front-end do projeto: [EPI_VISAO_COMPUTACIONAL_FRONT](https://github.com/ErickPatrick1227/EPI_VISAO_COMPUTACIONAL_FRONT)

## O que ele faz

- Recebe infrações do serviço de visão computacional por um endpoint interno (`POST /api/internal/infracoes`), com mensagem, câmera e imagem de evidência.
- Lista e filtra infrações (por câmera, por status de visualização e por mensagem) e marca infrações como visualizadas.
- Expõe estatísticas para o dashboard (infrações de hoje, pendentes e total).
- Serve as imagens de evidência e o frame atual de cada câmera.
- Autenticação com login e JWT (RSA), papéis `ADMIN` e `OPERADOR`, e recuperação de senha por código de 6 dígitos com expiração.
- Alertas em tempo real por WebSocket (STOMP, endpoint `/ws-alertas`).

## Stack

- **Java 21** + **Spring Boot 4.0.6**
- Spring Web MVC, Spring Data JPA, Spring Security, OAuth2 Resource Server (JWT com chaves RSA)
- Spring WebSocket (STOMP) • Bean Validation
- **MySQL** (`safevision_db`)
- Maven Wrapper (`mvnw`)

## Endpoints principais

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/api/auth/login` | Login — retorna token JWT (válido por 1 hora) |
| `POST` | `/api/auth/esqueci-senha` | Solicita código de recuperação de senha |
| `POST` | `/api/auth/validar-codigo` | Valida o código de recuperação |
| `POST` | `/api/auth/redefinir-senha` | Redefine a senha com o código validado |
| `POST` | `/api/internal/infracoes` | Recebe uma infração do serviço de visão computacional |
| `GET` | `/api/infracoes` | Lista infrações (filtros: `cameraId`, `visualizada`, `mensagem`) |
| `GET` | `/api/infracoes/filtro` | Lista infrações filtradas |
| `GET` | `/api/infracoes/pendentes` | Lista infrações ainda não visualizadas |
| `PUT` | `/api/infracoes/{id}/visualizar` | Marca uma infração como visualizada |
| `GET` | `/api/dashboard/stats` | Estatísticas do dashboard |
| `GET` | `/api/cameras/frame/{cameraId}` | Frame atual de uma câmera |
| `GET` | `/api/usuarios` | Lista usuários |
| `POST` | `/api/usuarios` | Cria usuário |
| `DELETE` | `/api/usuarios/{id}` | Remove usuário |
| `PUT` | `/api/configuracoes/alterar-senha` | Altera a senha do usuário logado |
| `GET` | `/evidencias/**` | Imagens de evidência das infrações |

Rotas públicas: login, recuperação de senha, endpoint interno de infrações, evidências, frames de câmera e o WebSocket. As demais exigem JWT. Na primeira execução, um usuário administrador é criado automaticamente — troque a senha padrão antes de expor a API.

## Como rodar

**Pré-requisitos:** JDK 21 e MySQL rodando localmente.

```bash
# 1. Crie o banco de dados
mysql -u root -p -e "CREATE DATABASE safevision_db;"

# 2. Ajuste src/main/resources/application.properties:
#    - URL, usuário e senha do MySQL
#    - chaves JWT (jwt.public.key / jwt.private.key)
#    - safevision.evidencias.path: pasta onde ficam as imagens de evidência
#    - safevision.cors.allowed-origins: origens do front-end

# 3. Rode a aplicação
./mvnw spring-boot:run
```

A API sobe na porta padrão do Spring Boot (8080 — nenhuma porta está configurada no `application.properties`). O front-end aponta para ela por padrão em `http://localhost:8080`.

## Estrutura do projeto

```
src/main/java/tech/safevision/
├── SafevisionApplication.java
├── config/          # Segurança (JWT), CORS, WebSocket, usuário admin inicial
├── controller/      # Auth, Câmeras, Infrações, Usuários, Configurações, Recuperação de senha
├── controller/dto/  # DTOs de entrada e resposta
├── entities/        # User, Role, Infracao, PasswordResetToken
├── repository/      # Repositórios JPA
└── service/         # Recuperação de senha
src/main/resources/
├── application.properties
└── app.pub
```

## A confirmar / próximos passos

- O caminho das evidências está configurado para uma pasta local da máquina de desenvolvimento — ajuste `safevision.evidencias.path` para o seu ambiente.
- O código de recuperação de senha é gerado e salvo com expiração, mas o meio de envio do código ao usuário não está no código — a confirmar.
- O projeto tem apenas o teste de contexto do Spring (`SafevisionApplicationTests`).

---

Feito por [Erick Patrick](https://github.com/ErickPatrick1227) — [LinkedIn](https://www.linkedin.com/in/erickpatrick0)
