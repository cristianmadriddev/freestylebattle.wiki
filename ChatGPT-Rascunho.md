```sql
-- ===========================================================
-- 🎤 APP DE BATALHAS DE RIMA - SCHEMA FINAL (SUPABASE PRONTO)
-- ✅ Sem schema "app"
-- ✅ Sem índice com now()
-- ===========================================================

create extension if not exists "uuid-ossp";

-- Enums
create type battle_type as enum ('1x1', '2x2', '3x3');
create type battle_mode as enum ('sangue', 'conhecimento');
create type battle_status as enum ('draft', 'scheduled', 'running', 'finished');

-- Profiles
create table profiles (
  id uuid primary key default uuid_generate_v4(),
  username text unique not null,
  display_name text,
  avatar_url text,
  created_at timestamptz default now()
);

-- Houses
create table houses (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  description text,
  location text,
  is_public boolean default true,
  created_by uuid references profiles(id) on delete cascade,
  created_at timestamptz default now()
);

-- House admins
create table house_admins (
  id uuid primary key default uuid_generate_v4(),
  house_id uuid references houses(id) on delete cascade,
  profile_id uuid references profiles(id) on delete cascade,
  created_at timestamptz default now(),
  unique (house_id, profile_id)
);

-- Beats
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

-- Playlists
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

-- Battles
create table battles (
  id uuid primary key default uuid_generate_v4(),
  title text not null,
  description text,
  type battle_type not null,
  mode battle_mode not null,
  status battle_status default 'draft' not null,
  is_public boolean default true,
  house_id uuid references houses(id) on delete set null,
  created_by uuid references profiles(id) on delete cascade,
  version int default 0 not null,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Battle signups
create table battle_signups (
  id uuid primary key default uuid_generate_v4(),
  battle_id uuid references battles(id) on delete cascade,
  profile_id uuid references profiles(id) on delete cascade,
  team_number int default 1,
  created_at timestamptz default now(),
  unique (battle_id, profile_id)
);

-- Battle rounds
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

-- Battle sessions (tabela dedicada)
create table battle_sessions (
  battle_id uuid primary key references battles(id) on delete cascade,
  profile_id uuid not null references profiles(id) on delete cascade,
  device_id text not null,
  acquired_at timestamptz not null default now(),
  last_heartbeat timestamptz not null default now(),
  ttl_seconds int not null default 90,
  is_offline boolean not null default false,
  created_at timestamptz default now()
);

-- Índice válido para limpeza
create index idx_battle_sessions_heartbeat on battle_sessions (last_heartbeat);

-- Função de permissão (sem schema "app")
create or replace function is_battle_admin(p_battle_id uuid, p_user_id uuid)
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

-- RPCs SEM "app."
create or replace function acquire_battle_session(
  p_battle_id uuid,
  p_device_id text,
  p_ttl_seconds int default 90
)
returns jsonb language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
  v_now timestamptz := now();
  v_existing record;
  v_new jsonb;
begin
  if v_user_id is null then
    raise exception 'unauthenticated';
  end if;

  select * into v_existing from battle_sessions 
  where battle_id = p_battle_id;

  if v_existing is not null then
    if v_existing.last_heartbeat < v_now - (v_existing.ttl_seconds * interval '1 second') then
      delete from battle_sessions where battle_id = p_battle_id;
    else
      if v_existing.profile_id = v_user_id then
        update battle_sessions set last_heartbeat = v_now where battle_id = p_battle_id;
        return jsonb_build_object(
          'battle_id', p_battle_id,
          'profile_id', v_user_id,
          'device_id', v_existing.device_id,
          'acquired_at', v_existing.acquired_at,
          'last_heartbeat', v_now,
          'ttl_seconds', v_existing.ttl_seconds,
          'is_offline', false
        );
      else
        raise exception 'session_in_use';
      end if;
    end if;
  end if;

  insert into battle_sessions (
    battle_id, profile_id, device_id, acquired_at, last_heartbeat, ttl_seconds, is_offline
  ) values (
    p_battle_id, v_user_id, p_device_id, v_now, v_now, p_ttl_seconds, false
  );

  return jsonb_build_object(
    'battle_id', p_battle_id,
    'profile_id', v_user_id,
    'device_id', p_device_id,
    'acquired_at', v_now,
    'last_heartbeat', v_now,
    'ttl_seconds', p_ttl_seconds,
    'is_offline', false
  );
end;
$$;

create or replace function send_heartbeat(p_battle_id uuid)
returns void language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
begin
  update battle_sessions
  set last_heartbeat = now()
  where battle_id = p_battle_id
  and profile_id = v_user_id;
end;
$$;

create or replace function release_battle_session(p_battle_id uuid)
returns void language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
begin
  delete from battle_sessions
  where battle_id = p_battle_id
  and profile_id = v_user_id;
end;
$$;

create or replace function override_battle_session(
  p_battle_id uuid,
  p_device_id text
)
returns jsonb language plpgsql security definer as $$
declare
  v_user_id uuid := auth.uid();
  v_now timestamptz := now();
begin
  if not is_battle_admin(p_battle_id, v_user_id) then
    raise exception 'permission_denied';
  end if;

  delete from battle_sessions where battle_id = p_battle_id;

  insert into battle_sessions (
    battle_id, profile_id, device_id, acquired_at, last_heartbeat, ttl_seconds, is_offline
  ) values (
    p_battle_id, v_user_id, p_device_id, v_now, v_now, 90, false
  );

  return jsonb_build_object(
    'battle_id', p_battle_id,
    'profile_id', v_user_id,
    'device_id', p_device_id,
    'acquired_at', v_now,
    'last_heartbeat', v_now,
    'ttl_seconds', 90,
    'is_offline', false
  );
end;
$$;

create or replace function cleanup_expired_sessions()
returns int language plpgsql security definer as $$
declare
  v_count int;
begin
  delete from battle_sessions
  where last_heartbeat < now() - (ttl_seconds * interval '1 second');
  get diagnostics v_count = row_count;
  return coalesce(v_count, 0);
end;
$$;

-- RLS
alter table profiles enable row level security;
alter table houses enable row level security;
alter table beats enable row level security;
alter table battles enable row level security;
alter table battle_sessions enable row level security;

create policy "profiles read all" on profiles for select using (true);
create policy "houses read public or owned" on houses for select using (is_public or created_by = auth.uid());
create policy "beats read public" on beats for select using (is_public);
create policy "battles read public or allowed" on battles for select using (
  is_public
  or created_by = auth.uid()
  or house_id in (
    select id from houses where created_by = auth.uid()
    union
    select house_id from house_admins where profile_id = auth.uid()
  )
);
create policy "battles insert own" on battles for insert with check (auth.uid() = created_by);
create policy "battle_sessions full access" on battle_sessions for all using (true);

```

