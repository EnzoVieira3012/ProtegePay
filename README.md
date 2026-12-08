# ProtegePay

**Plataforma de Internet Banking B2B e Gestão de Numerário** — Projeto autoral de portfólio demonstrando arquitetura de microsserviços, segurança financeira e engenharia Full Stack.

![Java](https://img.shields.io/badge/Java-21+-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?logo=springboot&logoColor=white)
![Quarkus](https://img.shields.io/badge/Quarkus-3.x-4695EB?logo=quarkus&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-3178C6?logo=typescript&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-0.74-61DAFB?logo=react&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-2022-CC2927?logo=microsoftsqlserver&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-7.x-47A248?logo=mongodb&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

---

## Autor

**Enzo Vieira**  
Desenvolvedor Full Stack — Java, Spring Boot, React, React Native, AWS  

- Email: [enzovieira.trabalho@outlook.com](mailto:enzovieira.trabalho@outlook.com)
- LinkedIn: [linkedin.com/in/enzovieira3012](https://www.linkedin.com/in/enzovieira3012/)
- GitHub: [github.com/EnzoVieira3012](https://github.com/EnzoVieira3012)

> Projeto desenvolvido como portfólio técnico para demonstrar capacidade de arquitetar, implementar e operar sistemas financeiros de escala empresarial.

---

## Visão Geral do Projeto

O **ProtegePay** é uma plataforma fictícia de **Internet Banking B2B** inspirada nas necessidades reais de gestão de numerário (dinheiro físico → digital) — o core business da **Protege Cash**, fintech do Grupo Protege.

### O Diferencial: Ciclo Completo de Numerário

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  DEPÓSITO   │───▶│  VALIDAÇÃO  │───▶│   COLETA    │───▶│PROCESSAMENTO│───▶│  CRÉDITO    │
│  NO COFRE   │    │  DO EVENTO  │    │  LOGÍSTICA  │    │  FINANCEIRO │    │  NA CONTA   │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
       │                │                │                │                │
   Evento IoT       Validação        Rastreamento    Conciliação      Ledger Débito/
   (simulado)       equipamento      + status        valor depositado  Crédito + Saldo
                                                                    │
                                                             ┌────────┴────────┐
                                                             ▼                 ▼
                                                      Notificação        Auditoria
                                                      (push/email)       (MongoDB)
```

**Cenário demonstrável:** Uma rede varejista com 3 filiais. Cada filial deposita vendas do dia em cofre inteligente. O sistema recebe o evento, valida, acompanha coleta/processamento, concilia valores, credita na conta digital, atualiza saldo/extrato e notifica o cliente — tudo rastreável para auditoria.

---

## Arquitetura

### Microsserviços (Backend)

| Serviço | Tech | Porta | Responsabilidade |
|---------|------|-------|------------------|
| `protegepay-gateway` | Spring Cloud Gateway | 8080 | Roteamento, Auth, Rate limiting |
| `protegepay-identity` | Spring Boot | 8081 | Usuários, JWT, 2FA, Device Mgmt |
| `protegepay-account` | Spring Boot | 8082 | Contas, Saldos, Limites, Bloqueio |
| `protegepay-transaction` | Spring Boot | 8083 | Transferências, PIX, Ledger, Idempotência |
| `protegepay-cash-management` | Spring Boot | 8084 | Cofres, Depósitos, Coletas, Conciliação |
| `protegepay-notification` | **Quarkus** | 8085 | Eventos, Notificações, SQS Consumer |
| `protegepay-audit` | Spring Boot | 8086 | Auditoria, Correlação, Rastreabilidade |

### Padrões de Engenharia Implementados

- **Outbox Pattern** — publicação confiável de eventos transacionais
- **Idempotência** — chaves client+server em transferências e depósitos
- **Ledger Financeiro** — lançamentos débito/crédito; saldo como visão derivada
- **Controle de Concorrência** — Optimistic Locking + Retry exponencial
- **Circuit Breaker** — Resilience4j entre serviços
- **Correlação Distribuída** — `X-Correlation-ID` propagado em toda cadeia
- **Dead Letter Queue** — SQS DLQ para falhas de processamento assíncrono

### Frontend Web

- **React 18 + TypeScript + Vite**
- **TanStack Query** (server state), **React Hook Form + Zod** (forms)
- **Tailwind CSS + Headless UI** (design system acessível)
- Feature-based architecture, PWA-ready

### Mobile

- **React Native 0.74 + Expo 51 + Expo Router**
- **Biometria nativa** (Face ID / Touch ID / Android BiometricPrompt) via `expo-local-authentication`
- **Offline-first** com MMKV + React Query persistence
- **Push notifications** (Expo Push / FCM / APNs) com deep linking
- **EAS Build** para CI/CD nativo

### Infraestrutura & Dados

| Camada | Tecnologia |
|--------|------------|
| Relacional | SQL Server 2022 (contas, ledger, transações) |
| Documental | MongoDB 7.x (eventos, auditoria, logs) |
| Cache/Idempotência | Redis 7.x |
| Mensageria | RabbitMQ (local) / Amazon SQS (produção) |
| API Gateway | Spring Cloud Gateway |
| Containerização | Docker + Docker Compose |
| CI/CD | GitHub Actions + EAS Build |
| Qualidade | SonarQube, JUnit, Testcontainers, Vitest, Playwright, Detox |

---

## Estrutura do Repositório

```
ProtegePay/
├── backend/                 # Microsserviços Java/Quarkus
│   ├── protegepay-gateway/
│   ├── protegepay-identity/
│   ├── protegepay-account/
│   ├── protegepay-transaction/
│   ├── protegepay-cash-management/
│   ├── protegepay-notification/
│   ├── protegepay-audit/
│   ├── docker-compose.yml
│   └── README.md
├── frontend/                # React + TypeScript Web
│   ├── src/
│   ├── tests/
│   └── README.md
├── mobile/                  # React Native + Expo
│   ├── app/
│   ├── src/
│   ├── tests/
│   └── README.md
├── docs/                    # Arquitetura, ADRs, diagramas (futuro)
├── .github/workflows/       # Pipelines CI/CD (futuro)
├── LICENSE
└── README.md                # Este arquivo
```

---

## Roadmap de Execução

| Sprint | Foco | Entrega |
|--------|------|---------|
| **1** | Fundação | Docker Compose, infra, Gateway, estrutura serviços |
| **2** | Backend Financeiro | Auth, Contas, Ledger, Transferências, Testes |
| **3** | Cofres & Microsserviços | Cash Management, Quarkus, SQS, MongoDB, Conciliação |
| **4** | Internet Banking Web | Dashboard, Extrato, Transferências, Backoffice |
| **5** | Mobile & Segurança | Biometria, Offline, Push, Device Mgmt |
| **6** | Engenharia & Apresentação | CI/CD, SonarQube, AWS, Docs, Demo gravada |

> **Status atual:** Sprint 1 — Estrutura inicial, `.gitignore`s e READMEs criados.

---

## Como Executar (Visão Geral)

```bash
# 1. Subir infraestrutura local
cd backend && docker-compose up -d
# SQL Server, MongoDB, Redis, RabbitMQ

# 2. Build dos microsserviços
./mvnw clean package -DskipTests

# 3. Executar serviços (via docker-compose ou IDE)
docker-compose -f docker-compose.yml -f docker-compose.services.yml up

# 4. Frontend Web (em outro terminal)
cd ../frontend && npm install && npm run dev

# 5. Mobile (em outro terminal)
cd ../mobile && pnpm install && pnpm start
```

> Documentação detalhada em cada `README.md` das pastas `backend/`, `frontend/`, `mobile/`.

---

## Demonstração Planejada (8-12 min)

1. **Apresentação do produto** — Dashboard B2B, propósito da plataforma
2. **Login & Segurança** — JWT, 2FA, Biometria mobile, Device Management
3. **Depósito no Cofre** — Simular evento IoT de R$ 15.000 via API
4. **Processamento Assíncrono** — Mensagem na fila → Notification Service consome
5. **Conciliação & Crédito** — Ledger registra lançamento → Saldo atualizado
6. **Internet Banking** — Extrato mostra comprovante do depósito
7. **Transferência** — PIX simulado + idempotência + comprovante
8. **Engenharia** — Microsserviços, Testes, Pipeline, Docker, Arquitetura

---

## Licença

```
MIT License

Copyright (c) 2026 Enzo Vieira

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Data do Projeto

**Iniciado em:** 8 de dezembro de 2026  
**Última atualização:** 8 de dezembro de 2026

---

> **Nota:** Este é um projeto de portfólio educacional/demonstrativo. Não utiliza dados, marcas ou propriedade intelectual da Protege Cash ou Beyond Soluções. O nome "ProtegePay" é fictício e independente. Todas as integrações bancárias, PIX, cofres físicos e movimentação de dinheiro real são **simuladas** via adaptadores documentados.