# Contexto do Projeto — TV Corporativa

Este documento contém tudo que foi discutido e decidido sobre o projeto.
Leia integralmente antes de executar qualquer tarefa.

---

## 1. O que é o projeto

SaaS **multi-tenant** para gestão e reprodução de mídia (imagem e vídeo) em telas
corporativas. Clientes gerenciam playlists e agendas via painel web; as TVs
reproduzem o conteúdo em loop e buscam atualizações por polling a cada 30 segundos.

**Escala-alvo:** 200 clientes × 5 telas = 1.000 players ativos.
**Fase atual:** prospecção — custo de infra inicial ~$0.

---

## 2. Stack (100% decidida — não alterar sem instrução explícita)

| Camada             | Tecnologia                              | Motivo da escolha                                      |
|--------------------|-----------------------------------------|--------------------------------------------------------|
| Framework          | Next.js 14 (App Router) + TypeScript    | Fullstack em 1 repo, SSR, API Routes nativas           |
| Banco + Auth + RLS | Supabase (PostgreSQL)                   | RLS nativo integrado ao Auth, ideal para multi-tenant  |
| Client de dados    | Supabase Client                         | Respeita RLS nativamente (Prisma foi descartado)       |
| Storage de mídia   | Cloudflare R2                           | Egress gratuito — crítico para vídeos em loop          |
| Hospedagem         | Vercel                                  | Integração com Next.js, plano gratuito inicial         |
| Estilização        | Tailwind CSS + shadcn/ui (Radix UI)     | shadcn init via CLI, componentes adicionados sob demanda |
| Testes             | Vitest + React Testing Library          | —                                                      |
| Container          | Docker multi-stage                      | dev e produção via docker-compose                      |

**Decisões descartadas e por quê:**
- **Prisma** → descartado pois roda como `service_role` e bypassa o RLS do Supabase
- **NextAuth** → substituído pelo Supabase Auth (integrado ao RLS)
- **Neon** → preterido pelo Supabase (RLS+Auth integrados, sem config manual de contexto)
- **Websocket para updates** → substituído por polling (1.000 conexões persistentes seria caro)
- **Base64 para imagens no banco** → descartado (infla o banco, sem cache do browser)
- **MEDIA como recurso de permissão próprio** → mídia é governada pela permissão de PLAYLISTS

---

## 3. Arquitetura

```
Vercel (Deploy)
├── Painel Admin  (/app/(admin)/...)       → requer auth
├── Player        (/app/player/[token])    → público, autenticado por token de tela
└── API Routes    (/app/api/...)
    ├── /api/screens/[token]/now           → endpoint de polling do player
    └── /api/media/upload                  → upload para R2

Supabase (Banco + Auth)
Cloudflare R2 (Storage de mídia)
```

**Fluxo do player:**
1. TV abre `/player/[token]`
2. Resolve: token → screen → schedule ativa no horário → playlist → items + media
3. Exibe em loop respeitando `duration` de cada item e a janela de horário da agenda
4. Polling a cada 30s; se `updated_at` mudou, recarrega
5. Sem conexão → continua com último conteúdo em cache local

---

## 4. Entidades e Relacionamentos

| Entidade         | Descrição                                                        |
|------------------|------------------------------------------------------------------|
| `billing_plans`  | 3 planos genéricos com limites (users, screens, playlists)       |
| `tenants`        | Clientes do SaaS; referencia um plano                            |
| `profiles`       | Espelho de `auth.users`; contém `is_system_admin`                |
| `memberships`    | Associação N:N entre users e tenants; a **role vive aqui**       |
| `permissions`    | Bitfield RBAC por (membership × recurso); só para TENANT_USER    |
| `screens`        | TV/tela física; possui token único para o player                 |
| `media`          | Biblioteca de mídia reutilizável por tenant (imagem ou vídeo)    |
| `playlists`      | Lista reutilizável de mídias ordenadas                           |
| `playlist_items` | Item ordenado de uma playlist (referencia media, tem duration)   |
| `schedules`      | Liga screen + playlist + janela de horário (start, end, dias)    |

**Regras de relacionamento:**
- Um tenant tem **apenas 1 TENANT_ADMIN** (índice único parcial no banco)
- Um TENANT_ADMIN pode gerenciar **N tenants**
- Um TENANT_USER pode pertencer a **N tenants**
- A mesma mídia pode ser referenciada por **N playlists** (biblioteca reutilizável)
- Upload de mídia ocorre no contexto de uma playlist, mas vai para a biblioteca do tenant

---

## 5. Schema Completo (PostgreSQL / Supabase)

```sql
-- ENUMS
create type membership_role as enum ('TENANT_ADMIN', 'TENANT_USER');
create type rbac_resource   as enum ('SCREENS', 'PLAYLISTS', 'SCHEDULES', 'USERS');
create type media_type      as enum ('IMAGE', 'VIDEO');

-- BILLING
create table billing_plans (
  id                uuid        primary key default gen_random_uuid(),
  name              text        not null,
  max_tenant_users  int         not null,
  max_screens       int         not null,
  max_playlists     int         not null,
  created_at        timestamptz default now()
);

-- TENANTS
create table tenants (
  id          uuid primary key default gen_random_uuid(),
  name        text not null,
  slug        text not null unique,
  plan_id     uuid not null references billing_plans(id),
  created_at  timestamptz default now()
);

-- PROFILES (espelho de auth.users)
create table profiles (
  id               uuid    primary key references auth.users(id) on delete cascade,
  email            text    not null,
  is_system_admin  boolean not null default false,
  created_at       timestamptz default now()
);

-- Trigger: cria perfil automaticamente ao criar usuário no Supabase Auth
create or replace function handle_new_user() returns trigger as $$
begin
  insert into public.profiles (id, email) values (new.id, new.email);
  return new;
end;
$$ language plpgsql security definer;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function handle_new_user();

-- MEMBERSHIPS
create table memberships (
  id          uuid            primary key default gen_random_uuid(),
  user_id     uuid            not null references profiles(id)  on delete cascade,
  tenant_id   uuid            not null references tenants(id)   on delete cascade,
  role        membership_role not null,
  created_at  timestamptz     default now(),
  unique (user_id, tenant_id)
);
create unique index one_admin_per_tenant on memberships (tenant_id) where role = 'TENANT_ADMIN';

-- PERMISSIONS
create table permissions (
  id             uuid          primary key default gen_random_uuid(),
  membership_id  uuid          not null references memberships(id) on delete cascade,
  resource       rbac_resource not null,
  bitmask        smallint      not null default 0 check (bitmask between 0 and 15),
  unique (membership_id, resource)
);
comment on column permissions.bitmask is 'Read=1, Create=2, Update=4, Delete=8. CRUD=15';

-- SCREENS
create table screens (
  id          uuid primary key default gen_random_uuid(),
  tenant_id   uuid not null references tenants(id) on delete cascade,
  name        text not null,
  token       text not null unique default encode(gen_random_bytes(16), 'hex'),
  created_at  timestamptz default now()
);

-- MEDIA
create table media (
  id          uuid       primary key default gen_random_uuid(),
  tenant_id   uuid       not null references tenants(id) on delete cascade,
  name        text       not null,
  type        media_type not null,
  url         text       not null,
  created_at  timestamptz default now()
);

-- PLAYLISTS
create table playlists (
  id          uuid primary key default gen_random_uuid(),
  tenant_id   uuid not null references tenants(id) on delete cascade,
  name        text not null,
  created_at  timestamptz default now()
);

-- PLAYLIST ITEMS
create table playlist_items (
  id           uuid primary key default gen_random_uuid(),
  playlist_id  uuid not null references playlists(id) on delete cascade,
  media_id     uuid not null references media(id)     on delete restrict,
  position     int  not null,
  duration     int  not null check (duration > 0),
  unique (playlist_id, position)
);

-- SCHEDULES
create table schedules (
  id            uuid       primary key default gen_random_uuid(),
  tenant_id     uuid       not null references tenants(id)   on delete cascade,
  screen_id     uuid       not null references screens(id)   on delete cascade,
  playlist_id   uuid       not null references playlists(id) on delete restrict,
  start_time    time       not null,
  end_time      time       not null,
  days_of_week  smallint[] not null default '{0,1,2,3,4,5,6}',
  created_at    timestamptz default now(),
  constraint valid_time_range check (end_time > start_time)
);
```

---

## 6. RBAC — Sistema de Permissões

### Roles e resolução de acesso (em ordem de prioridade)

```
1. profiles.is_system_admin = true  → permite tudo, em qualquer tenant
2. memberships.role = 'TENANT_ADMIN' no tenant → CRUD completo no tenant
3. memberships.role = 'TENANT_USER'  no tenant → checa permissions.bitmask
4. sem membership no tenant          → nega tudo
```

### Bitfield CRUD

| Operação | Bit    | Decimal |
|----------|--------|---------|
| Read     | `0001` | 1       |
| Create   | `0010` | 2       |
| Update   | `0100` | 4       |
| Delete   | `1000` | 8       |

Exemplos: `Read+Create = 3`, `CRUD completo = 15`, `somente leitura = 1`.

### Recursos de permissão

`SCREENS` · `PLAYLISTS` · `SCHEDULES` · `USERS`

Mídia não é recurso próprio — é governada pela permissão de `PLAYLISTS`.

### Função central de autorização (RLS)

```sql
create or replace function can_access(
  p_tenant_id uuid, p_resource rbac_resource, p_op_bit int
) returns boolean as $$
declare
  v_uid    uuid := auth.uid();
  v_member memberships%rowtype;
  v_perm   permissions%rowtype;
begin
  if exists (select 1 from profiles where id = v_uid and is_system_admin) then
    return true;
  end if;
  select * into v_member from memberships where user_id = v_uid and tenant_id = p_tenant_id;
  if not found then return false; end if;
  if v_member.role = 'TENANT_ADMIN' then return true; end if;
  select * into v_perm from permissions where membership_id = v_member.id and resource = p_resource;
  if not found then return false; end if;
  return (v_perm.bitmask & p_op_bit) = p_op_bit;
end;
$$ language plpgsql security definer stable;
```

Cada tabela tem 4 policies usando `can_access(tenant_id, 'RECURSO', bit)`.
O client do Supabase usado no painel sempre respeita o RLS via sessão do usuário.
O client `admin` (service_role) é usado **somente** em operações privilegiadas server-side.

---

## 7. Billing — Limites por Plano

| Plano      | max_tenant_users | max_screens | max_playlists |
|------------|-----------------|-------------|---------------|
| Starter    | 3               | 5           | 10            |
| Pro        | 10              | 25          | 50            |
| Enterprise | 100             | 250         | 500           |

Limites aplicados por triggers `BEFORE INSERT` no banco — não no código da aplicação.

---

## 8. Estrutura de Pastas

```
c:/Users/Documentos/tv-corpo/
├── src/
│   ├── app/
│   │   ├── (admin)/              # painel (requer auth)
│   │   │   ├── dashboard/
│   │   │   ├── screens/          # CRUD de TVs
│   │   │   ├── playlists/        # CRUD + biblioteca de mídia
│   │   │   ├── schedules/        # CRUD de agendas
│   │   │   ├── users/            # CRUD de usuários + config de permissões
│   │   │   └── layout.tsx
│   │   ├── player/[token]/       # view fullscreen da TV (público via token)
│   │   └── api/
│   │       ├── screens/[token]/now/  # polling do player
│   │       └── media/upload/         # upload para R2
│   ├── lib/
│   │   ├── supabase/
│   │   │   ├── server.ts         # client para Server Components (usa cookies)
│   │   │   ├── client.ts         # client para Client Components
│   │   │   └── admin.ts          # client service_role (server-only, bypassa RLS)
│   │   ├── r2/
│   │   │   ├── client.ts         # instância do S3Client para R2
│   │   │   └── upload.ts         # helpers: URL pré-assinada, URL pública, delete
│   │   └── rbac/
│   │       └── index.ts          # Permission enum + can() + combine()
│   ├── types/
│   │   └── database.types.ts     # tipos gerados via supabase gen types
│   ├── components/
│   │   ├── admin/
│   │   └── player/
│   └── tests/
│       └── setup.ts
├── supabase/
│   ├── config.toml
│   └── migrations/               # migrations em ordem cronológica
├── Dockerfile                    # multi-stage: deps → builder → runner
├── docker-compose.yml            # produção
├── docker-compose.dev.yml        # desenvolvimento (hot reload)
├── components.json               # config do shadcn/ui
└── .env.example
```

---

## 9. Conventions de Desenvolvimento

### Commits — semânticos em português

```
feat:     nova funcionalidade
chore:    configuração, build, tooling
fix:      correção de bug
test:     testes
refactor: refatoração sem mudança de comportamento
docs:     documentação
```

Exemplos corretos:
- `feat: adiciona migration da tabela schedules`
- `chore: configura Docker multi-stage`
- `test: adiciona testes unitários do helper RBAC`

Commits devem ser **atômicos** — um commit por mudança lógica.

### Branches

```
feat/nome-em-kebab-case
fix/nome-em-kebab-case
chore/nome-em-kebab-case
```

### PRs e dependências

Se uma feature depende de outra ainda não mergeada, a branch base deve ser
a branch da feature dependente (não `main`). Após o merge da base, fazer
rebase da branch dependente em `main`.

### Regras gerais de código

- **TypeScript obrigatório** — zero arquivos `.js` novos
- **Paths relativos** — nunca paths absolutos
- **Componentes shadcn** → sempre via `npx shadcn@latest add <componente>`; nunca copiados manualmente
- **Arquivos com gerador CLI** (tsconfig, migrations, package.json) → sempre via CLI
- **Arquivos de código** (componentes, hooks, utils, types) → criar diretamente
- **Testes unitários** em todo módulo de `lib/`

---

## 10. Status do Sprint 1 (Setup + Migrations)

### PRs planejadas e dependências

```
main
└── PR-01: feat/setup-projeto              ← Next.js + Docker + shadcn + Vitest
    ├── PR-02: feat/config-supabase        ← clients + middleware + supabase CLI init
    │   └── PR-03: feat/migrations-banco   ← schema completo + RLS + triggers + seed
    └── PR-04: feat/config-r2              ← R2 client + helpers (paralelo ao PR-02)
```

### Ordem de merge

```
1. PR-01 → main
2. PR-02 → main  (após PR-01)
3. PR-04 → main  (após PR-01, paralelo ao PR-02)
4. PR-03 → main  (após PR-02)
```

### Migrations em ordem (supabase/migrations/)

1. `create_enums`
2. `create_billing_plans`
3. `create_tenants`
4. `create_profiles` + trigger de criação automática de perfil
5. `create_memberships` + índice único de admin por tenant
6. `create_permissions`
7. `create_core_tables` (screens, media, playlists, playlist_items, schedules)
8. `add_billing_triggers` (enforce_screen_limit, enforce_user_limit, enforce_playlist_limit)
9. `add_rls_policies` (função can_access + policies de todas as tabelas)
10. `seed_billing_plans` (Starter, Pro, Enterprise)

---

## 11. Variáveis de Ambiente

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Cloudflare R2
R2_ACCOUNT_ID=
R2_ACCESS_KEY_ID=
R2_SECRET_ACCESS_KEY=
R2_BUCKET_NAME=
R2_PUBLIC_URL=

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

---

## 12. Seu papel neste projeto

Você atua como **desenvolvedor** implementando as decisões já tomadas pelo Tech Lead.

- **Não questione** decisões de stack ou arquitetura já registradas neste documento
- **Questione** qualquer ambiguidade de implementação antes de assumir
- **Siga** as conventions de commit, branch e código sem exceção
- **Reporte erros** antes de tentar corrigi-los autonomamente
- **Confirme** a conclusão de cada tarefa antes de prosseguir
- Ao receber uma tarefa, verifique se há dependência de outra branch/PR ainda aberta
