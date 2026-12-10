# DB Query Flow

> Transcription des deux captures de `DB Query Flow.docx`, regroupées sans duplication. Texte original en anglais.

## Query Execution Flow

### Client Prepares Request

- Client (Grafana) creates a database query request (for PostgreSQL, Neo4j, or MongoDB).
- Client generates an HMAC signature using the HTTP method, path, timestamp, and body hash.
- Client adds the following headers:
  - `X-Key-Id` (identifies the secret key)
  - `X-Timestamp` (current time)
  - `X-Signature` (HMAC signature)
- Client sends the HTTP request to the API gateway's `/db/pgsql/query`, `/db/neo4j/query`, or `/db/mongodb/query` endpoint.

### API Gateway Receives Request

- FastAPI application receives the request at the `/db/*` endpoint.
- The request is routed to the correct handler based on the path.

### HMAC Authentication

- The `verify_hmac` dependency runs before the route handler:
  - Extracts `X-Key-Id`, `X-Timestamp`, and `X-Signature` from headers.
  - Checks that all required headers are present.
  - Validates the timestamp to prevent replay attacks.
  - Retrieves the shared secret using `X-Key-Id`.
  - Reads and hashes the request body.
  - Builds the canonical string from method, path, timestamp, and body hash.
  - Calculates the expected HMAC signature.
  - Compares the expected signature with the received signature using constant-time comparison.
  - If the check fails, the request is rejected.

### Route Handler Execution

- The correct route handler (`execute_pgsql_query`, `execute_neo4j_query`, or `execute_mongodb_query`) is called.
- The handler calls the appropriate service (`PgSQLService`, `Neo4jService`, or `MongoDBService`) with the query and parameters.

### Database Service Execution

- The service connects to the target database.
- Executes the query (SQL, Cypher, or MongoDB operation).
- Collects the results.

### Response Handling

- The service returns the results to the route handler.
- The handler formats the response using the appropriate response model.
- The response is sent back to the client.

### Error Handling

- If any error occurs at any step, it is logged.
- An HTTP error response is returned to the client with a relevant message.

## Security

### Authentication & Authorization

- Every `/db/*` route is protected by HMAC authentication (`verify_hmac`), which requires a valid signature, timestamp, and key ID in the headers.
- Only clients with the correct shared secret can generate a valid HMAC signature, ensuring only authorized internal services can access these endpoints.
- The API routes are hidden from public documentation (`include_in_schema=False`), further reducing exposure.

### Request Validation

- The HMAC process checks that the request is recent (timestamp), untampered (body hash), and from a trusted source (signature).
- Constant-time comparison is used to prevent timing attacks when checking signatures.

---

*Source : deux photographies de l'écran affichant `DB Query Flow.docx`. Les éléments recouvrant les deux captures ont été retranscrits une seule fois.*
