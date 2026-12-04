# PsiClin

Sistema de gestão de uma clínica de psicologia desenvolvido como um projeto de curso. O workspace possui 3 aplicações:

- [PsiClin-Backend](https://github.com/sistema-psicologo-dsm-6/PsiClin-IoT) — API REST em Kotlin/Spring Boot.
- [PsiClin-Frontend](https://github.com/sistema-psicologo-dsm-6/PsiClin_Frontend) — cliente Kotlin Multiplatform para Android, Desktop, Web (JS) e WebAssembly.
- [PsiClin-IoT](https://github.com/sistema-psicologo-dsm-6/PsiClin-IoT) - Ponto do sistema que capta presença de salas e se comunica com o backend através de IoT

## Visão geral

O PsiClin centraliza cadastros e operações clínicas administrativas:

- pacientes e psicólogos;
- funcionários e recepcionistas;
- agenda, disponibilidade e bloqueios;
- salas e tipos de atendimento;
- convênios;
- prontuários e evoluções clínicas;
- pagamentos;
- autenticação JWT;
- presença de sala por MQTT.

## Problemas que a solução resolve

Clínicas de psicologia pequenas costumam controlar a rotina em planilhas, papel e mensagens avulsas. O PsiClin ataca os problemas mais comuns desse cenário:

| Problema | Como o PsiClin resolve |
|---|---|
| Conflitos e furos na agenda (horários duplicados, sala ocupada) | Agenda com horários disponíveis, bloqueios e validação de conflitos no backend |
| Dados de pacientes e psicólogos espalhados | Cadastro único e centralizado, com validação e exclusão lógica (registros inativos) |
| Prontuários e evoluções clínicas sem padrão | Prontuário e evolução clínica vinculados ao paciente e ao atendimento |
| Controle financeiro manual | Registro de pagamentos por atendimento e controle de convênios |
| Acesso indevido a informações sensíveis | Autenticação JWT e permissões por perfil (ADMIN, RECEPCIONISTA, PSICOLOGO) |
| Falta de visibilidade da ocupação das salas | Sensor IoT (PIR) que publica a presença da sala por MQTT |
| Equipe usando dispositivos diferentes | Um único cliente Kotlin Multiplatform (Android, Desktop e Web) |

## Tecnologias

| Componente | Tecnologias principais |
|---|---|
| Backend | Kotlin 2.3.21, Spring Boot 4.1.1, Spring Web MVC, Spring Data JPA, Spring Security, JWT/JJWT 0.11.5, PostgreSQL, Gradle 9.7.1 |
| Frontend | Kotlin 2.4.20, Compose Multiplatform 1.12.1, Ktor 3.0.x, Kotlin Serialization, Navigation 3, Gradle 9.5.1 |
| Plataformas | Android, Desktop JVM, JavaScript e WebAssembly |

## Arquitetura

```text
Aplicações cliente (Android / Desktop / Web)
                 |
            API REST / JWT
                 |
           PsiClin-Backend --- PsiClin-IoT
                 |
       PostgreSQL / Supabase
```

### Camadas do backend (`PsiClin-Backend`)

| Camada | Pacote | Responsabilidade |
|---|---|---|
| Controller | `controller` | Expõe os endpoints REST, recebe/retorna DTOs e trata exceções (`ApplicationExceptionHandler`) |
| DTO | `dto` (`request`, `response`, `formData`) | Contratos de entrada/saída da API, com validação (`@Valid`, `@Email` etc.) |
| Mapper | `mapper` | Converte entre entidades e DTOs |
| Service | `service` | Regras de negócio (ex.: conflitos de agenda, visibilidade de registros ativos) |
| Validation | `validation` | Validações de domínio reutilizáveis (datas, relacionamentos da agenda) |
| Repository | `repository` | Acesso a dados com Spring Data JPA |
| Model | `model` (`enums`) | Entidades JPA e enums (`Role`, `AgendaStatus`, `DiaSemana` etc.) |
| Security | `security` | Login (`/auth/signin`), filtro JWT, `SecurityConfig` e `UserDetailsService` |
| Config | `config` | OpenAPI/Swagger e migrações de dados |

Fluxo de uma requisição: `Controller → Service → Repository → PostgreSQL`, com o filtro JWT validando o token antes do controller.

### Camadas do frontend (`PsiClin_Frontend`)

O módulo `shared` concentra o código comum; `androidApp`, `desktopApp` e `webApp` apenas hospedam a aplicação em cada plataforma.

| Camada | Pacote (`edu.front.psi.clin`) | Responsabilidade |
|---|---|---|
| UI | `ui/screens`, `ui/componentes`, `ui/theme` | Telas e componentes Compose Multiplatform e tema visual |
| Navegação | `navigation` | Rotas (Navigation 3), incluindo a proteção de telas autenticadas |
| ViewModel | `viewModel` | Estado das telas e orquestração das chamadas à API |
| API | `api` | Clientes Ktor que consomem a API REST (ex.: `AuthAPI`, `AgendaAPI`) |
| Model | `model` | Modelos/DTOs serializáveis (Kotlin Serialization) |
| Security | `security` | `SessionManager`, que guarda o token JWT |
| Utils | `utils` | Funções auxiliares |

Fluxo: `UI → ViewModel → API (Ktor) → Backend`.

## Integração

O frontend usa `Ktor` para consumir a API e mantém o token JWT em `SessionManager`. A URL é gerada no build a partir de `API_BASE_URL` no `.env` do projeto `TesteForm`, com fallback para `.env.example`.

O backend expõe documentação interativa em `/swagger-ui.html` e o contrato em `/v3/api-docs`.

## Pré-requisitos

- Git;
- JDK 25 para o backend;
- JDK 21 recomendado para o Gradle/Kotlin Multiplatform frontend;
- Android Studio e Android SDK, quando for executar Android;
- PostgreSQL local ou Supabase;
- Docker opcional para PostgreSQL/API.

## Configuração rápida

### Backend

```powershell
cd .\PsiClin-Backend
Copy-Item .env.example .env
.\gradlew.bat bootRun
```

Edite o `.env` com a conexão PostgreSQL, `JWT_SECRET`, CORS e MQTT. Consulte [README do backend](./PsiClin-Backend/README.md) para todas as opções.

### Frontend

```powershell
cd .\TesteForm
Copy-Item .env.example .env
.\gradlew.bat :desktopApp:run
```

No `.env` do frontend, configure `API_BASE_URL` para o endereço ativo da API.

## Credenciais de acesso

O login é feito por **e-mail e senha** de um funcionário, em `POST /auth/signin` (ou na tela de login do app). Não existe cadastro público: a conta **ADMIN** inicial é provisionada fora da API e, depois, o ADMIN cria os demais usuários.

| Perfil | Acesso |
|---|---|
| `ADMIN` | Gerencia funcionários, psicólogos, recepcionistas e demais cadastros |
| `RECEPCIONISTA` | Operações administrativas e de agenda |
| `PSICOLOGO` | Atendimentos, prontuários e evoluções |

Credenciais padrão para ambiente **local/desenvolvimento**:

| Perfil | E-mail | Senha |
|---|---|---|
| `ADMIN` | `admin@psiclin.local` | `123456` |
| `RECEPCIONISTA` | `recepcionista@psiclin.local` | `123456` |
| `PSICOLOGO` | `psicologo@psiclin.local` | `123456` |

> Essa conta só existe se for criada no seu banco. Troque a senha em qualquer ambiente compartilhado e nunca versione credenciais reais, `JWT_SECRET` ou senhas de banco (`.env` fica fora do Git).

## Configuração do `.env` do backend

O backend lê suas configurações do arquivo `PsiClin-Backend/.env`, importado automaticamente pelo `application.yaml`. Esse arquivo é local e **nunca deve ser commitado**. Crie-o a partir do modelo:

```powershell
cd .\PsiClin-Backend
Copy-Item .env.example .env
```

### Variáveis

| Variável | Obrigatória | Descrição |
|---|---|---|
| `DB_HOST` | Sim | Host do banco (`localhost` no MariaDB local; host do Session pooler no Supabase) |
| `DB_PORT` | Sim | Porta do banco (`3307` no MariaDB local; `5432` no Supabase) |
| `DB_NAME` | Sim | Nome do banco (`psiclinbe` no MariaDB; `postgres` no Supabase) |
| `DB_USERNAME` | Sim | Usuário do banco (`root` no MariaDB; `postgres.<project-ref>` no Supabase) |
| `DB_PASSWORD` | Sim | Senha do banco |
| `DB_SSLMODE` | Só Supabase | Use `require` |
| `SERVER_PORT` | Não | Porta HTTP da API (padrão `8080`) |
| `JWT_SECRET` | **Sim** | Chave para assinar os tokens JWT, com no mínimo 32 caracteres. A API não inicia sem ela |
| `CORS_ALLOWED_ORIGINS` | Não | Origins permitidas para o navegador, separadas por vírgula (padrão: `http://localhost:5173,http://localhost:3000,http://localhost:4200`) |
| `MQTT_ENABLED` | Não | `true` ativa a leitura da presença das salas; `false` desativa |
| `MQTT_BROKER_URL` | Se MQTT ativo | Endereço do broker (ex.: `tcp://localhost:1883`) |
| `MQTT_TOPIC_PREFIX` | Se MQTT ativo | Prefixo dos tópicos (padrão `psiclin/salas`) |
| `MQTT_USERNAME` / `MQTT_PASSWORD` | Não | Credenciais do broker, se exigidas |
| `MQTT_RECONNECT_DELAY_MS` | Não | Intervalo de reconexão em ms (padrão `5000`) |

### Exemplo (Supabase/PostgreSQL)

```env
DB_HOST=<supabase-session-pooler-host>
DB_PORT=5432
DB_SSLMODE=require
DB_NAME=postgres
DB_USERNAME=postgres.<project-ref>
DB_PASSWORD=<senha-do-banco>
SERVER_PORT=8080
JWT_SECRET=<chave-aleatoria-com-32-ou-mais-caracteres>
CORS_ALLOWED_ORIGINS=http://localhost:5173,http://localhost:3000,http://localhost:4200
MQTT_ENABLED=false
```

### Exemplo (MariaDB local)

```env
DB_HOST=localhost
DB_PORT=3307
DB_NAME=psiclinbe
DB_USERNAME=root
DB_PASSWORD=<senha-local>
SERVER_PORT=8080
JWT_SECRET=<chave-aleatoria-com-32-ou-mais-caracteres>
```

Para MariaDB, também é preciso ativar a URL `jdbc:mariadb:` (e comentar a `jdbc:postgresql:`) em `PsiClin-Backend/src/main/resources/application.yaml`.

### Gerando a `JWT_SECRET`

```powershell
$bytes = New-Object byte[] 48
$rng = [Security.Cryptography.RandomNumberGenerator]::Create()
$rng.GetBytes($bytes)
$rng.Dispose()
[Convert]::ToBase64String($bytes)
```

Em Linux/macOS/Git Bash: `openssl rand -base64 48`. Use uma chave diferente por ambiente; se ela vazar, gere outra (todos os tokens existentes deixam de valer).

> Variáveis definidas no ambiente do sistema têm precedência sobre as do `.env`. Detalhes completos no [README do backend](./PsiClin-Backend/README.md).

## Executar plataformas do frontend

```powershell
# Desktop
.\gradlew.bat :desktopApp:run

# Web JavaScript
.\gradlew.bat :webApp:jsBrowserDevelopmentRun

# WebAssembly
.\gradlew.bat :webApp:wasmJsBrowserDevelopmentRun

# Android
.\gradlew.bat :androidApp:assembleDebug
```

Os APKs são enviados para `TesteForm/androidApp/build/outputs/PsiClin/PsiClin.apk` após a tarefa de assembly configurada no módulo Android.

## Testes

```powershell
cd .\PsiClin-Backend
.\gradlew.bat test
```

O relatório HTML é gerado em `PsiClin-Backend/build/reports/tests/test/`, e o relatório JaCoCo em `PsiClin-Backend/build/reports/jacoco/test/html/`.

## Participantes

| Integrante | Usuário GitHub | Responsabilidade |
|---|---|---|
| Agostinho Benigno Monteiro Gutierrez | `agostinho58` | Agenda, bloqueio de agenda e IoT|
| Afonso Rocha Sprocatti | `Hush9K` | Funcionário, convênio e evolução clínica |
| Eduarda Josileide da Silva | `Eduardajs3` | Paciente, horário disponível e pagamento |
| Lindalva Carlos da Silva | `Dalvinha75` | Prontuário e sala de atendimento |
| Westes Mesquita da Silva Oliveira | `westes.mso` | Psicólogo, recepcionista, tipo de atendimento e infraestrutura geral |

## Documentação específica

- [Backend](./PsiClin-Backend/README.md)
- [Frontend](./TesteForm/README.md)
- [API e MQTT do backend](./PsiClin-Backend/docs/)
