# 15-point Next.js + Supabase pre-launch security checklist

Copy this sheet into the release issue. Use a staging build and database you control, with synthetic data and roles that mirror production. Check the exact build and migration revision you plan to release.

| Release record | Fill in before review |
| --- | --- |
| App, commit, deployment URL | |
| Supabase project and applied migration revision | |
| Reviewer, owner, UTC date | |
| Protected resources, routes, and privileged jobs in scope | |
| Evidence folder or release issue | |

Record `PASS`, `FAIL`, `UNVERIFIED`, or `N/A` with a reason. Attach redacted evidence to each row. Use the release issue to track failed checks, owners, and retest results.

## Release checks

| # | Control | What to verify and save | Result / evidence |
| --- | --- | --- | --- |
| 1 | Browser bundle | The browser uses only the Supabase publishable or legacy `anon` key. Review `NEXT_PUBLIC_*`, shared client imports, served JS, hydration payloads, and any published source maps for privileged configuration. Save the build ID and the checks performed. | |
| 2 | Secret lifecycle | Review repo history, CI logs, and build artifacts with your secret scanner. For a confirmed leak, record revocation or rotation, the affected deployments, and access-log review. Save redacted scanner output. | |
| 3 | RLS coverage | Compare deployed role grants and `pg_tables.rowsecurity` against the tables in Data API–exposed schemas. For every exposed table, capture its grants, RLS state, and intended policies. | |
| 4 | Read isolation | Verify permitted reads for each role and denied reads across tenants in lists, individual records, exports, and any other data access path in scope. Record expected and observed row counts for synthetic fixtures. | |
| 5 | Write isolation | Verify `INSERT`, `UPDATE`, and `DELETE` by role. Review `USING` for eligible rows and `WITH CHECK` for new row values where applicable. Assert denied writes leave tenant, ownership, and business data intact. | |
| 6 | Routes and Server Actions | Match each protected entry point to an authorization check using a verified identity and current resource membership. Save the route/action inventory and role assertion results. | |
| 7 | Privileged database paths | Review admin clients, database views, function execution grants, and `SECURITY DEFINER` functions. Prefer caller permissions where possible. Where elevated access is needed, document the caller and scope, constrain grants, and set a safe `search_path` for definer functions. Save a privilege map. | |
| 8 | Storage | Check bucket visibility and `storage.objects` policies. Verify allowed operations by role for list, read, upload, replace, and delete. For signed URLs, check who can issue one and when it expires. Save a bucket permission matrix. | |
| 9 | Auth callbacks and cookies | Confirm allowed OAuth and return destinations, including preview URLs. Verify production cookie flags match the auth library and session design. Save the configured allowlist and a redacted response header. | |
| 10 | Private caching | Check the application cache and CDN with two independent sessions. The body, status, and cache behavior should preserve each session’s permissions on repeated requests. Save response metadata and fixture assertions. | |
| 11 | Input and output | Verify server-side schemas, upload size and type limits, parameterized queries, and escaping or sanitization for rendered user content. Save tests for valid inputs and schema rejection. | |
| 12 | Webhooks | Validate provider signatures against the raw body where required, before side effects. Confirm repeat delivery of the same provider event has one business effect. Save redacted event IDs and final state checks. | |
| 13 | Abuse limits | Verify server-enforced rate, size, and spend limits for auth, upload, export, and paid model routes in scope. Save the configured quota and a test of behavior at the limit. | |
| 14 | Build and environments | Use a locked dependency build. Triage production dependency advisories and verify preview builds use separate data and credentials. Save dependency review results and environment names. | |
| 15 | Recovery and logs | Confirm logs redact tokens and sensitive fields. Exercise restore or rollback on a test environment and verify the restored app state. Save the recovery result and alert owner. | |

## Role matrix

Repeat for each tenant-owned resource. This example assumes private records and full CRUD for their owners. Derive a separate matrix from your product rules for shared and admin resources. Use fresh sessions, synthetic row IDs, and the application’s regular access paths.

| Identity → private record | Read | Create in target tenant | Update | Delete |
| --- | --- | --- | --- | --- |
| Anonymous → tenant A | Deny | Deny | Deny | Deny |
| Tenant A owner → tenant A | Allow | Allow | Allow | Allow |
| Tenant B user → tenant A | Deny | Deny | Deny | Deny |
| Removed member → former tenant | Deny | Deny | Deny | Deny |

For denied reads, assert zero unauthorized rows or a denial response, as appropriate. For denied writes, inspect the final state independently. A write can affect zero rows under RLS even when the client sees a success status. The owner row in the matrix confirms the fixture and access path work.

## Finding and retest notes

| Finding ID and check # | Evidence pointer | Expected / observed | Owner and fix | Retest build, date, and result |
| --- | --- | --- | --- | --- |
| | | | | |

Keep unresolved privileged-key exposure, cross-tenant access, or unauthorized writes visible as release blockers. Before closing a finding, verify the corrected build against both the allowed and denied rows of the relevant matrix.

Reference the framework and database guidance while reviewing a specific release. [Next.js environment variables](https://nextjs.org/docs/app/guides/environment-variables) · [Supabase API keys](https://supabase.com/docs/guides/getting-started/api-keys) · [Supabase RLS](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Supabase storage access control](https://supabase.com/docs/guides/storage/security/access-control)

Adapted from the [AI Delivery Studio open checklists](../README.md). Reusable under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
