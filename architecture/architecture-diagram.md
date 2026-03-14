# agentgateway Architecture Diagram

## High-Level System Architecture

```
                          ┌─────────────────────────────────────────────────────────────────┐
                          │                     CONTROL PLANE                                │
                          │                                                                  │
                          │  ┌──────────────────┐    ┌──────────────────┐                    │
                          │  │  xDS Server       │    │  Kubernetes      │                    │
                          │  │  (Envoy Discovery │    │  Controller (Go) │                    │
                          │  │   Service)        │    │  - Gateway API   │                    │
                          │  │                   │    │  - CRDs          │                    │
                          │  └────────┬─────────┘    └────────┬─────────┘                    │
                          │           │                        │                              │
                          │  ┌────────┴────────┐    ┌─────────┴────────┐                     │
                          │  │  Citadel CA      │    │  Config Files    │                     │
                          │  │  (Workload       │    │  (YAML / JSON)   │                     │
                          │  │   Identity)      │    │                  │                     │
                          │  └────────┬─────────┘    └─────────┬───────┘                     │
                          └───────────┼────────────────────────┼─────────────────────────────┘
                                      │                        │
                          ════════════╪════════════════════════╪════════════════════════
                                      │  gRPC / File Watch     │
                                      ▼                        ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                              agentgateway  DATA PLANE  (Rust)                               │
│                                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────┐│
│  │                              INITIALIZATION  (app.rs)                                   ││
│  │                                                                                         ││
│  │   Signal Handler ─► Shutdown    Drain Channel ─► Graceful Termination                   ││
│  │   Readiness Probes              Data Plane Worker Pool (Tokio multi-thread runtime)      ││
│  └─────────────────────────────────────────────────────────────────────────────────────────┘│
│                                           │                                                 │
│  ┌────────────────────────┐  ┌────────────▼───────────┐  ┌──────────────────────────────┐  │
│  │  STATE MANAGER         │  │  STORE                  │  │  MANAGEMENT SERVERS          │  │
│  │  (state_manager.rs)    │  │  (store/)               │  │  (management/)               │  │
│  │                        │  │                         │  │                              │  │
│  │  - xDS client ◄────────┼──┤  - Binds Store          │  │  - Admin API (:15000)        │  │
│  │  - Config watcher      │  │    (policies → routes)  │  │  - Metrics Server (:15020)   │  │
│  │  - Watch channels      │──►  - Discovery Store      │  │  - Readiness Server (:15021) │  │
│  │  - CA client           │  │    (workloads, svcs)    │  │  - Web UI (/ui)              │  │
│  └────────────────────────┘  └────────────┬────────────┘  └──────────────────────────────┘  │
│                                           │                                                 │
│  ═════════════════════════════════════════╪══════════════════════════════════════════════    │
│                                           ▼                                                 │
│  ┌──────────────────────────────────────────────────────────────────────────────────────┐   │
│  │                          PROXY GATEWAY  (proxy/)                                     │   │
│  │                                                                                      │   │
│  │   gateway.rs ─── Listener Management ─── Bind Resolution ─── Protocol Detection      │   │
│  │                                                                                      │   │
│  │   ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐               │   │
│  │   │  TCP Listeners   │    │  TLS Termination  │    │  HBONE Tunnel    │               │   │
│  │   │  (per-bind)      │    │  (transport/)     │    │  (hbone crate)   │               │   │
│  │   └────────┬─────────┘    └────────┬─────────┘    └────────┬─────────┘               │   │
│  │            └──────────────────┬────┴────────────────────────┘                         │   │
│  │                               ▼                                                      │   │
│  │            ┌─────────────── PROTOCOL ROUTER ──────────────────┐                      │   │
│  │            │                                                   │                      │   │
│  │            ▼                    ▼                    ▼          ▼                      │   │
│  │   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐  ┌────────────┐           │   │
│  │   │  HTTP Proxy   │    │  MCP Router   │    │  A2A Router   │  │ TCP Proxy  │           │   │
│  │   │  (httpproxy)  │    │  (mcp/)       │    │  (a2a/)       │  │ (tcpproxy) │           │   │
│  │   └──────┬───────┘    └──────┬───────┘    └──────┬───────┘  └─────┬──────┘           │   │
│  │          │                    │                    │                │                   │   │
│  └──────────┼────────────────────┼────────────────────┼────────────────┼──────────────────┘   │
│             │                    │                    │                │                       │
│  ═══════════╪════════════════════╪════════════════════╪════════════════╪═══════════════════    │
│             ▼                    ▼                    ▼                                       │
│  ┌──────────────────────────────────────────────────────────────────────────────────────┐    │
│  │                      HTTP FILTER CHAIN  (http/)                                      │    │
│  │                                                                                      │    │
│  │  ┌─── FRONTEND FILTERS (request path) ────────────────────────────────────────────┐  │    │
│  │  │                                                                                │  │    │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐             │  │    │
│  │  │  │  CORS    │►│  CSRF    │►│  Auth    │►│  AuthZ   │►│  Rate    │             │  │    │
│  │  │  │          │ │          │ │          │ │  (RBAC)  │ │  Limit   │             │  │    │
│  │  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘             │  │    │
│  │  │                                │                                               │  │    │
│  │  │                  ┌─────────────┼──────────────┐                                │  │    │
│  │  │                  ▼             ▼              ▼                                 │  │    │
│  │  │            ┌──────────┐ ┌──────────┐ ┌──────────────┐                          │  │    │
│  │  │            │  JWT     │ │ BasicAuth│ │  API Key     │                          │  │    │
│  │  │            └──────────┘ └──────────┘ └──────────────┘                          │  │    │
│  │  │                                                                                │  │    │
│  │  │  ┌──────────┐ ┌──────────────┐ ┌───────────────┐ ┌──────────────────┐         │  │    │
│  │  │  │  Ext     │►│  CEL         │►│  Header       │►│  Session         │         │  │    │
│  │  │  │  AuthZ   │ │  Transform   │ │  Modification │ │  Persistence     │         │  │    │
│  │  │  └──────────┘ └──────────────┘ └───────────────┘ └──────────────────┘         │  │    │
│  │  └────────────────────────────────────────────────────────────────────────────────┘  │    │
│  │                                                                                      │    │
│  │  ┌─── BACKEND FILTERS ────────────────────────────────────────────────────────────┐  │    │
│  │  │                                                                                │  │    │
│  │  │  ┌──────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐              │  │    │
│  │  │  │ Backend  │►│  Outlier     │►│  Health      │►│  Ext Proc    │              │  │    │
│  │  │  │ TLS      │ │  Detection   │ │  Checks      │ │  (gRPC)      │              │  │    │
│  │  │  └──────────┘ └──────────────┘ └──────────────┘ └──────────────┘              │  │    │
│  │  │                                                                                │  │    │
│  │  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐                           │  │    │
│  │  │  │  Retry       │►│  Timeout     │►│  Compression │                           │  │    │
│  │  │  │  Policy      │ │  Policy      │ │              │                           │  │    │
│  │  │  └──────────────┘ └──────────────┘ └──────────────┘                           │  │    │
│  │  └────────────────────────────────────────────────────────────────────────────────┘  │    │
│  └──────────────────────────────────────────────────────────────────────────────────────┘    │
│                                           │                                                  │
│  ═════════════════════════════════════════╪══════════════════════════════════════════════     │
│                                           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────────────────┐    │
│  │                          PROTOCOL HANDLERS                                           │    │
│  │                                                                                      │    │
│  │  ┌────────────────────────┐  ┌──────────────────────────┐  ┌──────────────────────┐  │    │
│  │  │  MCP Handler (mcp/)    │  │  A2A Handler (a2a/)       │  │  LLM Handler (llm/)  │  │    │
│  │  │                        │  │                           │  │                      │  │    │
│  │  │  - Session Mgmt        │  │  - Agent Card Discovery   │  │  PROVIDERS:          │  │    │
│  │  │  - SSE Transport       │  │  - JSON-RPC Invocation    │  │  ┌────────────────┐  │  │    │
│  │  │  - Streamable HTTP     │  │  - Task Management        │  │  │  Anthropic     │  │  │    │
│  │  │  - Stream Merging      │  │                           │  │  │  OpenAI        │  │  │    │
│  │  │  - OpenAPI → MCP       │  │                           │  │  │  Azure OpenAI  │  │  │    │
│  │  │  - RBAC per resource   │  │                           │  │  │  Bedrock       │  │  │    │
│  │  │  - Stdio bridge        │  │                           │  │  │  Vertex AI     │  │  │    │
│  │  │                        │  │                           │  │  │  Gemini        │  │  │    │
│  │  │  TRANSPORTS:           │  │                           │  │  └────────────────┘  │  │    │
│  │  │  ┌──────┐ ┌─────────┐ │  │                           │  │                      │  │    │
│  │  │  │ SSE  │ │Streamabl│ │  │                           │  │  POLICIES:           │  │    │
│  │  │  │      │ │  HTTP   │ │  │                           │  │  - Prompt Guards     │  │    │
│  │  │  └──────┘ └─────────┘ │  │                           │  │  - Token Counting    │  │    │
│  │  │  ┌──────┐ ┌─────────┐ │  │                           │  │  - PII Detection     │  │    │
│  │  │  │Stdio │ │WebSocket│ │  │                           │  │  - Moderation        │  │    │
│  │  │  └──────┘ └─────────┘ │  │                           │  │  - Format Conversion │  │    │
│  │  └────────────────────────┘  └──────────────────────────┘  └──────────────────────┘  │    │
│  └──────────────────────────────────────────────────────────────────────────────────────┘    │
│                                           │                                                  │
│  ═════════════════════════════════════════╪══════════════════════════════════════════════     │
│                                           ▼                                                  │
│  ┌──────────────────────────────────────────────────────────────────────────────────────┐    │
│  │                          UPSTREAM CLIENT  (client/)                                   │    │
│  │                                                                                      │    │
│  │  ┌─────────────┐  ┌───────────────┐  ┌─────────────┐  ┌──────────────────────────┐  │    │
│  │  │  HTTP Client │  │  DNS Resolver  │  │  Connection │  │  Load Balancer           │  │    │
│  │  │  (hyper)     │  │  (hickory)     │  │  Pooling    │  │  (types/loadbalancer.rs) │  │    │
│  │  └──────┬──────┘  └───────────────┘  │  (pingora)   │  │  - Weighted random       │  │    │
│  │         │                             └─────────────┘  │  - Endpoint scoring       │  │    │
│  │         │         ┌───────────────┐  ┌─────────────┐   └──────────────────────────┘  │    │
│  │         │         │  Backend TLS   │  │  HBONE      │                                 │    │
│  │         │         │  (rustls)      │  │  Tunnel     │                                 │    │
│  │         │         └───────────────┘  └─────────────┘                                 │    │
│  │         │         ┌───────────────┐  ┌─────────────┐                                 │    │
│  │         │         │  CONNECT      │  │  Azure      │                                 │    │
│  │         │         │  Tunnel       │  │  Managed ID │                                 │    │
│  │         │         └───────────────┘  └─────────────┘                                 │    │
│  └─────────┼────────────────────────────────────────────────────────────────────────────┘    │
│            │                                                                                 │
│  ┌─────────┼────────────────────────────────────────────────────────────────────────────┐    │
│  │         │              OBSERVABILITY  (telemetry/)                                    │    │
│  │         │                                                                             │    │
│  │  ┌──────┴──────┐  ┌───────────────────┐  ┌──────────────────────┐                    │    │
│  │  │  Structured  │  │  Prometheus        │  │  OpenTelemetry       │                    │    │
│  │  │  Logging     │  │  Metrics           │  │  Tracing (OTLP)      │                    │    │
│  │  │  (tracing)   │  │  (prometheus-      │  │  (opentelemetry-     │                    │    │
│  │  │              │  │   client)          │  │   otlp)              │                    │    │
│  │  └──────────────┘  └───────────────────┘  └──────────────────────┘                    │    │
│  └───────────────────────────────────────────────────────────────────────────────────────┘    │
│                                           │                                                  │
│  ┌────────────────────────────────────────┼─────────────────────────────────────────────┐    │
│  │                   CEL ENGINE  (cel/ + celx + cel-fork)                                │    │
│  │                                                                                      │    │
│  │  ┌──────────────┐  ┌───────────────┐  ┌──────────────────────────────────────────┐   │    │
│  │  │  CEL Parser   │  │  CEL Evaluator│  │  Custom Extensions (celx)                │   │    │
│  │  │  (cel-fork)   │  │  (cel-fork)   │  │  - IP/CIDR matching  - Regex             │   │    │
│  │  │              │  │               │  │  - UUID generation   - Base64             │   │    │
│  │  │              │  │               │  │  - JSON functions    - String ops          │   │    │
│  │  │              │  │               │  │  - Header modifier   - filterKeys          │   │    │
│  │  └──────────────┘  └───────────────┘  └──────────────────────────────────────────┘   │    │
│  └──────────────────────────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
            │                                                       │
            ▼                                                       ▼
┌──────────────────────┐                            ┌──────────────────────────┐
│  UPSTREAM BACKENDS   │                            │  EXTERNAL SERVICES       │
│                      │                            │                          │
│  - MCP Servers       │                            │  - OIDC / OAuth2         │
│  - A2A Agents        │                            │  - Ext AuthZ (gRPC)      │
│  - LLM APIs          │                            │  - Ext Proc (gRPC)       │
│  - HTTP Services     │                            │  - Rate Limit Service    │
│  - gRPC Services     │                            │  - OTel Collector        │
│  - OpenAPI Services  │                            │  - Citadel CA            │
└──────────────────────┘                            └──────────────────────────┘
```

## Crate Dependency Graph

```
                    ┌─────────────────────┐
                    │  agentgateway-app   │
                    │  (binary entry)     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │    agentgateway     │  ◄── Main library crate
                    │    (crates/         │
                    │     agentgateway)   │
                    └──┬──────┬──────┬───┘
                       │      │      │
            ┌──────────┘      │      └──────────┐
            ▼                 ▼                  ▼
   ┌──────────────┐  ┌──────────────┐   ┌──────────────┐
   │  agent-core  │  │  agent-xds   │   │  agent-hbone │
   │  (crates/    │  │  (crates/    │   │  (crates/    │
   │   core)      │  │   xds)       │   │   hbone)     │
   │              │  │              │   │              │
   │  - prelude   │  │  - xDS proto │   │  - HBONE     │
   │  - strings   │  │  - ADS       │   │    protocol  │
   │  - metrics   │  │    client    │   │  - Conn pool │
   │  - drain     │  │  - Resource  │   │  - Workload  │
   │  - readiness │  │    handlers  │   │    identity  │
   │  - signals   │  └──────┬───────┘   └──────┬───────┘
   └──────┬───────┘         │                   │
          │                 │                   │
          └─────────┬───────┘                   │
                    │                           │
                    ▼                           │
           ┌──────────────┐                    │
           │  agent-celx  │ ◄──────────────────┘
           │  (crates/    │
           │   celx)      │
           │              │
           │  - Custom    │
           │    functions │
           └──────┬───────┘
                  │
                  ▼
        ┌──────────────────┐
        │  cel + cel-derive│
        │  (crates/        │
        │   cel-fork)      │
        │                  │
        │  - Parser        │
        │  - Evaluator     │
        │  - Proc macros   │
        └──────────────────┘
```

## Request Flow

```
 Client Request
      │
      ▼
 ┌──────────┐     ┌──────────────────────────────────────────────────────┐
 │  TCP      │     │                    gateway.rs                        │
 │  Listener │────►│  1. Accept connection                                │
 │           │     │  2. TLS termination (if configured)                  │
 └──────────┘     │  3. Resolve Bind (listener + route match)            │
                  │  4. Detect protocol (HTTP/MCP/A2A/TCP)               │
                  └───────────────────────┬──────────────────────────────┘
                                          │
                    ┌─────────────────────┼─────────────────────┐
                    │                     │                     │
                    ▼                     ▼                     ▼
             ┌────────────┐       ┌────────────┐        ┌────────────┐
             │  HTTP/LLM  │       │    MCP     │        │    A2A     │
             │  httpproxy │       │   router   │        │   router   │
             └─────┬──────┘       └─────┬──────┘        └─────┬──────┘
                   │                    │                      │
                   ▼                    ▼                      │
        ┌──────────────────┐  ┌──────────────────┐            │
        │ FRONTEND FILTERS │  │ MCP-specific:    │            │
        │                  │  │ - Session mgmt   │            │
        │ CORS → CSRF →   │  │ - RBAC per tool  │            │
        │ Auth → AuthZ →   │  │ - Stream merge   │            │
        │ Rate Limit →     │  │ - OpenAPI→MCP    │            │
        │ CEL Transform →  │  │                  │            │
        │ Ext Proc         │  └────────┬─────────┘            │
        └────────┬─────────┘           │                      │
                 │                     │                      │
                 ▼                     ▼                      ▼
        ┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
        │ BACKEND FILTERS  │  │ Upstream MCP     │  │ Upstream A2A     │
        │                  │  │ Connection       │  │ Connection       │
        │ Backend TLS →    │  │                  │  │                  │
        │ Load Balance →   │  │ - SSE            │  │ - Agent Cards    │
        │ Retry →          │  │ - Streamable HTTP│  │ - JSON-RPC      │
        │ Timeout →        │  │ - Stdio          │  │                  │
        │ Compression      │  │ - WebSocket      │  │                  │
        └────────┬─────────┘  └────────┬─────────┘  └────────┬────────┘
                 │                     │                      │
                 └─────────────────────┼──────────────────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │  Upstream Client  │
                              │  - DNS resolve    │
                              │  - TLS handshake  │
                              │  - Conn pooling   │
                              │  - Send request   │
                              └────────┬─────────┘
                                       │
                                       ▼
                              ┌──────────────────┐
                              │  Backend Server  │
                              └──────────────────┘

                     ── Throughout the entire flow ──

                  ┌──────────────────────────────────────┐
                  │  OBSERVABILITY (cross-cutting)        │
                  │                                       │
                  │  Metrics ─► Prometheus                │
                  │  Traces  ─► OTel Collector (OTLP)    │
                  │  Logs    ─► Structured (tracing)      │
                  │  Access Logs ─► OTel / CEL-filtered   │
                  └──────────────────────────────────────┘
```

## Configuration Flow

```
                 ┌───────────────┐        ┌───────────────┐
                 │  YAML Config  │        │  xDS Server   │
                 │  (local file) │        │  (remote)     │
                 └───────┬───────┘        └───────┬───────┘
                         │  file watch             │ gRPC stream
                         ▼                         ▼
                 ┌─────────────────────────────────────────┐
                 │          STATE MANAGER                   │
                 │                                          │
                 │  Parses config ──► Validates ──► Builds  │
                 │  Watches changes   Resolves     internal │
                 │                    references   types    │
                 └──────────────────────┬──────────────────┘
                                        │ watch::channel
                                        ▼
                 ┌─────────────────────────────────────────┐
                 │              STORES                      │
                 │                                          │
                 │  ┌─────────────┐  ┌──────────────────┐  │
                 │  │ Binds Store │  │ Discovery Store   │  │
                 │  │             │  │                   │  │
                 │  │ Listeners   │  │ Workloads         │  │
                 │  │ Routes      │  │ Services          │  │
                 │  │ Backends    │  │ Identities        │  │
                 │  │ Policies:   │  │                   │  │
                 │  │  - Frontend │  │                   │  │
                 │  │  - Backend  │  │                   │  │
                 │  │  - Gateway  │  │                   │  │
                 │  │  - LLM Req  │  │                   │  │
                 │  │  - LLM Resp │  │                   │  │
                 │  └─────────────┘  └──────────────────┘  │
                 └─────────────────────────────────────────┘
                            │
                            │  Arc<RwLock<...>>
                            ▼
                 ┌─────────────────────────────────────────┐
                 │  PROXY GATEWAY                          │
                 │  (reads stores on each request)         │
                 └─────────────────────────────────────────┘
```
