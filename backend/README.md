# ProtegePay — Backend

Microsserviços financeiros em **Java 21+** com **Spring Boot** e **Quarkus**.

## Stack

| Tecnologia | Versão | Responsabilidade |
|------------|--------|------------------|
| Java | 21+ | Linguagem principal |
| Spring Boot | 3.x | APIs, regras de negócio, segurança |
| Quarkus | 3.x | Microsserviço de notificações |
| Spring Cloud Gateway | 4.x | API Gateway, roteamento, rate limiting |
| Spring Security | 6.x | JWT, OAuth2, 2FA, permissões |
| SQL Server | 2022 | Dados transacionais (contas, ledger, transações) |
| MongoDB | 7.x | Eventos, auditoria, logs |
| RabbitMQ | 3.12+ | Mensageria assíncrona (local) |
| Redis | 7.x | Cache, controle de idempotência |
| Docker | - | Containerização |

## Arquitetura de Microsserviços

```
┌─────────────────┐
│  API Gateway    │ ← Entrada única, auth, rate limit
└────────┬────────┘
         │
    ┌────┴────┬─────────────┬─────────────┬─────────────┐
    ▼         ▼             ▼             ▼             ▼
┌────────┐ ┌────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Identity│ │ Account │ │Transaction│ │Cash Mgmt │ │ Notification│
│ Service │ │ Service │ │ Service  │ │ Service  │ │ (Quarkus) │
└────────┘ └────────┘ └──────────┘ └──────────┘ └──────────┘
    │         │           │             │
    └─────────┴───────────┴─────────────┘
                    │
            ┌───────┴───────┐
            ▼               ▼
       ┌─────────┐    ┌─────────┐
       │SQL Server│    │ MongoDB │
       └─────────┘    └─────────┘
```

### Serviços

| Serviço | Porta | Descrição |
|---------|-------|-----------|
| `protegepay-gateway` | 8080 | Spring Cloud Gateway |
| `protegepay-identity` | 8081 | Autenticação, usuários, JWT, 2FA, dispositivos |
| `protegepay-account` | 8082 | Contas digitais, saldos, limites, bloqueio |
| `protegepay-transaction` | 8083 | Transferências, PIX, ledger, idempotência, concorrência |
| `protegepay-cash-management` | 8084 | Cofres inteligentes, depósitos, coletas, conciliação |
| `protegepay-notification` | 8085 | Quarkus — eventos, notificações, RabbitMQ consumer |
| `protegepay-audit` | 8086 | Auditoria, rastreabilidade, correlação de requests |

## Padrões Implementados

- **Outbox Pattern** — publicação confiável de eventos
- **Idempotência** — chaves de idempotência em transferências e depósitos
- **Ledger Financeiro** — lançamentos débito/crédito, saldo como visão derivada
- **Controle de Concorrência** — optimistic locking + retry
- **Circuit Breaker** — Resilience4j entre serviços
- **Correlação de Requisições** — `X-Correlation-ID` propagado
- **Dead Letter Queue** — RabbitMQ DLX para falhas de processamento

## Estrutura do Projeto

```
backend/
├── protegepay-gateway/           # Spring Cloud Gateway
├── protegepay-identity/          # Spring Boot - Auth & Users
├── protegepay-account/           # Spring Boot - Accounts & Balances
├── protegepay-transaction/       # Spring Boot - Transfers & Ledger
├── protegepay-cash-management/   # Spring Boot - Safes & Deposits
├── protegepay-notification/      # Quarkus - Notifications & Events
├── protegepay-audit/             # Spring Boot - Audit & Traceability
├── docker-compose.yml            # Local stack completo
├── .github/workflows/            # CI/CD pipelines
└── docs/                         # ADRs, OpenAPI specs
```

## Executar Localmente

```bash
# Subir infraestrutura (SQL Server, MongoDB, Redis, LocalStack SQS)
docker-compose up -d

# Build todos os serviços
./mvnw clean package -DskipTests

# Executar serviços (em terminais separados ou via docker-compose)
docker-compose -f docker-compose.yml -f docker-compose.services.yml up
```

### Variáveis de Ambiente Principais

```env
# Database
SPRING_DATASOURCE_URL=jdbc:sqlserver://localhost:1433;databaseName=protegepay
SPRING_DATASOURCE_USERNAME=sa
SPRING_DATASOURCE_PASSWORD=YourStrong@Passw0rd

# MongoDB
SPRING_DATA_MONGODB_URI=mongodb://localhost:27017/protegepay_audit

# Redis
SPRING_REDIS_HOST=localhost
SPRING_REDIS_PORT=6379

# RabbitMQ
SPRING_RABBITMQ_HOST=localhost
SPRING_RABBITMQ_PORT=5672
SPRING_RABBITMQ_USERNAME=guest
SPRING_RABBITMQ_PASSWORD=guest

# JWT
JWT_SECRET=your-256-bit-secret
JWT_EXPIRATION=3600000
JWT_REFRESH_EXPIRATION=86400000
```

## Testes

```bash
# Testes unitários + integração (Testcontainers)
./mvnw verify

# Cobertura
./mvnw jacoco:report

# Relatório consolidado em target/site/jacoco/index.html
```

## Qualidade de Código

- **SonarQube** — `sonar-scanner` no pipeline
- **Checkstyle** — Google Java Format
- **SpotBugs** — análise estática
- **OWASP Dependency Check** — vulnerabilidades

## Documentação de API

- Swagger UI: `http://localhost:8080/swagger-ui.html` (via Gateway)
- OpenAPI specs em `docs/openapi/`

## Próximos Passos

- [ ] Implementar Identity Service (JWT, 2FA, device management)
- [ ] Implementar Account Service (ledger, concorrência)
- [ ] Implementar Transaction Service (PIX, idempotência)
- [ ] Implementar Cash Management Service (cofres, conciliação)
- [ ] Implementar Notification Service (Quarkus + RabbitMQ)
- [ ] Configurar API Gateway com rate limiting por tenant
- [ ] Pipeline CI/CD com GitHub Actions
- [ ] Observabilidade: Micrometer + Prometheus + Grafana

---

**ProtegePay** — Plataforma de Internet Banking B2B e Gestão de Numerário  
Desenvolvido para portfólio técnico — demonstrando arquitetura de microsserviços, segurança financeira e engenharia de software.