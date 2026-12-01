"# CSharpRestApi2017" 
# AllegyNoThankYou
"# TestAllegyNoThankYou" 

## API configuration

Set these environment variables before starting the API:

- `ConnectionStrings__DefaultConnection` — SQL Server connection string.
- `Authentication__Authority` — HTTPS URL of the trusted OpenID Connect issuer.
- `Authentication__Audience` — audience configured for this API.

Product and ingredient reads are public. To create, update, or delete an
item, send a bearer access token for this audience with `catalog.write` in
its space-delimited `scope` claim. Configure the issuer to grant this scope
only to catalog editors. Missing or invalid tokens receive HTTP 401.
Authenticated callers without the scope receive HTTP 403.

Rotate the database credential formerly stored in this repository.
