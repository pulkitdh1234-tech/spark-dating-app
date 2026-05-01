# Supabase Setup

1. Create a new Supabase project.
2. In the SQL editor, run the SQL below.
3. In Supabase Auth, enable Email auth.
4. In Auth URL settings, add your local URL and deployed site URL.
5. Copy your Project URL and anon key into `.env` (see `.env.example`).

```sql
create extension if not exists pgcrypto;

create or replace function public.room_user_a(room_name text)
returns uuid
language sql
immutable
as $$
  select nullif(split_part(room_name, ':', 2), '')::uuid
$$;

create or replace function public.room_user_b(room_name text)
returns uuid
language sql
immutable
as $$
  select nullif(split_part(room_name, ':', 3), '')::uuid
$$;

create or replace function public.is_room_participant(room_name text, current_user uuid)
returns boolean
language sql
immutable
as $$
  select current_user = public.room_user_a(room_name)
      or current_user = public.room_user_b(room_name)
$$;

create or replace function public.is_room_match(room_name text)
returns boolean
language sql
stable
as $$
  select exists (
    select 1
    from public.matches
    where user_a = least(public.room_user_a(room_name), public.room_user_b(room_name))
      and user_b = greatest(public.room_user_a(room_name), public.room_user_b(room_name))
  )
$$;

create table if not exists public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  email text,
  display_name text not null,
  bio text not null,
  age integer not null check (age >= 18),
  city text,
  looking_for text default 'Fun conversations',
  mood text default 'flirty',
  accent_color text default '#ff6b6b',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table if not exists public.swipes (
  id uuid primary key default gen_random_uuid(),
  from_profile_id uuid not null references public.profiles(id) on delete cascade,
  to_profile_id uuid not null references public.profiles(id) on delete cascade,
  decision text not null check (decision in ('like', 'pass')),
  created_at timestamptz not null default now(),
  unique (from_profile_id, to_profile_id)
);

create table if not exists public.matches (
  id uuid primary key default gen_random_uuid(),
  user_a uuid not null references public.profiles(id) on delete cascade,
  user_b uuid not null references public.profiles(id) on delete cascade,
  created_at timestamptz not null default now(),
  unique (user_a, user_b),
  check (user_a <> user_b),
  check (user_a < user_b)
);

create table if not exists public.messages (
  id uuid primary key default gen_random_uuid(),
  room text not null check (room like 'match:%:%'),
  content text not null,
  handle text not null,
  color text,
  mood text,
  profile_id uuid references public.profiles(id) on delete set null,
  created_at timestamptz not null default now()
);

create index if not exists messages_room_created_at_idx
  on public.messages (room, created_at);

alter table public.profiles enable row level security;
alter table public.swipes enable row level security;
alter table public.matches enable row level security;
alter table public.messages enable row level security;

create policy "Users can read profiles"
  on public.profiles for select
  using (true);

create policy "Users can insert their own profile"
  on public.profiles for insert
  with check (auth.uid() = id);

create policy "Users can update their own profile"
  on public.profiles for update
  using (auth.uid() = id)
  with check (auth.uid() = id);

create policy "Users can read their own swipes"
  on public.swipes for select
  using (auth.uid() = from_profile_id or auth.uid() = to_profile_id);

create policy "Users can insert their own swipes"
  on public.swipes for insert
  with check (auth.uid() = from_profile_id);

create policy "Users can update their own swipes"
  on public.swipes for update
  using (auth.uid() = from_profile_id)
  with check (auth.uid() = from_profile_id);

create policy "Users can read their own matches"
  on public.matches for select
  using (auth.uid() = user_a or auth.uid() = user_b);

create policy "Users can insert their own matches"
  on public.matches for insert
  with check (
    auth.uid() in (user_a, user_b)
    and exists (
      select 1
      from public.swipes s1
      join public.swipes s2
        on s1.from_profile_id = s2.to_profile_id
       and s1.to_profile_id = s2.from_profile_id
      where s1.from_profile_id = user_a
        and s1.to_profile_id = user_b
        and s1.decision = 'like'
        and s2.decision = 'like'
    )
  );

create policy "Matched users can read messages"
  on public.messages for select
  using (
    auth.role() = 'authenticated'
    and public.is_room_participant(room, auth.uid())
    and public.is_room_match(room)
  );

create policy "Matched users can insert messages"
  on public.messages for insert
  with check (
    auth.role() = 'authenticated'
    and profile_id = auth.uid()
    and public.is_room_participant(room, auth.uid())
    and public.is_room_match(room)
  );
```

If you already created the older schema, the fastest safe path is:

1. Back up any important test data.
2. Drop the old policies on `messages`, `matches`, and `swipes`.
3. Run the full SQL above again.

Recommended Auth settings:
- Disable anonymous auth
- Keep email confirmation on for public launches
- Add your production domain under allowed redirect/site URLs

Restart the dev server after adding `.env`.
