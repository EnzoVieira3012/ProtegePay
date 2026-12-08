# ProtegePay — Frontend Web

**Internet Banking B2B** em **React 18 + TypeScript + Vite**.

## Stack

| Tecnologia | Versão | Responsabilidade |
|------------|--------|------------------|
| React | 18.x | UI library |
| TypeScript | 5.x | Tipagem estrita |
| Vite | 5.x | Build tool & dev server |
| React Router | 6.x | Roteamento |
| TanStack Query | 5.x | Server state, cache, mutações |
| Axios | 1.x | HTTP client com interceptors |
| Zod | 3.x | Validação de schemas |
| React Hook Form | 7.x | Formulários performáticos |
| Tailwind CSS | 3.x | Estilização utility-first |
| Headless UI | 1.x | Componentes acessíveis sem estilo |
| Heroicons | 2.x | Ícones |
| Vitest | 1.x | Testes unitários |
| Testing Library | 14.x | Testes de componentes |
| Playwright | 1.x | Testes E2E |
| ESLint + Prettier | - | Lint & formatação |
| Husky | 8.x | Git hooks |

## Estrutura do Projeto

```
frontend/
├── public/                  # Assets estáticos
├── src/
│   ├── app/                 # Providers, roteamento, layout raiz
│   ├── features/            # Feature-based modules
│   │   ├── auth/            # Login, 2FA, recovery, device mgmt
│   │   ├── dashboard/       # Dashboard financeiro, indicadores
│   │   ├── accounts/        # Contas, saldos, extrato
│   │   ├── transfers/       # Transferências, PIX, destinatários
│   │   ├── cash-management/ # Cofres, depósitos, coletas
│   │   ├── admin/           # Backoffice: usuários, contas, auditoria
│   │   └── settings/        # Perfil, segurança, notificações
│   ├── shared/              # Código compartilhado entre features
│   │   ├── api/             # Axios instance, interceptors, endpoints
│   │   ├── components/      # UI components reutilizáveis
│   │   ├── hooks/           # Custom hooks genéricos
│   │   ├── utils/           # Helpers, formatters, constants
│   │   ├── types/           # Types compartilhados (API responses, etc.)
│   │   └── styles/          # Tailwind config, global styles
│   ├── styles/              # CSS global, Tailwind imports
│   ├── main.tsx             # Entry point
│   └── vite-env.d.ts        # Vite type declarations
├── tests/                   # Testes E2E (Playwright)
├── .github/workflows/       # CI/CD
├── index.html
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
└── README.md
```

## Funcionalidades

### Autenticação & Segurança
- Login com JWT + Refresh Token automático
- Autenticação em dois fatores (TOTP)
- Recuperação de senha
- Gerenciamento de dispositivos confiáveis
- Biometria (via WebAuthn para desktop)
- Histórico de acessos

### Dashboard Financeiro
- Saldo consolidado multi-conta
- Gráficos de entrada/saída (Recharts)
- Últimas movimentações
- Alertas e notificações
- Ações rápidas (transferir, depositar, pagar)

### Contas & Extrato
- Listagem de contas da empresa/filial
- Saldo atual + disponível
- Extrato paginado com filtros (data, tipo, valor)
- Comprovantes em PDF
- Exportação CSV/OFX

### Transferências & PIX
- Transferência entre contas internas
- PIX simulado (chave aleatória, CPF/CNPJ, email, telefone)
- Cadastro de destinatários favoritos
- Validação de limites diários/mensais
- Idempotência via chave client-side + server-side
- Confirmação com 2FA para valores altos

### Gestão de Numerário (B2B)
- Cadastro de cofres inteligentes por filial
- Registro de depósitos (simulação de evento de equipamento)
- Acompanhamento de coletas e processamento
- Conciliação: valor depositado vs. processado
- Divergências e tratativa

### Backoffice Administrativo
- Gestão de empresas, filiais, usuários
- Perfis e permissões (RBAC)
- Bloqueio/desbloqueio de contas
- Monitoramento de transações suspeitas
- Logs de auditoria com correlação
- Indicadores operacionais (volume, tickets, SLA)

## Executar Localmente

```bash
# Instalar dependências
npm install

# Desenvolvimento (Vite dev server + HMR)
npm run dev

# Build de produção
npm run build

# Preview do build
npm run preview
```

### Variáveis de Ambiente

```env
# .env.local (não versionado)
VITE_API_BASE_URL=http://localhost:8080/api
VITE_WS_URL=ws://localhost:8080/ws
VITE_APP_NAME=ProtegePay
VITE_ENABLE_MOCK=false
```

## Scripts Disponíveis

```bash
npm run dev           # Dev server
npm run build         # Build produção
npm run preview       # Preview build
npm run lint          # ESLint
npm run format        # Prettier
npm run typecheck     # tsc --noEmit
npm run test          # Vitest (unit + component)
npm run test:ui       # Vitest UI
npm run test:coverage # Cobertura
npm run e2e           # Playwright
npm run e2e:ui        # Playwright UI
npm run storybook     # Storybook (se configurado)
```

## Testes

| Tipo | Ferramenta | Comando |
|------|------------|---------|
| Unitários | Vitest | `npm run test` |
| Componentes | Testing Library | `npm run test` |
| E2E | Playwright | `npm run e2e` |
| Cobertura | Vitest + Istanbul | `npm run test:coverage` |

### Cobertura Mínima
- Statements: 80%
- Branches: 75%
- Functions: 80%
- Lines: 80%

## Padrões de Código

- **Feature-based architecture** — colocation por domínio
- **Colocation** — tipos, hooks, componentes junto da feature
- **Server state** — TanStack Query para tudo que vem da API
- **Form state** — React Hook Form + Zod resolver
- **Error handling** — Error boundaries + Toast notifications
- **Loading states** — Skeletons + Suspense onde aplicável
- **Acessibilidade** — Headless UI + ARIA, testes com axe
- **Responsivo** — Mobile-first, breakpoints Tailwind

## Design System (Shared Components)

```
shared/components/
├── ui/                    # Primitivos: Button, Input, Select, Modal, Table, Card
├── forms/                 # FormField, FormSection, validators
├── data-display/          # StatCard, DataTable, Charts, Badge, Avatar
├── navigation/            # Sidebar, Breadcrumb, Tabs, Pagination
├── feedback/              # Toast, Alert, Progress, Skeleton, EmptyState
└── layout/                # Container, Grid, Stack, Section, PageLayout
```

## Integração com Backend

- **API Gateway** em `http://localhost:8080/api`
- **Interceptors**: auth header, refresh token, correlation ID, error mapping
- **WebSocket** para notificações em tempo real
- **Mock MSW** para desenvolvimento desacoplado (`VITE_ENABLE_MOCK=true`)

## CI/CD Pipeline

```yaml
# .github/workflows/ci.yml
- Install & cache
- Lint (ESLint)
- Typecheck (tsc)
- Unit + Component tests (Vitest)
- Build (Vite)
- E2E tests (Playwright)
- Docker build
- Deploy preview (Vercel/Netlify/AWS)
```

## Acessibilidade

- WCAG 2.1 AA
- Navegação por teclado completa
- Screen reader testado (NVDA, VoiceOver)
- Contraste de cores validado
- Focus management em modais/drawers

## Próximos Passos

- [ ] Configurar Vite + TypeScript + Tailwind
- [ ] Implementar Design System (Storybook)
- [ ] Auth flow: login, 2FA, refresh token, device mgmt
- [ ] Dashboard com gráficos (Recharts)
- [ ] Extrato com paginação, filtros, exportação
- [ ] Transferências + PIX + idempotência
- [ ] Gestão de cofres e depósitos
- [ ] Backoffice admin completo
- [ ] Testes E2E fluxos críticos
- [ ] PWA (service worker, manifest)
- [ ] Internacionalização (i18n)

---

**ProtegePay Web** — Internet Banking B2B React + TypeScript  
Parte do ecossistema ProtegePay — consumindo microsserviços Java/Quarkus via API Gateway.