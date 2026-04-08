# Learn Identity: Full Authentication Product in FastAPI

## Goal

Build a multi-tenant authentication product step by step in Python FastAPI so I can deeply understand:

- authentication flow
- authorization basics
- token lifecycle
- clean architecture (ports and adapters)
- how to test and evolve an auth system safely

## Core Stack Decisions

1. Database: PostgreSQL
2. Password hashing: bcrypt
3. Client secret hashing: bcrypt (never store plain client credentials)
4. JWT signing: asymmetric keys (RS256) with `kid`
5. Private keys are never returned by any API and never stored in source control

## Product Vision

We are building a multi-tenant identity service where each tenant can manage authentication for the applications they own.

Core capabilities:

1. Tenant user login for dashboard/admin access
2. Tenant dashboard access
3. Client credential generation per tenant application
4. Access token + refresh token flows for tenant-owned applications
5. Configurable authentication methods per tenant
6. Public JWT verification through a JWKS endpoint

## How Tenant Applications Use the Platform

Each tenant can register one or more applications in the identity system.

Typical flow:

1. A tenant user logs in to the dashboard
2. The tenant creates a client application
3. The platform issues a `client_id` and `client_secret`
4. The tenant application sends `client_id` and `client_secret` with every backend-to-backend auth request
5. Our auth service verifies client credentials first (before any other logic)
6. The tenant application then sends user credentials or other auth proof to our APIs
7. Our auth service validates the request and returns an access token and refresh token
8. The tenant application uses the access token to call protected APIs
9. Any service that needs to verify the JWT can fetch the public keys from JWKS

This makes the product useful as an authentication platform for tenant-owned apps, not only as an internal dashboard login system.

## Architecture Style (Ports and Adapters)

Use hexagonal architecture so business logic stays independent from framework and storage.

Layers:

1. Domain: entities, value objects, core rules
2. Application: use-cases (login, generate credentials, refresh token, etc.)
3. Ports (interfaces): repositories, token service, OTP service, KYC service, biometric service
4. Adapters: FastAPI routes, SQLAlchemy repositories, JWT implementation, mock external services

Why this matters:

- Easy to test business logic without FastAPI or DB
- Easy to swap implementations (for example mock OTP -> real OTP)
- Better separation of concerns and long-term maintainability

## Non-Negotiable Security Invariants

1. Client authentication happens first for tenant backend calls
2. Tenant boundary is enforced server-side on every request
3. `tenant_id` used for authorization comes from verified identity context, not trusted request body input
4. Passwords and client secrets are stored as bcrypt hashes only
5. Refresh tokens are stored hashed and are rotated on use
6. JWT access tokens are signed with private keys and verified with JWKS public keys
7. Key rotation keeps overlap windows so existing tokens remain verifiable until expiry
8. Audit logs are immutable for auth-critical events (login, token, refresh, revoke, credential generation)

## Core Domain Concepts

1. Tenant
2. TenantUser
3. AuthMethod (OTP, password, KYC, palm)
4. ClientApplication (client_id, client_secret)
5. Session / TokenPair (access + refresh)
6. JWKSigningKey (private key for signing, public key for verification)
7. JWKS document (public key set for JWT verification)

Suggested minimum fields:

- Tenant: id, name, is_active
- TenantUser: id, tenant_id, username, password_hash, is_active
- ClientApplication: id, tenant_id, client_id, client_secret_hash, created_at
- TenantAuthConfig: tenant_id, otp_enabled, password_enabled, kyc_enabled, palm_enabled
- RefreshToken: id, tenant_id, user_id, token_hash, expires_at, revoked_at
- JWKSigningKey: id, key_id, algorithm, private_key_ref, public_key_material, active

## Glossary (Important Terms)

1. Tenant: A business/customer account in the platform. Data and auth policy are isolated per tenant.
2. Tenant User: A user that belongs to a specific tenant.
3. Multi-Tenancy: One platform serving many tenants while keeping their data and permissions isolated.
4. Client Application: An app registered by a tenant that can call your auth APIs.
5. Client Credentials: The app identity pair (`client_id` + `client_secret`) used to authenticate backend-to-backend requests.
6. `client_id`: Public identifier of a tenant application.
7. `client_secret`: Confidential secret of a tenant application. Stored only as a bcrypt hash.
8. Grant Type: The method used to request tokens (`client_credentials`, `password`, `refresh_token`, `authorization_code` + PKCE).
9. Access Token: Short-lived token used to access protected APIs.
10. Refresh Token: Longer-lived token used to get a new access token without full re-login.
11. Token Rotation: Issuing a new refresh token each time refresh is used, and invalidating the old one.
12. Revocation: Explicitly invalidating tokens before expiry.
13. JWT: Self-contained token format that includes claims and a signature.
14. Claim: A field inside a JWT (for example tenant_id, user_id, exp, iss, aud).
15. `iss` (Issuer): Who issued the token.
16. `aud` (Audience): Which API/service the token is intended for.
17. `exp`: Token expiration time.
18. `nbf`: Time before which token must not be accepted.
19. `iat`: Token issued-at time.
20. `jti`: Unique token identifier for replay detection and revocation tracking.
21. JWK: JSON representation of a cryptographic key.
22. JWKS: JSON Web Key Set endpoint that publishes public keys used to verify JWT signatures.
23. `kid`: Key ID in JWT header that tells verifiers which public key to use.
24. Key Rotation: Replacing signing keys safely while keeping old public keys temporarily for verification overlap.
25. Confidential Client: A client app that can securely store secrets (for example backend services).
26. PKCE: Extra security for authorization code flow to prevent intercepted code reuse.
27. Tenant Boundary: Rule that a request can only access data/resources of its own tenant.
28. Tenant Spoofing: Attempt to access another tenant by sending a fake tenant_id.
29. Ports and Adapters (Hexagonal): Architecture where business logic is independent from frameworks and external systems.
30. Adapter: Implementation detail for external concerns (FastAPI route, DB repo, OTP provider, etc.).

## Phase 1: Basic Tenant Login + Client Credentials

### Objective

Implement a simple but correct login and tenant-scoped client credential generation flow.

### User Flow

1. Tenant admin user logs in with username and password
2. If valid, tenant admin enters dashboard
3. Tenant admin requests "Generate Client Credentials" for a tenant application
4. System verifies the admin belongs to that tenant and has permission to create app credentials
5. System creates tenant-owned `client_id` and `client_secret` for the tenant application
6. Secret is shown once, then only the bcrypt hash is stored
7. Tenant application uses these credentials when calling token APIs to authenticate tenant users

### APIs to Build

1. `POST /v1/auth/login` (username/password + tenant context)
2. `POST /v1/tenants/{tenant_id}/clients` (generate credentials)
3. `GET /v1/tenants/{tenant_id}/me` (basic dashboard identity check)
4. `POST /v1/auth/token` (Phase 1 supports `client_credentials` and `password`)
5. `POST /v1/auth/refresh` (Phase 1 support for `refresh_token`)

### Rules

1. Tenant isolation is mandatory: user can only act inside their own tenant
2. Never store plain passwords or plain client credentials in PostgreSQL
3. Hash client secrets using bcrypt before writing to PostgreSQL
4. Use bcrypt for password hashing in this project
5. Return generic login error messages
6. Every `client_id` is unique globally; every client is bound to exactly one tenant

### Grant Types (Defined in Phase 1)

We define and implement these grant types in Phase 1:

1. `client_credentials`
   - For backend-to-backend authentication (machine identity)
   - Requires `client_id` + `client_secret`
2. `password` (learning flow)
   - For tenant user login using username + password
   - Kept for learning and early implementation simplicity
   - Marked as learning/legacy path, not the long-term production default
3. `refresh_token`
   - Used to rotate and renew access after initial authentication

Phase 2 adds one production-grade user grant:

4. `authorization_code` + PKCE (recommended modern browser/mobile flow)

Grant type policy:

1. Tenant can enable/disable grant types per application
2. `client_credentials` allowed only for confidential clients
3. `password` can be disabled globally later without breaking other grants

### Learning Outcomes

1. Understand login validation and tenant scoping
2. Learn secure secret generation + one-time reveal
3. Practice clean use-case driven endpoint design

## Phase 2: Full Token-Based Authentication + Configurable Methods

### Objective

Harden Phase 1 flows for production and add modern user authentication (`authorization_code` + PKCE) plus tenant-controlled authentication methods.

### Features

1. Access token + refresh token issuance
2. Refresh token rotation and revocation
3. Add `authorization_code` + PKCE grant on top of Phase 1 grant types
4. Client credentials are required and verified first for tenant backend requests
5. Tenant can enable/disable authentication methods:
   - OTP (test implementation)
   - Username/password
   - KYC (test implementation)
   - Palm verification (test implementation)
6. Public JWKS endpoint for token verification
7. Envoy-facing API layer that exposes public verification routes safely

### APIs to Build

1. `POST /v1/auth/token` (extend to support `authorization_code` + PKCE)
2. `GET /v1/auth/authorize` (start authorization code flow)
3. `POST /v1/auth/logout` (revoke refresh token/session)
4. `POST /v1/auth/revoke` (explicit token revocation endpoint)
5. `GET /v1/tenants/{tenant_id}/auth-methods`
6. `PUT /v1/tenants/{tenant_id}/auth-methods`
7. `POST /v1/auth/otp/request` and `POST /v1/auth/otp/verify` (test flow)
8. `POST /v1/auth/kyc/verify` (test flow)
9. `POST /v1/auth/palm/verify` (test flow)
10. `GET /v1/.well-known/jwks.json` (public JWKS for JWT verification)
11. `GET /v1/.well-known/openid-configuration` (optional discovery document)

### Token Design (Practical)

1. Access token short TTL (for example 15 min)
2. Refresh token longer TTL (for example 7-30 days)
3. Store refresh token hashed in DB
4. Include `tenant_id`, `user_id`, `scope`, `exp`, `jti` claims
5. Revoke all refresh tokens on password reset (optional milestone)
6. Sign access tokens with an asymmetric key pair so public verification is possible
7. Publish the matching public key in JWKS with `kid` for key rotation
8. Include `iss`, `aud`, `iat`, and `nbf` claims and validate all of them in protected APIs

### Client Authentication Rule (Critical)

For tenant backend-to-backend calls, the first step is always client authentication.

Required behavior:

1. Extract `client_id` and `client_secret` (for example from HTTP Basic auth or request body)
2. Verify client exists, is active, and belongs to the expected tenant
3. Verify `client_secret` against bcrypt hash stored in PostgreSQL
4. If client verification fails, return 401/403 immediately
5. Do not execute user auth, OTP, KYC, palm, token issue, or any business logic before this check
6. Do not trust tenant_id from request when it conflicts with the authenticated client's tenant

### JWKS and Envoy

We will expose public verification endpoints through an Envoy API layer.

Why:

1. Tenant applications and downstream services need a stable public endpoint to verify JWTs
2. JWKS makes verification possible without sharing private keys
3. Envoy can sit in front of the auth service and route only the public discovery and JWKS routes externally

What this means in practice:

1. The auth service signs tokens with a private key
2. The public key is published in JWKS format
3. Tenant applications fetch JWKS and verify JWT signatures locally
4. Key rotation is supported by publishing multiple keys with `kid`

This is the part that makes the system feel like a proper identity provider rather than a simple login API.

### Learning Outcomes

1. Understand stateless access + stateful refresh patterns
2. Learn token rotation and replay protection basics
3. Learn tenant-controlled auth policy design

## Implementation Roadmap (Small Iterations)

1. Project setup + folders for domain/application/adapters
2. PostgreSQL models + migrations
3. Bcrypt hashing setup for passwords and client secrets
4. Password hashing + login use-case
5. Tenant authorization guard
6. Client credential generation use-case
7. JWT access token issue + protect endpoints
8. Client-credentials verification middleware/dependency for tenant backend requests
9. Refresh token persistence + rotation
10. Tenant auth method config use-case
11. OTP/KYC/Palm mock adapters
12. JWKS endpoint + key management
13. Envoy public route setup for discovery and JWKS
14. DB hardening: unique indexes, foreign keys, and transactional revoke/rotate flows
15. End-to-end tests + hardening pass

## Suggested Folder Structure

```text
app/
	domain/
		entities/
		services/
	application/
		use_cases/
		ports/
	adapters/
		api/
		persistence/
		security/
		external/
	main.py
tests/
```

## Testing Strategy

1. Unit tests for use-cases (no DB/network)
2. Integration tests for API + DB
3. Security-focused tests:
   - cross-tenant access should fail
   - missing client credentials should fail before any business logic
   - invalid client credentials should fail before token/user validation
   - tenant_id spoofing attempts should fail (request tenant must not override authenticated tenant)
   - invalid refresh token should fail
   - reused refresh token after rotation should fail
   - disabled auth method should be rejected
   - wrong `aud` or `iss` in JWT should fail
   - unknown `kid` should fail verification
   - JWKS returns only public key material
   - JWT signed by private key verifies with JWKS public key
4. Happy path + failure path for each auth method

## Security Checklist (Learning Edition)

1. Hash all secrets and passwords
2. Validate tenant boundary on every protected request
3. Add rate limit for login and OTP endpoints
4. Add audit logs for login, token refresh, credential generation
5. Do not leak whether username exists
6. Keep signing keys and secrets in environment variables
7. Never expose private signing keys through public routes
8. Rotate keys with `kid` so old tokens remain verifiable during overlap
9. Enforce client authentication first for every tenant backend auth request
10. Store client secrets only as bcrypt hashes in PostgreSQL, never plaintext

## Definition of Done

Phase 1 is done when:

1. Tenant user can login and access dashboard
2. Tenant-scoped client credentials are generated securely
3. Cross-tenant requests are blocked
4. `client_credentials`, `password`, and `refresh_token` grants are functional end to end
5. Client secrets and refresh tokens are stored hashed only

Phase 2 is done when:

1. Access + refresh token flow works with rotation
2. Tenant can enable/disable auth methods
3. OTP/KYC/Palm test flows are working
4. Tenant backend requests are rejected unless valid client credentials are verified first
5. Tenant applications can use the auth APIs to authenticate their users
6. JWKS endpoint is public and can verify issued JWTs
7. `authorization_code` + PKCE flow is functional end to end
8. Automated tests cover core auth, tenant isolation, client auth-first behavior, grant policy, and public verification

## Final Learning Outcome

By finishing this roadmap, I should be able to design and explain a real-world, multi-tenant authentication system using FastAPI with clean architecture and testable security flows.
