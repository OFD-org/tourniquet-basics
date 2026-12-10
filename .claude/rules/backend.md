---
paths:
  - "apps/api/**/*"
---
# Legacy NestJS API

- Keep business logic in feature services. Controllers map HTTP, guards and DTOs; entities remain with the owning feature.
- `poll/poll.service.ts` owns session token/user checks, expected-node ordering, persisted answers and undo behavior. Inspect these invariants before changing transitions.
- DTO decorators alone do not prove runtime validation: `src/main.ts` currently has no global ValidationPipe. Verify actual validation when modifying inputs.
- Preserve the `req.user.userId` contract from JWT strategy through guarded controllers. Review ownership separately from authentication.
- `getResults` currently looks up a session by ID without caller ownership; its “admin” comment is not role enforcement. Flag this when relevant rather than copying the pattern into new endpoints.
- Do not start the API against a live database for validation. `app.module.ts` enables schema synchronization and optional TLS without certificate verification; `database-security.service.ts` also performs startup DB work. Use an isolated local database for explicitly requested integration work.
- Mirror changed legacy payloads in web `src/api/poll.types.ts` if still consumed, without reconnecting the public tutorial.
