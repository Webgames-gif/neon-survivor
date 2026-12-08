# NEON SURVIVOR: OVERDRIVE — 실시간 글로벌 랭킹(Supabase) 연동 가이드

1. [Supabase](https://supabase.com) 무료 프로젝트를 생성합니다.
2. **SQL Editor**에서 아래 쿼리를 실행해 랭킹 테이블과 공개 읽기/등록 정책을 생성합니다.

```sql
create table if not exists public.neon_leaderboard (
  pilot_name text primary key,
  score integer not null default 0,
  stage integer not null default 1,
  kills integer not null default 0,
  survival_time integer not null default 0,
  updated_at timestamptz not null default now()
);

alter table public.neon_leaderboard enable row level security;

create policy "Public read leaderboard"
  on public.neon_leaderboard for select using (true);

create policy "Public upsert leaderboard"
  on public.neon_leaderboard for insert with check (true);

create policy "Public update leaderboard"
  on public.neon_leaderboard for update using (true);
```

3. Supabase **Project Settings → API**에서 `Project URL`과 `anon public` 키를 복사합니다.
4. `index.html`에서 `SUPABASE_CONFIG`를 찾아 `url`과 `anonKey`에 붙여넣고 GitHub에 커밋하면 즉시 실시간 글로벌 랭킹(`🌐 LIVE`)이 활성화됩니다.
