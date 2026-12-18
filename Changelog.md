# ECHOES Knowledge Base Manager API: change log
 
- This change log covers the main changes since 12 June 2026, when the API was first deployed at PCSS. 
- The first deployment point at FORTH (15 November 2025) is included just for reference.
- Deployments are listed newest first. HDT stands for Heritage Digital Twin.
- Current KBMS-API link: https://echoes-kb-api-route-echoes-graphs-production.apps.dcw1.paas.psnc.pl/swagger-ui/index.html
- **Sandbox** API (isolated environment just for testing): https://sandbox-echoes-kb-api-route-echoes-graphs-staging.apps.dcw1.paas.psnc.pl/swagger-ui/index.html
 
## 27 Nov 2026 – Portfolio services
 
- **Added:** Services for the tool portfolio: register a tool (its URI is generated), get one tool by URI, list all tools, replace a tool while keeping its URI, and delete a tool.
- **Added:** Conversion of JSON input to XML, and of XML to RDF using X3ML mappings.
 
## 18 Nov 2026 – First SHACL validation tests
 
- **Added:** Initial SHACL tests for `/hdt/enrich` and `/hdt/replaceContent`.
 
## 04 Nov 2026 – Federated query options completed
 
- **Added:** Three ways to query the federation: RDF4J FedX, the two-step approach (convert the query, then execute it), and parallel querying.
- **Changed:** Registering a private space now also returns the ID of its triple store.
- **Changed:** Preparation for the new URI policy.
- **Fixed:** Federated “join” queries now take into account statements at the root level of the query.
 
## 29 Sep 2026 – Group management and query strategies
 
- **Added:** Services for the Keycloak group management API.
- **Added:** Federated query strategies.
- **Changed:** Updated token issuer settings for the common API, and how common API and EGI tokens are told apart.
 
## 14 Sep 2026 – EGI and common API tokens
 
- **Added:** Access tokens from both EGI and the common API are accepted, and checked by token introspection.
- **Added:** Administrator functions for cleaning up registrations and maintenance events in bulk.
- **Changed:** Federated queries include only the triple stores that contain the requested graph pattern.
- **Fixed:** Unregistering an HDT that has missing properties.
- **Fixed:** Building a federated query from a given query.
 
## 10 Jul 2026 – Redeployment
 
No new code changes recorded.
 
## 09 Jul 2026 – RDF formats and logging
 
- **Added:** Administrator function for cleaning up the HC11 and HC16 records of a given HDT.
- **Changed:** Requests and their response status are now logged.
- **Removed:** `application/rdf+thrift` and `application/rdf+protobuf` are no longer listed as supported formats for `/hdt/enrich`, `/hdt/replaceContent`, `/kbgraph/ingest`, `/kbgraph/adminIngest` and `/privateSpace/ingest`.
 
## 08 Jul 2026 – Endpoints in the repository list
 
- **Changed:** `/repository/getAll` now also returns the endpoint of each triple store.
 
## 07 Jul 2026 – Simpler parallel query
 
- **Removed:** The `isIntersection` parameter of the `/inParallelQuery` service.
 
## 03 Jul 2026 – July 2026 demo release
 
- **Fixed:** Various fixes and workarounds in preparation for the demo.
 
## 29 Jun 2026 – Automatic labels and query result options
 
- **Added:** Automatic labels for RDF metadata.
- **Added:** Choice between the intersection and the union of results in federated and parallel queries.
- **Changed:** Federated and parallel queries now have separate request formats.
- **Fixed:** HDT download now returns all triples of the twin.
- **Fixed:** Unregistering an HDT no longer relies on a fixed triple store.
- **Fixed:** Automatic labels created during HDT enrichment.
 
## 23 Jun 2026 – More complete HDT download
 
- **Changed:** HDT download also includes the twin’s triples found in other named graphs.
- **Fixed:** Swagger example for `/hdt/download/file`.
 
## 19 Jun 2026 – HDT download fixes
 
- **Changed:** Added build arguments to the Docker file.
- **Fixed:** Downloading HDT content from catalogues.
 
## 15 Jun 2026 – Publishing from private spaces
 
- **Added:** Service that publishes private space content to replace a specific named graph of an HDT.
- **Changed:** Renamed the service that publishes private space content to enrich an HDT.
- **Fixed:** HDT registration passed its parameters in the wrong order.
 
## 12 Jun 2026 – Initial deployment at PCSS
 
- **Added:** Login with EGI Check-in (OAuth 2.0) and EGI access tokens (JWT) for API calls, including user roles, virtual organisations and groups. Swagger has an Authorize button for the token.
- **Added:** Private spaces: add and delete content, copy from a named graph, and publish to an HDT or to a public repository.
- **Added:** Services to replace and delete the content of an HDT.
- **Added:** HDT download from one or more triple stores in a chosen RDF format. If no triple store is given, all are used.
- **Added:** Services to build a federated query, to query a single triple store, and to query several in parallel.
- **Added:** Support for quad formats in ingest and download.
- **Added:** Administrator services for ingesting data and unregistering an HDT.
- **Changed:** HDT registration accepts project and heritage entity URIs, and URIs given as input are validated.
- **Changed:** The triple store ID is optional when enriching an HDT. If it is empty, the default triple store is used.
- **Changed:** Enriching an HDT that does not exist now returns a message.
- **Changed:** The ingest service moved from the Data File group to a new Knowledge Base Graph group.
- **Changed:** Named graphs can be downloaded as a file or as text in a chosen format.
- **Fixed:** The username is stored correctly when registering a triple store.
 
## 15 Nov 2025 – Initial deployment at FORTH
 
First depolyment @ FORTH premises at link: https://demos.isl.ics.forth.gr/echoes-kb-manager-api/swagger-ui/index.html, with the following services:
 
- **Added:** Triple stores: register, list all, and view details (`/repository/register`, `/repository/getAll`, `/repository/get/{id}`).
- **Added:** Federated SPARQL queries over selected triple stores (`/repository/query`).
- **Added:** HDTs: register, unregister, and enrich with RDF files (`/hdt/register`, `/hdt/unregister`, `/hdt/enrich`).
- **Added:** Data files: import RDF, and download a named graph as text or file (`/datafile/insert`, `/datafile/download/text`, `/datafile/download/file`).
