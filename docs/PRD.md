# PRD - CRM Imobiliário SaaS Multi-tenant

**Versão**: 1.0  
**Data**: Setembro 2025  
**Status**: Em desenvolvimento

## 📋 Índice

1. [Visão Geral](#1-visão-geral)
2. [Arquitetura e Stack Tecnológica](#2-arquitetura-e-stack-tecnológica)
3. [Estrutura do Projeto](#3-estrutura-do-projeto)
4. [Segurança](#4-segurança)
5. [Multi-tenancy](#5-multi-tenancy)
6. [Funcionalidades Core](#6-funcionalidades-core)
7. [API e Integrações](#7-api-e-integrações)
8. [Design System e UI/UX](#8-design-system-e-uiux)
9. [Configurações e Variáveis de Ambiente](#9-configurações-e-variáveis-de-ambiente)
10. [Documentação e Padrões](#10-documentação-e-padrões)
11. [Roadmap de Desenvolvimento](#11-roadmap-de-desenvolvimento)
12. [Recursos Adicionais](#12-recursos-adicionais)

---

## 1. Visão Geral

### 1.1 Objetivo

Desenvolver uma plataforma SaaS multi-tenant para gestão imobiliária completa, com CRM integrado, sites white-label personalizáveis e sistema hierárquico de imobiliárias (master + filiais).

### 1.2 Características Principais

- **Multi-tenancy**: Isolamento completo de dados por tenant.
- **White-label**: Sites personalizáveis por domínio.
- **Hierarquia**: Master (imobiliária principal) + Filiais.
- **API-first**: Integração com portais e sistemas externos.
- **Escalabilidade**: Arquitetura preparada para crescimento horizontal.

---

## 2. Arquitetura e Stack Tecnológica

### 2.1 Backend

#### Core

- **Runtime**: Node.js 20.x LTS
- **Framework**: NestJS 10.x (modular, DI, guards, interceptors, pipes)
- **ORM**: Prisma 5.x (multi-schema, migrations, type-safe)

#### Banco de Dados

- **Produção**: Supabase (PostgreSQL 15+)
  - Connection pooling (PgBouncer)
  - Row Level Security (RLS)
  - Realtime subscriptions
- **Desenvolvimento**: PostgreSQL 15 (Docker)

#### Cache e Filas

- **Redis 7.x**: sessões, cache, rate limiting.
- **BullMQ**: jobs assíncronos (emails, notificações, imagens, portais).

### 2.2 Frontend

#### Web CRM

- **Framework**: Next.js 15.x (App Router)
- **UI Library**: React 19
- **Formulários**: React Hook Form + Zod
- **Estilização**: TailwindCSS 4.x + shadcn/ui
- **Estado**: Zustand (cliente) + React Query (server state)
- **Validação**: Zod alinhado ao backend

#### Sites White-label

- **Framework**: Next.js 15.x (App Router)
- **Rendering**: SSR + ISR (Incremental Static Regeneration)
- **SEO**: next-seo + sitemap dinâmico
- **Estilização**: TailwindCSS + tema dinâmico por tenant

### 2.3 Monorepo

#### Gerenciador

- **Turborepo** ou **Nx** para cache de build, orquestração de tasks e dependency graph.

#### Estrutura Proposta

```
crm/
├── apps/
│   ├── api/              # Backend NestJS
│   ├── web/              # CRM (Next.js)
│   └── site-wl/          # Site white-label (Next.js)
├── packages/
│   ├── sdk/              # SDK TypeScript (OpenAPI)
│   ├── ui/               # Design system (shadcn/ui + custom)
│   ├── utils/            # Helpers compartilhados
│   ├── types/            # Tipos TypeScript compartilhados
│   ├── validators/       # Schemas Zod compartilhados
│   └── config/           # Configurações compartilhadas
├── infra/
│   ├── docker/           # Dockerfiles
│   ├── k8s/              # Kubernetes manifests (futuro)
│   └── terraform/        # IaC (futuro)
├── docs/
│   ├── api/              # Documentação OpenAPI
│   ├── guides/           # Guias de desenvolvimento
│   └── architecture/     # Diagramas e ADRs
├── turbo.json
├── package.json
└── README.md
```

---

## 3. Estrutura do Projeto

### 3.1 Backend (apps/api)

```
apps/api/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   ├── common/
│   │   ├── decorators/
│   │   ├── guards/
│   │   ├── interceptors/
│   │   ├── filters/
│   │   ├── pipes/
│   │   └── middleware/
│   ├── config/
│   ├── modules/
│   │   ├── auth/
│   │   ├── tenants/
│   │   ├── users/
│   │   ├── properties/
│   │   ├── leads/
│   │   ├── api-keys/
│   │   ├── media/
│   │   ├── webhooks/
│   │   └── white-label/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   ├── seed.ts
│   │   └── migrations/
│   └── utils/
├── test/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── Dockerfile
├── .env.example
├── nest-cli.json
├── tsconfig.json
└── package.json
```

### 3.2 Frontend CRM (apps/web)

```
apps/web/
├── src/
│   ├── app/
│   │   ├── (auth)/
│   │   ├── (dashboard)/
│   │   ├── api/
│   │   └── layout.tsx
│   ├── components/
│   ├── hooks/
│   ├── lib/
│   ├── store/
│   ├── styles/
│   └── types/
├── public/
├── Dockerfile
├── next.config.js
├── tailwind.config.ts
└── package.json
```

### 3.3 Site White-label (apps/site-wl)

```
apps/site-wl/
├── src/
│   ├── app/
│   ├── components/
│   ├── lib/
│   └── styles/
├── Dockerfile
└── package.json
```

---

## 4. Segurança

### 4.1 Autenticação e Autorização

#### JWT Strategy

```typescript
{
  sub: userId,
  email: string,
  tenantId: string,
  role: 'owner' | 'admin' | 'gestor' | 'corretor',
  iat: timestamp,
  exp: timestamp
}
// Access Token: 15 minutos
// Refresh Token: 7 dias (cookie httpOnly)
```

- **Access Token** via header `Authorization: Bearer <token>`.
- **Refresh Token** em cookie httpOnly seguro com rotação.
- **Blacklist** de tokens em Redis.

#### Roles e Permissões (RBAC)

```typescript
enum Role {
  OWNER = "owner",
  ADMIN = "admin",
  GESTOR = "gestor",
  CORRETOR = "corretor",
}

const permissions = {
  OWNER: ["*"],
  ADMIN: ["tenants:*", "users:*"],
  GESTOR: ["properties:*", "leads:*"],
  CORRETOR: ["properties:read", "leads:manage"],
};
```

### 4.2 Segurança na API

- **Helmet** com CSP, HSTS, frameguard, XSS filter, noSniff, referrer policy.
- **Rate limiting** (Throttle) por IP, API Key e tentativas de login.
- **Validação** com Zod em DTOs.
- **CORS** dinâmico com lista branca e domínios white-label.

### 4.3 Segurança no Banco de Dados

- **RLS** em todas as tabelas com `tenant_id` via `set_config('app.tenant_id')`.
- **Policies** para isolamento e leitura pública (sites WL).
- **Criptografia**: senhas (bcrypt 12), dados sensíveis (AES-256-GCM), API Keys (hash SHA-256 + salt).

### 4.4 Segurança no Frontend

- **Security headers** (CSP, HSTS, frame-options, nosniff, referrer policy).
- **XSS**: sanitização (DOMPurify), validação de URLs.
- **CSRF**: tokens em forms críticos.
- **Storage**: evitar tokens em localStorage; usar cookies httpOnly.

### 4.5 Auditoria e Logging

- Estrutura de logs com metadata (tenant, user, ação, IP, user-agent).
- Eventos auditados: autenticação, CRUD, permissões, dados sensíveis.
- Integração: Winston/Morgan (dev), Sentry + Datadog/NewRelic (prod).

---

## 5. Multi-tenancy

### 5.1 Modelo de Dados

Modelos principais definidos em Prisma para Tenants, Users, UserBranch, Properties, PropertyBranchVisibility, Leads, ApiKeys e Activities, contemplando hierarquia master/filiais, visibilidade de imóveis e auditoria. (Ver anexo de schema completo no repositório Prisma).

### 5.2 Hierarquia de Tenants e Funcionários

- **Estrutura**: Master → Filiais com níveis OWNER (5), DIRETOR (4), GERENTE (3), CORRETOR (2), ATENDENTE (1).
- **Regra**: Usuários pertencem ao master, com associação N:N a filiais via `UserBranch` (indicando gerente, permissões).
- **Imóveis**: cadastrados em uma filial (`branchId`), mas visíveis em múltiplas via `PropertyBranchVisibility`.

### 5.2.4 Serviços-chave

- **UsersService**: criação de usuário, vínculo com filiais, listagem de filiais, cálculo de nível por cargo.
- **PropertiesService**: criação de imóveis com visibilidade multi-filial, busca por filial, atualização de visibilidade, geração de códigos.
- **TenantsService**: criação de master/filiais, listagem de filiais, validação de hierarquia.
- **Guards**: `BranchAccessGuard` (acesso por filial) e `HierarchyGuard` (nível hierárquico).
- **Middleware**: `TenantMiddleware` injeta tenantId pelo JWT/header/domínio e executa `set_config` para RLS.

---

## 6. Funcionalidades Core

### 6.1 CRM - Kanban de Leads

- **Interface** moderna com drag & drop (dnd-kit), atualizações em tempo real (WebSockets), visão Kanban/Tabela, cards com dados essenciais e ações rápidas.
- **Pipeline** configurável por tenant (`defaultPipeline`).
- **Modelo Lead** com dados de cliente, imóvel, origem, pipeline, atribuição, notas, atividades, timestamps e tags.
- **WebSockets**: gateway `/crm` (NestJS) broadcast por tenant; frontend assina `lead:updated` e `lead:created`.
- **KanbanBoard**: atualização otimista via React Query + API REST (`PATCH /leads/:id/stage`).
- **Endpoints**: CRUD completo de leads, movimentação de stage, atribuição, notas, atividades, conversão, perda, webhook de entrada.

### 6.2 Módulo de Autenticação

Endpoints: `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/forgot-password`, `/auth/reset-password`, `/auth/mfa/enable`, `/auth/mfa/verify`.

### 6.3 Módulo de Imóveis

- **Modelo** expandido com tipos, finalidades, localização, valores, amenidades, mídia e status.
- **Geração de código** por filial (sigla + sequencial).
- **Upload** padronizado de imagens (S3/Cloudinary) com variantes, reorder, imagem principal.
- **Endpoints**: listagem com filtros avançados, CRUD, upload/gestão de imagens, visibilidade multi-filial, publish/unpublish, destaque, buscas públicas.
- **DTOs** validados com Zod (regras de integridade, exemplos).

---

## 7. API e Integrações

- **SDK TypeScript** gerado via OpenAPI.
- **Webhooks** para leads e portais.
- **Integrações** planejadas: WhatsApp, portais imobiliários (ZAP, OLX, VivaReal), notificações, analytics (GA4, Meta Pixel), automações futuras.

---

## 8. Design System e UI/UX

### 8.1 Site Institucional (Marketing/Landing Page)

#### 8.1.1 Paleta de Cores

```css
:root {
  /* Primary - Azul Escuro */
  --primary-900: #0a1628;
  --primary-800: #0f2340;
  --primary-700: #1a3a5c;
  --primary-600: #2e5984;
  --primary-500: #4b7ba8;

  /* Accent - Azul Vibrante */
  --accent-500: #3b82f6;
  --accent-600: #2563eb;

  /* Neutral */
  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-900: #111827;

  /* Semantic */
  --success: #10b981;
  --warning: #f59e0b;
  --error: #ef4444;
  --info: #3b82f6;
}
```

#### 8.1.2 Estrutura da Landing Page

```
Landing Page (/)
├── Header/Navbar
│   ├── Logo
│   ├── Menu (Funcionalidades, Planos, Sobre, Contato)
│   ├── Botão Login
│   └── CTA "Criar Conta"
├── Hero Section (headline, subtítulo, CTAs, mídia)
├── Features Section (CRM Inteligente, Sites WL, Multi-filiais, Leads, Relatórios, Integrações)
├── How It Works Section (4 passos)
├── Pricing Section (Free, Basic, Pro, Enterprise)
├── Testimonials Section
├── FAQ Section
├── CTA Final
└── Footer (links rápidos, redes, contato, copyright)
```

#### 8.1.3 Animações e Interações

- **Smooth scroll**: utilitário JS com `scrollIntoView`.
- **Framer Motion**: variantes `fadeInUp`, `staggerChildren` para animações on-scroll.

### 8.2 Painel Administrativo (CRM)

#### 8.2.1 Layout Structure

```
Dashboard Layout
├── Sidebar (280px)
│   ├── Logo
│   ├── Menu (Dashboard, CRM, Imóveis, Clientes, Agenda, Relatórios, Filiais, Usuários, Site WL, Integrações, Config)
│   ├── User Menu (avatar, nome, filial, logout)
│   └── Theme Toggle
└── Main Content
    ├── Top Bar (breadcrumbs, busca global, notificações, avatar)
    └── Content Area (páginas específicas)
```

#### 8.2.2 Tema Dark/Light

- **Contexto** com `ThemeProvider` custom (localStorage + classe `light/dark`).
- **Tema Toggle** com ícones `Sun/Moon` (lucide-react) e estilos responsivos.

#### 8.2.3 Variáveis CSS

- Definição de tokens (`--background`, `--foreground`, `--card`, `--primary`, `--sidebar`, `--border`, `--radius`) para tema claro/escuro.
- Uso de Tailwind `@layer base` para aplicar `bg-background` e `text-foreground` globais.

#### 8.2.4 Componentes Responsivos

- **DashboardLayout** com sidebar desktop, overlay mobile, top bar e main responsivo.
- Breakpoints Tailwind: `sm (640)`, `md (768)`, `lg (1024)`, `xl (1280)`, `2xl (1536)`.

### 8.3 Site White-label (Clientes Finais)

#### 8.3.1 Estrutura de Páginas

```
Home (/)
├── Hero com busca
├── Filtros rápidos
├── Destaques
├── Sobre
└── Contato

Imóveis (/imoveis)
├── Filtros laterais
├── Grid
├── Paginação
└── Ordenação

Detalhes (/imoveis/[code])
├── Galeria
├── Informações
├── Mapa
├── Tour virtual
├── Formulário
└── Relacionados

Sobre (/sobre)
Contato (/contato)
```

#### 8.3.2 Configuração de Tema por Tenant

- Funções `getTenantConfig` (fetch por domínio) e `applyTheme` (CSS custom properties, fontes, CSS customizado).
- Config abrange cores, logo, favicon, fontes, CSS adicional, contato, redes sociais, SEO.

---

## 9. Configurações e Variáveis de Ambiente

### 9.1 Backend (.env)

Variáveis principais: `NODE_ENV`, `PORT`, `APP_URL`, `DATABASE_URL`, `DIRECT_URL`, `REDIS_URL`, segredos JWT, credenciais S3/Cloudinary, SMTP, WhatsApp API, Sentry, rate limiting, CORS.

### 9.2 Frontend CRM (.env.local)

`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL`, `NEXT_PUBLIC_APP_NAME`, `NEXT_PUBLIC_GOOGLE_MAPS_KEY`, `NEXT_PUBLIC_SENTRY_DSN`.

### 9.3 Site White-label (.env.local)

`NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_GOOGLE_MAPS_KEY`, `NEXT_PUBLIC_RECAPTCHA_SITE_KEY`.

---

## 10. Documentação e Padrões

### 10.1 Swagger/OpenAPI

- Configuração em `main.ts` (NestJS) com `DocumentBuilder` (titulo, descrição, versão, bearer auth, api key, tags).
- Swagger UI servido em `/api/docs` com customizações (persist auth, request duration, doc expansion none, filter, request headers).

### 10.2 Padrões de Código

#### Backend (NestJS)

- Serviços com comentários de responsabilidades e `@throws`.
- Arquivos até 500 linhas, métodos privados com prefixo `private`, comentários em português, nomes em inglês.

#### Frontend (React/Next.js)

- Hooks documentados (ex.: `useLeads` com websocket e drag & drop).
- Atualização otimista com fallback, toast em erros, React Query + Zustand.

### 10.3 Testes

#### Backend (Jest + Supertest)

- Exemplos de testes para `PropertiesService` (código único, permissões, mocks Prisma).
- Comandos: `npm test`, `npm test -- --coverage`.

#### Frontend (Jest + React Testing Library)

- Testes de renderização de colunas, drag-and-drop de Kanban.
- Comandos: `npm test`, `npm test -- --watch`.

---

## 11. Roadmap de Desenvolvimento

### MVP (Fase 1 - 2 meses)

- [x] Estrutura do monorepo
- [x] Setup Docker + Docker Compose
- [x] Modelo de dados Prisma
- [ ] API de autenticação (JWT + Refresh)
- [ ] CRUD Tenants (master + filiais)
- [ ] CRUD Usuários (hierarquia)
- [ ] CRUD Imóveis (upload imagens)
- [ ] Visibilidade multi-filial
- [ ] CRM Kanban básico (sem tempo real)
- [ ] API Keys para integrações
- [ ] Site WL básico (busca + detalhes)
- [ ] RLS no Postgres
- [ ] Documentação Swagger

### Fase 2 (1-2 meses)

- [ ] WebSockets tempo real CRM
- [ ] Relatórios e dashboards
- [ ] Sistema de notificações
- [ ] Integração WhatsApp
- [ ] Webhooks para portais
- [ ] Gestão de agenda
- [ ] Multi-idioma
- [ ] Testes automatizados (70%+ coverage)

### Fase 3 (2-3 meses)

- [ ] Integração com portais (ZAP, OLX, VivaReal)
- [ ] Automação de marketing
- [ ] Contratos digitais e assinatura
- [ ] App mobile (React Native)
- [ ] Faturamento automatizado
- [ ] Analytics avançado

---

## 12. Recursos Adicionais

### Comandos Úteis

```bash
# Desenvolvimento
yarn dev              # Rodar todos os apps
yarn dev:api          # Apenas API
yarn dev:web          # Apenas CRM
yarn dev:site-wl      # Apenas Site WL

# Build
yarn build            # Build todos os apps
yarn build:api        # Build apenas API

# Testes
yarn test             # Testes gerais
yarn test --watch     # Watch mode
yarn test --coverage  # Coverage

# Prisma
yarn prisma:generate  # Gerar Prisma Client
yarn prisma:migrate   # Rodar migrations
yarn prisma:studio    # Prisma Studio
yarn prisma:seed      # Seed do banco

# Docker
docker-compose up            # Subir ambiente
docker-compose down          # Derrubar
docker-compose logs -f api   # Logs API

yarn lint             # ESLint
yarn format           # Prettier
```

### Links Importantes

- **Swagger UI**: http://localhost:4000/api/docs
- **Prisma Studio**: http://localhost:5555
- **CRM**: http://localhost:3000
- **Site WL**: http://localhost:3001
  g
