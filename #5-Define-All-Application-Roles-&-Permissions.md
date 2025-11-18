# Overview

This spec describes all roles and permissions that Travel Hub users may have. These roles may change over time, but this spec must remain the source of truth for the roles map in the application. Therefore, any changes to roles or permissions should be promptly reflected in this document.

# Specification


## Role catalog
- JHipster defaults:
  - ROLE_ADMIN: Platform/admin console (management endpoints, Swagger, ops). Keep for platform/engineering only.
  - ROLE_USER: Baseline authenticated user.
  - ROLE_ANONYMOUS: Unauthenticated users (public endpoints).
- Application roles:
  - ROLE_APP_ADMIN: App super-admin for business domain (manage agencies/guides/users, catalog, policies, permissions).
  - ROLE_AGENCY: Agency staff/users operating an agency tenant.
  - ROLE_GUIDE: Individual guide accounts.
  - ROLE_SUPPORT: Customer/partner support (assistance, refunds per policy).
  - ROLE_MODERATOR: Content moderation and onboarding approvals.

## Permission model
- Two viable approaches:
  1) Roles only (simple): Use ROLE_* exclusively. Add action-specific roles only where needed (e.g., ROLE_BOOKING_REFUND).
  2) Roles + privileges (scalable): Define fine-grained PRIV_* (e.g., PRIV_BOOKING_REFUND, PRIV_TRIP_PUBLISH) and map ROLE_* to sets of PRIV_*.
     - Mapping options:
       - RoleHierarchy (config-based, quick).
       - GrantedAuthoritiesMapper at auth time (dynamic, can read from config/DB).
       - DB-backed RBAC (role_privilege tables; admin UI and audit-friendly).
    **Note:** we may use this second approach (Roles + privileges) but not in V1 to avoid complexity.

## How to use authorities:
- Protect APIs/services with method security:
  - @PreAuthorize("hasAuthority('ROLE_AGENCY')") or with privileges: @PreAuthorize("hasAuthority('PRIV_TRIP_PUBLISH')").
- Pair role/privilege checks with business guards:
  - Ownership: @ownership.isOwner(#id)
  - Tenant scope: @tenantAccess.check(authentication, #tenantId)
- Optional role hierarchy to imply subsets (e.g., ROLE_APP_ADMIN > ROLE_MODERATOR ROLE_SUPPORT).


## Implementation notes (JHipster)
- Authorities stored in jhi_authority; user links in jhi_user_authority.
- Include authorities (and tenant/agency IDs if applicable) in JWT/OIDC claims.
- Seed initial roles (and privileges if used) via Liquibase/Flyway.
- If using PRIV_*:
  - Prefer checking PRIV_* in code and map ROLE_* → PRIV_* via hierarchy, mapper, or DB.
- If using only ROLE_*:
  - Keep the set small; introduce action-specific roles only where policies materially differ.

## Migration/defaults
- All authenticated users get ROLE_USER by default.
- Assign ROLE_APP_ADMIN sparingly.
- Provide an admin UI/process to manage role assignments and, if applicable, role-to-privilege mappings.

## How to create a new Authority

https://www.jhipster.tech/tips/025_tip_create_new_authority.html


