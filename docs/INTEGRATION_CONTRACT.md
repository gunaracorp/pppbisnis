# JE-P3 ↔ PPP Digital Integration Contract

**Default position:** separate applications, databases, operators and data purposes. No bulk synchronization.

## 1. Permitted integration use cases

- Optional account linking initiated by the user.
- Shared public links to general education or service information.
- A minimal verified contact assertion if required for authentication and legally reviewed.
- User-directed navigation between services.

## 2. Prohibited data transfer

Never transfer by default: political affiliation, PPP membership status, organization office, candidate status, campaign activity, political views, internal membership notes, voter/constituent records or member identity documents.

Do not transfer JE-P3 order, buyer, revenue or supplier-performance data into PPP Digital for political profiling or candidate decisions.

## 3. Technical pattern

Use an authenticated API gateway with narrow scopes, short-lived tokens, audience restrictions, versioning, idempotency and audit. Prefer OIDC/OAuth 2.1 patterns with PKCE for public clients. No direct database-to-database connection and no shared administrator account.

## 4. Consent and purpose

Account linking must explain which minimum fields are exchanged and why. Record purpose, time, version of notice and revocation. A legal basis other than consent must be documented where applicable. Unlinking stops optional future exchange but does not erase records that must be retained for legal or accounting purposes.

## 5. Operational control

Each platform appoints an owner for security, privacy, incident response and API changes. Cross-platform changes need approval from both owners. Each platform remains accountable for its own data domain.
