# Evaluation Prep — S1-INFRA (55-9970)

---

## PART 1 — Presentation Script (3 minutes)

---

**[Opening]**

I worked on the S1-INFRA slice in Milestone 3.
My slice was responsible for two main things:
One — the API Gateway with JWT authentication.
Two — shared Kubernetes infrastructure: MongoDB, Grafana datasource provisioning, and the k8s manifests for the gateway itself.

---

**[Bug Fixes on S3's Work]**

Before starting my own deliverables, I reviewed my teammate's S3-INFRA branch and found 3 bugs:

**First** — wrong Java directory structure. The directory was literally named `com.team14.amazon.gateway` with dots — that's one single folder name, not a package hierarchy. Java requires nested folders: `com/team14/amazon/gateway`. This would have caused a compile failure.

**Second** — wrong Maven parent in `pom.xml`. S3 was inheriting from the root amazon pom and manually importing Spring Boot 3.4.4, but every other service in the project uses `spring-boot-starter-parent` 4.0.4. That's a major breaking version mismatch.

**Third** — Grafana was deployed with no datasource provisioning. It would start up but every dashboard panel would show "No data source found" because nothing told Grafana where Prometheus or Loki are.

I fixed all three and built my work on top.

---

**[JwtGatewayFilter — Core Deliverable]**

The `JwtGatewayFilter` is the heart of the slice. It implements `GlobalFilter` — meaning every single request passes through it before reaching any service.

What it does:

**Step 1** — checks if `X-Correlation-ID` exists in the request. If not, it generates a UUID and attaches it. This lets us trace a request across all microservice logs.

**Step 2** — if the path starts with `/api/auth/`, it bypasses JWT validation entirely and forwards the request. Login and register endpoints need to work without a token.

**Step 3** — for every other request, it reads the `Authorization: Bearer <token>` header. If missing → 401. If present → it parses the JWT using the `jjwt` library, extracts `uid` and `role` from the claims, and forwards them downstream as `X-User-Id` and `X-User-Role` headers. Services trust the gateway's stamp without re-validating the token themselves.

`getOrder()` returns -1 so this filter runs before anything else.

---

**[application.yml — The Critical Config Fix]**

In Spring Cloud 2025.x, the gateway routes config prefix changed. It must now be:
`spring.cloud.gateway.server.webflux.routes`
not the old:
`spring.cloud.gateway.routes`

This was causing every request to return 404 — routes weren't loading at all. Fixing this one line made routing work immediately. I also added the user-service route alongside S3's order-service route.

---

**[MongoDB on Kubernetes]**

I used a StatefulSet instead of a Deployment for MongoDB because MongoDB needs a stable identity and stable storage. The pod is always named `mongo-0`, and a 2Gi PVC is permanently bound to it — if the pod dies and restarts, the PVC re-attaches and all data is still there.

Credentials are not hardcoded — they come from a Kubernetes Secret.

The service is headless (`clusterIP: None`), which gives a stable DNS entry directly to the pod: `mongo-0.mongo.amazon.svc.cluster.local`.

---

**[Grafana Datasource Fix + User Dashboard]**

I created a ConfigMap called `grafana-datasources` that automatically provisions Prometheus on port 9090 and Loki on port 3100 when Grafana starts up. This fixed S3's "no data" bug.

I also created `user-dashboard.json` with 6 panels:
- 3 PromQL panels: Request Rate, Error Rate, Average Latency
- 3 LogQL panels: Error Logs, Auth Logs, Log Volume

---

**[Closing]**

My PR is #199, merged into main. It includes ~17 files — Java code, k8s manifests, and Grafana config. This work connects all services through a single gateway and gives them full observability through Grafana.

---

---

## PART 2 — Quick Reference Notes (glance at these during the talk)

```
□ S1-INFRA = API Gateway + MongoDB k8s + Grafana datasource + user dashboard

□ S3 bugs I fixed:
    - directory with dots → nested folders
    - wrong pom parent (3.4.4 → 4.0.4)
    - Grafana missing datasource ConfigMap

□ JwtGatewayFilter:
    - GlobalFilter + Ordered (order = -1)
    - /api/auth/ → bypass JWT
    - Bearer token → parse → X-User-Id, X-User-Role
    - X-Correlation-ID → generate UUID if missing

□ application.yml:
    - spring.cloud.gateway.server.webflux.routes ← THE CRITICAL PREFIX
    - port: 8080 in main (was 8085 in my original PR)

□ MongoDB:
    - StatefulSet (not Deployment) → stable name + stable PVC
    - Headless service (clusterIP: None) → direct DNS to pod
    - PVC: 2Gi ReadWriteOnce
    - Credentials from Kubernetes Secret

□ Grafana:
    - datasource ConfigMap → Prometheus (9090) + Loki (3100)
    - user-dashboard.json → 3 PromQL + 3 LogQL

□ PR #199 → github.com/yoyo12tech/14-ENGAZ-Amazon/pull/199

□ Key files in main:
    - api-gateway/src/main/java/.../filter/JwtGatewayFilter.java
    - api-gateway/src/main/resources/application.yml
    - api-gateway/pom.xml
    - k8s/statefulsets/mongo-statefulset.yaml
    - k8s/monitoring/grafana/grafana-datasources.yaml     ← renamed in main
    - k8s/api-gateway/gateway-deployment.yaml             ← moved in main
    - k8s/monitoring/grafana/dashboards/user-dashboard.json
```

---

---

## PART 3 — Evaluation Q&A Answers

---

### Q1 — Why StatefulSet for MongoDB, not Deployment?

> A Deployment treats every pod as identical and replaceable — if one dies, k8s spins up a new one with a random name and fresh storage. MongoDB can't work like that because it stores data.
>
> A StatefulSet gives MongoDB two guarantees a Deployment cannot: **a stable pod name** — always `mongo-0`, never random — and **the same PVC re-attached on restart**. So if mongo-0 crashes and comes back, it finds its data exactly where it left it. That's why any database on Kubernetes uses a StatefulSet.

---

### Q2 — Why separate namespaces? (amazon vs monitoring)

> Two reasons: **isolation** and **reusability**.
>
> The `amazon` namespace holds application workloads — gateway, order-service, user-service. The `monitoring` namespace holds observability infrastructure — Prometheus, Grafana, Loki.
>
> Keeping them separate means: if monitoring crashes, it doesn't take down the app. Also, Prometheus in `monitoring` can scrape metrics from *any* namespace — it's not tied to one application. If we add another project later, the same monitoring stack watches it with no changes needed.

---

### Q3 — Why NodePort for the API Gateway, not ClusterIP?

> ClusterIP is only reachable **inside** the cluster — pods can talk to it but nothing external can.
>
> NodePort exposes a port on every node's IP, making it reachable from outside the cluster. The gateway is the **entry point for external traffic** — curl, Postman, the frontend — so it must be NodePort. nodePort 30080 is how external clients reach it.
>
> Everything behind the gateway (user-service, order-service, MongoDB) uses ClusterIP because only the gateway needs to reach them, not the outside world.

---

### Q4 — Why does MongoDB use NodePort rather than ClusterIP? ⚠️ TRICK QUESTION

> **MongoDB does NOT use NodePort.** It uses a **headless service** — `clusterIP: None`.
>
> A headless service creates no load balancer IP at all. Instead, k8s creates a DNS entry pointing directly to the pod: `mongo-0.mongo.amazon.svc.cluster.local`. This gives services a stable address to connect to.
>
> Using NodePort for a database would expose it to the outside world — that's a serious security risk. A database should only be reachable by services inside the cluster.

---

### Q5 — How does MongoDB achieve stable connection and stable storage?

> Three things working together:
>
> **First** — the StatefulSet gives it a fixed pod name `mongo-0` that never changes.
>
> **Second** — the headless service creates a fixed DNS entry pointing directly to that pod. Services always know where to find it.
>
> **Third** — the PVC with 2Gi is permanently bound to `mongo-0`. Even if the pod is deleted and recreated, Kubernetes re-attaches the same volume. All data is still there.
>
> Stable name + stable DNS + stable storage = stable database.

---

### Analogies (if they ask you to explain simply)

| Concept | Analogy |
|---|---|
| **API Gateway** | Hotel front desk — every guest goes through it before reaching their room |
| **JWT token** | Concert wristband — security checks it once at the door, you walk freely inside after |
| **X-Correlation-ID** | Restaurant order number — follows the order from cashier to kitchen to waiter |
| **X-User-Id / X-User-Role headers** | Gateway acts like passport control — validates your passport, writes an internal note "this person is Admin id 42", and services downstream trust that note without re-checking the passport |
| **StatefulSet vs Deployment** | Deployment = food truck (identical, replaceable, anywhere). StatefulSet = post office branch (fixed address, fixed name, its own mailbox) |
| **PVC** | Storage unit rental — even if MongoDB moves out and comes back, it returns with the same key and finds its belongings untouched |
| **Grafana datasource ConfigMap** | TV antenna cable — S3 set up the TV (Grafana) but forgot to plug in the cable. The ConfigMap is the cable |
| **Spring Cloud 2025.x prefix** | A street address that changed zip codes — config was sending mail to the old zip code so nothing arrived |

---
