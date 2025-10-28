Perfeito 🎯 — aqui vai **tudo completo e revisado**, do zero, com **enums nativos no Supabase**, **sessão exclusiva com TTL e takeover seguro**, e **arquitetura Flutter limpa e offline-first**.

---

# 🧱 SUPABASE — SCHEMA COMPLETO

```sql
-- ===========================================================
-- 🎤 APP DE BATALHAS DE RIMA - SUPABASE DATABASE STRUCTURE
-- ===========================================================

create extension if not exists "uuid-ossp";
create extension if not exists "pgcrypto";

-- ===========================================================
-- ENUMS
-- ===========================================================
create type battle_type as enum ('1x1', '2x2', '3x3');
create type battle_mode as enum ('sangue', 'conhecimento');
create type battle_status as enum ('draft', 'scheduled', 'running', 'finished');

-- ===========================================================
-- USERS / PROFILES
-- ===========================================================
create table profiles (
  id uuid primary key default uuid_generate_v4(),
  username text unique not null,
  display_name text,
  avatar_url text,
  created_at timestamptz default now()
);

-- ===========================================================
-- HOUSES (casas de batalha)
-- ===========================================================
create table houses (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  description text,
  location text,
  created_by uuid references profiles(id) on delete cascade,
  created_at timestamptz default now()
);

-- ===========================================================
-- HOUSES ADMINS
-- ===========================================================
create table house_admins (
  id uuid primary key default uuid_generate_v4(),
  house_id uuid references houses(id) on delete cascade,
  profile_id uuid references profiles(id) on delete cascade,
  created_at timestamptz default now(),
  unique (house_id, profile_id)
);

-- ===========================================================
-- BEATS
-- ===========================================================
create table beats (
  id uuid primary key default uuid_generate_v4(),
  title text not null,
  file_url text not null,
  genre text,
  subgenre text,
  duration_seconds int,
  created_by uuid references profiles(id) on delete cascade,
  is_public boolean default true,
  price_cents int default 0,
  created_at timestamptz default now()
);

-- ===========================================================
-- PLAYLISTS
-- ===========================================================
create table playlists (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  description text,
  created_by uuid references profiles(id) on delete cascade,
  created_at timestamptz default now()
);

create table playlist_beats (
  playlist_id uuid references playlists(id) on delete cascade,
  beat_id uuid references beats(id) on delete cascade,
  primary key (playlist_id, beat_id)
);

-- ===========================================================
-- BATTLES
-- ===========================================================
create table battles (
  id uuid primary key default uuid_generate_v4(),
  title text not null,
  description text,
  type battle_type not null,
  mode battle_mode not null,
  house_id uuid references houses(id) on delete set null,
  created_by uuid references profiles(id) on delete cascade,
  created_at timestamptz default now(),
  status battle_status default 'draft' not null,
  active_session jsonb
);

-- ===========================================================
-- INSCRIÇÕES
-- ===========================================================
create table battle_signups (
  id uuid primary key default uuid_generate_v4(),
  battle_id uuid references battles(id) on delete cascade,
  profile_id uuid references profiles(id) on delete cascade,
  team_number int default 1,
  created_at timestamptz default now(),
  unique (battle_id, profile_id)
);

-- ===========================================================
-- ROUNDS
-- ===========================================================
create table battle_rounds (
  id uuid primary key default uuid_generate_v4(),
  battle_id uuid references battles(id) on delete cascade,
  round_number int not null,
  beat_id uuid references beats(id),
  has_time boolean default true,
  duration_seconds int default 60,
  created_at timestamptz default now(),
  unique (battle_id, round_number)
);

-- ===========================================================
-- FUNÇÃO DE PERMISSÃO
-- ===========================================================
create or replace function app.is_battle_admin(p_battle_id uuid, p_user_id uuid)
returns boolean language sql stable as $$
  select case
    when exists (select 1 from battles b where b.id = p_battle_id and b.created_by = p_user_id) then true
    when exists (
      select 1 from battles b
      join houses h on h.id = b.house_id
      join house_admins ha on ha.house_id = h.id
      where b.id = p_battle_id and ha.profile_id = p_user_id
    ) then true
    else false
  end;
$$;

-- ===========================================================
-- RPCS DE SESSÃO EXCLUSIVA COM TTL
-- ===========================================================

create or replace function app.acquire_battle_session(
  p_battle_id uuid,
  p_device_id text,
  p_ttl_seconds int default 90
)
returns jsonb language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
  v_row record;
  v_now timestamptz := now();
  v_expired boolean := false;
  v_new jsonb;
  v_active jsonb;
begin
  if v_user_id is null then
    raise exception 'unauthenticated';
  end if;

  select * into v_row from battles where id = p_battle_id for update;
  if not found then
    raise exception 'battle_not_found';
  end if;

  v_active := v_row.active_session;

  if v_active is not null then
    if (v_active->>'last_heartbeat')::timestamptz < v_now - ((v_active->>'ttl_seconds')::int * interval '1 second') then
      v_expired := true;
    end if;
  end if;

  if v_active is null or v_expired then
    v_new := jsonb_build_object(
      'profile_id', v_user_id,
      'device_id', p_device_id,
      'acquired_at', v_now,
      'last_heartbeat', v_now,
      'ttl_seconds', p_ttl_seconds,
      'is_offline', false
    );
    update battles set active_session = v_new where id = p_battle_id;
    return v_new;
  end if;

  if (v_active->>'profile_id')::uuid = v_user_id then
    v_new := jsonb_set(v_active, '{last_heartbeat}', to_jsonb(v_now::text));
    update battles set active_session = v_new where id = p_battle_id;
    return v_new;
  end if;

  raise exception 'session_in_use';
end;
$$;

create or replace function app.send_heartbeat(p_battle_id uuid)
returns void language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
  v_now timestamptz := now();
begin
  update battles
  set active_session = jsonb_set(active_session, '{last_heartbeat}', to_jsonb(v_now::text))
  where id = p_battle_id
  and (active_session->>'profile_id')::uuid = v_user_id;
end;
$$;

create or replace function app.release_battle_session(p_battle_id uuid)
returns void language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
begin
  update battles
  set active_session = null
  where id = p_battle_id
  and (active_session->>'profile_id')::uuid = v_user_id;
end;
$$;

create or replace function app.override_battle_session(
  p_battle_id uuid,
  p_device_id text
)
returns jsonb language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
  v_now timestamptz := now();
  v_new jsonb;
begin
  if not app.is_battle_admin(p_battle_id, v_user_id) then
    raise exception 'permission_denied';
  end if;

  v_new := jsonb_build_object(
    'profile_id', v_user_id,
    'device_id', p_device_id,
    'acquired_at', v_now,
    'last_heartbeat', v_now,
    'ttl_seconds', 90,
    'is_offline', false
  );
  update battles set active_session = v_new where id = p_battle_id;
  return v_new;
end;
$$;

create or replace function app.cleanup_expired_sessions()
returns int language plpgsql security definer as $$
declare
  v_count int;
begin
  update battles
  set active_session = null
  where active_session is not null
  and (active_session->>'last_heartbeat')::timestamptz < now() - ((active_session->>'ttl_seconds')::int * interval '1 second');
  get diagnostics v_count = row_count;
  return coalesce(v_count,0);
end;
$$;

-- ===========================================================
-- RLS POLICIES
-- ===========================================================
alter table profiles enable row level security;
alter table houses enable row level security;
alter table beats enable row level security;
alter table battles enable row level security;

create policy "read all" on profiles for select using (true);
create policy "read all" on houses for select using (true);
create policy "read all" on beats for select using (true);
create policy "read all" on battles for select using (true);
create policy "insert own battle" on battles for insert with check (auth.uid() = created_by);
```

---

# 🧩 FLUTTER — CLEAN ARCHITECTURE + OFFLINE

### 📂 Estrutura de diretórios

```
lib/
 ├── core/
 │    ├── error/
 │    ├── network/
 │    ├── storage/
 │    └── utils/
 ├── data/
 │    ├── datasources/
 │    │     ├── supabase/
 │    │     └── local/
 │    ├── models/
 │    ├── repositories_impl/
 ├── domain/
 │    ├── entities/
 │    ├── repositories/
 │    └── usecases/
 ├── presentation/
 │    ├── cubits/
 │    ├── pages/
 │    └── widgets/
 └── main.dart
```

---

### 🧠 Fluxo de Batalha (Online e Offline)

1. Usuário cria ou baixa a batalha (`BattleEntity`) e os beats associados.
2. App tenta adquirir a sessão (`acquire_battle_session`).
3. Se offline, cria sessão local com flag `isOffline = true`.
4. App executa rounds usando beats locais (cache).
5. Ao reconectar, o app:

   * Envia `release_battle_session`.
   * Sincroniza resultados e registros locais.

---

### 🧩 Exemplo de Entity (Domain)

```dart
class BattleSession {
  final String profileId;
  final String deviceId;
  final DateTime acquiredAt;
  final DateTime lastHeartbeat;
  final int ttlSeconds;
  final bool isOffline;

  bool get isExpired =>
      DateTime.now().difference(lastHeartbeat).inSeconds > ttlSeconds;

  BattleSession({
    required this.profileId,
    required this.deviceId,
    required this.acquiredAt,
    required this.lastHeartbeat,
    this.ttlSeconds = 90,
    this.isOffline = false,
  });

  BattleSession copyWith({DateTime? heartbeat}) => BattleSession(
        profileId: profileId,
        deviceId: deviceId,
        acquiredAt: acquiredAt,
        lastHeartbeat: heartbeat ?? lastHeartbeat,
        ttlSeconds: ttlSeconds,
        isOffline: isOffline,
      );
}
```

---

### 💾 Offline-first (armazenamento local)

Use **Isar** ou **Hive**:

* Tabela local `LocalBattle` com rounds e beats.
* Flag `pendingSync` para batalhas criadas offline.
* Ao reconectar → sincroniza com Supabase (`upsert`).

---

### ⚙️ Data Layer (Exemplo)

```dart
class SupabaseBattleDataSource {
  final SupabaseClient client;

  SupabaseBattleDataSource(this.client);

  Future<BattleSession> acquireSession(String battleId, String deviceId) async {
    final res = await client.rpc(
      'app.acquire_battle_session',
      params: {'p_battle_id': battleId, 'p_device_id': deviceId},
    );
    return BattleSession.fromJson(res);
  }
}
```

---

### 🧱 Domain Use Case

```dart
class AcquireSession {
  final BattleRepository repository;
  AcquireSession(this.repository);

  Future<BattleSession> call(String battleId, String deviceId) async {
    return repository.acquireSession(battleId, deviceId);
  }
}
```

---

### ⚡ Camada de Apresentação

* `BattleCubit` gerencia o estado da batalha.
* Estados:

  * `BattleIdle`
  * `BattleRunning`
  * `BattleOffline`
  * `BattleSyncing`

---

### 📶 Sincronização Offline

* A cada reconexão:

  * Se houver `pendingSync`, faz upload pro Supabase.
  * Se TTL expirou, libera sessão local e tenta readquirir.
  * Mantém cache dos beats em `Isar` com `filePath`.

---

Posso te gerar o **diagrama visual completo** dessa arquitetura (com camadas Flutter ↔ Supabase ↔ Offline Cache)?
Quer que eu crie essa imagem?
