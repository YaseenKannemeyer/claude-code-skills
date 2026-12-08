# Row-level security policies

Invariant: every table in an exposed schema has row-level security enabled, with explicit policies per operation. A table without policies is unreachable, not open. The service-role (bypass) key is used only on the server and never in a client bundle.

Database: <Postgres on Supabase | Firebase | other>
Roles seen by the database: <anon, authenticated, service_role | custom claims>
How the current user is identified in policies: <auth.uid() | request.jwt claims | custom function>

## Policy summary
| Table | Owner column | select | insert | update | delete | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| <profiles> | id | own row | own row | own row | none | public fields exposed via view |

## Per-table detail

### <table_name>
- Purpose: <...>
- Owner or tenant column: <user_id | household_id>
- RLS enabled: yes
- Policies:
  ```sql
  -- select: owner only
  create policy "<table>_select_own" on <table>
    for select to authenticated
    using (user_id = (select auth.uid()));
  -- insert: owner only, cannot spoof user_id
  create policy "<table>_insert_own" on <table>
    for insert to authenticated
    with check (user_id = (select auth.uid()));
  ```
- Service-role-only operations: <...>
- Tests:
  - anonymous: select → 0 rows, insert → denied
  - user A: sees only A's rows; update of B's row → 0 rows affected
  - user B: same, symmetric

## Shared or multi-tenant tables
- Membership table: <...>
- Pattern: <policy checks membership via a security-definer function to avoid recursive policies>

## Storage buckets (if any)
| Bucket | Public | Who can upload | Who can read | Path rule |
| --- | --- | --- | --- | --- |

## Known gaps
- TODO (owner): <...>
