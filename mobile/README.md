# ProtegePay — Mobile

**Aplicativo React Native** para Internet Banking B2B com **biometria nativa** e **offline-first**.

## Stack

| Tecnologia | Versão | Responsabilidade |
|------------|--------|------------------|
| React Native | 0.74+ | Framework mobile |
| TypeScript | 5.x | Tipagem estrita |
| Expo SDK | 51+ | Toolchain, build, updates |
| Expo Router | 3.x | File-based routing |
| React Query | 5.x | Server state & cache |
| Axios | 1.x | HTTP client |
| Zod | 3.x | Validação |
| React Hook Form | 7.x | Formulários |
| NativeWind | 4.x | Tailwind CSS no RN |
| Expo SecureStore | 12.x | Armazenamento criptografado |
| Expo LocalAuthentication | 14.x | Biometria (FaceID/TouchID/Android Biometric) |
| Expo Notifications | 0.28+ | Push notifications |
| React Native MMKV | 2.x | Storage rápido (tokens, cache) |
| React Native Reanimated | 3.x | Animações fluidas |
| React Native Gesture Handler | 2.x | Gestos |
| Jest + Testing Library | - | Testes unitários |
| Detox | - | Testes E2E |
| ESLint + Prettier | - | Lint & formatação |
| Husky | 8.x | Git hooks |

## Arquitetura

```
mobile/
├── app/                     # Expo Router (file-based routing)
│   ├── (auth)/             # Rotas não autenticadas
│   │   ├── login.tsx
│   │   ├── register.tsx
│   │   ├── 2fa.tsx
│   │   ├── biometric-setup.tsx
│   │   └── recovery.tsx
│   ├── (app)/              # Rotas autenticadas (layout com tabs)
│   │   ├── _layout.tsx     # Tab navigator + providers
│   │   ├── index.tsx       # Dashboard / Saldo
│   │   ├── accounts.tsx    # Contas & Extrato
│   │   ├── transfers.tsx   # Transferências & PIX
│   │   ├── cash.tsx        # Cofres & Depósitos (B2B)
│   │   ├── notifications.tsx
│   │   └── profile.tsx     # Perfil, Segurança, Dispositivos
│   ├── +not-found.tsx
│   └── _layout.tsx         # Root layout + providers
├── src/
│   ├── api/                # Axios instance, endpoints, interceptors
│   ├── auth/               # Auth context, token management, biometrics
│   ├── components/         # Componentes reutilizáveis
│   ├── features/           # Feature modules (domain-driven)
│   │   ├── dashboard/
│   │   ├── accounts/
│   │   ├── transfers/
│   │   ├── cash-management/
│   │   └── settings/
│   ├── hooks/              # Custom hooks
│   ├── stores/             # Zustand/MMKV stores (offline queue, preferences)
│   ├── types/              # Types compartilhados
│   ├── utils/              # Helpers, formatters, constants
│   └── styles/             # NativeWind config, theme
├── assets/                 # Fontes, imagens, ícones
├── tests/                  # Testes (Jest + Detox)
├── .github/workflows/      # CI/CD (EAS Build)
├── app.json / app.config.ts
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── metro.config.js
└── README.md
```

## Funcionalidades

### Autenticação & Segurança
- Login com email/senha + JWT
- **Biometria nativa** (Face ID / Touch ID / Android BiometricPrompt)
  - Habilitar/desabilitar nas configurações
  - Fallback para PIN/dispositivo
  - Criptografia de credenciais no SecureStore/MMKV
- **2FA (TOTP)** — QR code + validação
- Recuperação de senha
- **Gerenciamento de dispositivos**
  - Listar dispositivos confiáveis
  - Revogar acesso
  - Renomear dispositivos
- Bloqueio automático de app em background (timeout configurável)
- **App Passcode** opcional (PIN de 6 dígitos)

### Dashboard
- Saldo consolidado multi-conta
- Resumo rápido: entrada/saída do mês
- Últimas 5 movimentações
- Ações rápidas: Transferir, Depositar, PIX, Pagar
- Pull-to-refresh

### Contas & Extrato
- Lista de contas da empresa/filial
- Saldo atual + disponível
- Extrato com scroll infinito
- Filtros: período, tipo (crédito/débito/PIX/TED), valor
- **Comprovante nativo** — compartilhar PDF via Share Sheet
- Exportação CSV (Files app / email)

### Transferências & PIX
- Transferência entre contas internas
- **PIX simulado** — chaves: aleatória, CPF/CNPJ, email, telefone
- Destinatários favoritos
- Validação de limites (diário/mensal/por transação)
- **Idempotência** — chave gerada client-side + confirmação server
- Confirmação com biometria/2FA para valores > limite
- Comprovante instantâneo

### Gestão de Numerário (B2B)
- Visualizar cofres inteligentes por filial
- **Registro de depósito** — simular evento de equipamento
  - Valor, data/hora, cédulas por denominação
  - Foto do comprovante (câmera/galeria)
- Acompanhar status: `DEPOSITADO` → `COLETADO` → `PROCESSADO` → `CREDITADO`
- Conciliação: valor depositado vs. processado
- Notificações push em mudança de status

### Notificações
- Push notifications (Expo Push Service + FCM/APNs)
- Categorias: transferência, depósito, segurança, sistema
- Centro de notificações in-app com histórico
- Deep linking para tela relevante

### Perfil & Configurações
- Dados cadastrais
- Segurança: alterar senha, 2FA, biometria, dispositivos
- Preferências: tema (claro/escuro/sistema), notificações, timeout
- Sobre: versão, termos, política, logs de debug

## Executar Localmente

### Pré-requisitos
- Node.js 20+
- pnpm (recomendado) ou npm/yarn
- **Expo CLI**: `npm install -g @expo/cli`
- **EAS CLI**: `npm install -g eas-cli` (para builds)
- Android Studio / Xcode (para emuladores)

### Desenvolvimento

```bash
# Instalar dependências
pnpm install

# Iniciar Metro bundler
pnpm start

# Opções:
#   a  → Android emulator
#   i  → iOS simulator
#   w  → Web (Expo for Web)
#   s  → Scan QR code no dispositivo físico (Expo Go)
```

### Builds de Desenvolvimento (Development Builds)

```bash
# Criar build customizado com native modules
eas build --profile development --platform android
eas build --profile development --platform ios

# Instalar no dispositivo/emulador
# Android: adb install <path>.apk
# iOS: via TestFlight ou Xcode
```

### Variáveis de Ambiente

```env
# .env (não versionado)
EXPO_PUBLIC_API_URL=https://api.protegepay.local/api
EXPO_PUBLIC_WS_URL=wss://api.protegepay.local/ws
EXPO_PUBLIC_APP_NAME=ProtegePay
EXPO_PUBLIC_ENABLE_MOCK=false
EXPO_PUBLIC_SENTRY_DSN= # opcional
```

## Scripts Disponíveis

```bash
pnpm start            # Expo dev server
pnpm android          # Abre no Android emulator
pnpm ios              # Abre no iOS simulator
pnpm web              # Expo for Web
pnpm lint             # ESLint
pnpm format           # Prettier
pnpm typecheck        # tsc --noEmit
pnpm test             # Jest (unit + component)
pnpm test:watch       # Jest watch mode
pnpm test:coverage    # Cobertura
pnpm test:e2e         # Detox (requer build)
pnpm eas:build:dev    # EAS build development
pnpm eas:build:prod   # EAS build production
pnpm eas:submit       # Submit to stores
```

## Testes

| Tipo | Ferramenta | Comando |
|------|------------|---------|
| Unitários | Jest | `pnpm test` |
| Componentes | Testing Library | `pnpm test` |
| E2E | Detox | `pnpm test:e2e` |
| Cobertura | Jest + Istanbul | `pnpm test:coverage` |

### Cobertura Mínima
- Statements: 75%
- Branches: 70%
- Functions: 75%
- Lines: 75%

## Biometria — Implementação

```typescript
// src/auth/biometrics.ts
import * as LocalAuthentication from 'expo-local-authentication';
import * as SecureStore from 'expo-secure-store';

export async function enableBiometrics(): Promise<boolean> {
  const hasHardware = await LocalAuthentication.hasHardwareAsync();
  const isEnrolled = await LocalAuthentication.isEnrolledAsync();
  
  if (!hasHardware || !isEnrolled) return false;
  
  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: 'Autentique para habilitar biometria',
    fallbackLabel: 'Usar senha do dispositivo',
    cancelLabel: 'Cancelar',
  });
  
  if (result.success) {
    await SecureStore.setItemAsync('biometrics_enabled', 'true');
    return true;
  }
  return false;
}

export async function authenticateWithBiometrics(): Promise<boolean> {
  const enabled = await SecureStore.getItemAsync('biometrics_enabled');
  if (enabled !== 'true') return false;
  
  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: 'Autentique para acessar o ProtegePay',
    fallbackLabel: 'Usar PIN do app',
    cancelLabel: 'Cancelar',
    disableDeviceFallback: false,
  });
  
  return result.success;
}
```

## Offline-First & Sincronização

- **MMKV** para cache de queries (React Query `persistQueryClient`)
- **Outbox pattern local** — mutações offline enfileiradas
- Background sync via `expo-task-manager` + `expo-background-fetch`
- Conflitos resolvidos no servidor (last-write-wins + versionamento)

## Push Notifications

```typescript
// Configuração no app.config.ts
plugins: [
  [
    'expo-notifications',
    {
      icon: './assets/notification-icon.png',
      color: '#0066CC',
      sounds: ['./assets/notification-sound.wav'],
      mode: 'production',
    },
  ],
];
```

- Token FCM/APNs registrado no backend no login
- Tópicos por empresa/filial para broadcast
- Payload com `screen` para deep linking

## CI/CD — EAS Build

```yaml
# .github/workflows/ci.yml
- Install & cache
- Lint + Typecheck
- Jest tests
- Detox (emulador Android no CI)
- EAS Build (development → preview → production)
- EAS Submit (Play Store / App Store)
```

### Perfis EAS

```json
// eas.json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal",
      "android": { "buildType": "apk" },
      "ios": { "simulator": true }
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": { "android": "playStore", "ios": "appStore" }
  }
}
```

## Acessibilidade

- **VoiceOver / TalkBack** — labels, hints, roles corretos
- **Dynamic Type** — suporte a tamanhos de fonte do sistema
- **Contraste** — cores validadas (WCAG AA)
- **Reduce Motion** — `useReducedMotion` hook
- **Focus management** — navegação por teclado/Switch Control

## Próximos Passos

- [ ] Configurar Expo + TypeScript + NativeWind
- [ ] Auth flow: login, biometria, 2FA, device mgmt
- [ ] Dashboard com pull-to-refresh
- [ ] Extrato com infinite scroll + filtros
- [ ] Transferências + PIX + comprovante nativo
- [ ] Gestão de cofres (câmera para comprovante)
- [ ] Push notifications + deep linking
- [ ] Offline queue + background sync
- [ ] Testes Detox fluxos críticos
- [ ] Builds EAS + configuração stores
- [ ] CodePush / Expo Updates para hotfixes
- [ ] App Intents / Siri Shortcuts (iOS)

---

**ProtegePay Mobile** — React Native + Expo + Biometria Nativa  
Parte do ecossistema ProtegePay — consumindo microsserviços via API Gateway.