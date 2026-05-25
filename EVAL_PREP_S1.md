# Evaluation Prep — S1-INFRA (55-9970)

---

## PART 1 — Script التقديم (3 دقايق)

---

**[افتتاح]**

أنا شغلت على الـ S1-INFRA slice في Milestone 3.
الـ slice بتاعتي كانت مسؤولة عن حاجتين أساسيتين:
واحد — الـ API Gateway بالكامل مع الـ JWT authentication.
اتنين — الـ shared infrastructure على Kubernetes: MongoDB, Grafana datasource provisioning, والـ k8s manifests للـ gateway نفسه.

---

**[Bug Fixes على شغل S3]**

قبل ما أبدأ في شغلي، لقيت إن الـ teammate اللي شغال على S3-INFRA عمل commit فيه 3 bugs:

الأول — مسار الـ Java files غلط. كان عامل directory اسمه `com.team14.amazon.gateway` بنقاط — ده اسم directory واحد مش package hierarchy. Java بتحتاج folders متداخلة: `com/team14/amazon/gateway`. ده كان هيخلي الـ compiler يفشل خالص.

التاني — الـ `pom.xml` كان بيورث من الـ root pom بدل `spring-boot-starter-parent`، وكان مستخدم Spring Boot 3.4.4 بينما باقي الـ services كلها على 4.0.4. ده breaking change كبير.

التالت — Grafana كانت بتشتغل من غير datasource provisioning. يعني الـ dashboards كانت هتعلي بس من غير data — كل panel بيقول "No data source found".

صلحت الـ 3 bugs دول وبنيت شغلي فوقيهم.

---

**[JwtGatewayFilter — القلب بتاع الـ slice]**

الـ `JwtGatewayFilter` ده الـ component الأساسي. هو بـ implements الـ `GlobalFilter` — يعني كل request بيعدي عليه قبل ما يوصل لأي service.

بيعمل إيه بالظبط؟

أول حاجة — بيشوف لو في `X-Correlation-ID` في الـ request. لو مش موجود بيعمل UUID جديد ويحطه. ده بيساعدنا نتتبع الـ request عبر كل الـ logs.

تاني حاجة — لو الـ path بيبدأ بـ `/api/auth/` بيعدّيه على طول من غير ما يتحقق من الـ JWT. عشان الـ login و register محتاجين يعدوا من غير token.

تالت حاجة — لأي request تاني، بيشوف الـ `Authorization: Bearer <token>` header. لو مش موجود يرجع 401. لو موجود بيعمل parse للـ JWT باستخدام الـ `jjwt` library، بيطلع منه الـ `uid` و الـ `role`، وبيبعتهم downstream كـ headers: `X-User-Id` و `X-User-Role`. بكده الـ services بتثق في الـ gateway من غير ما تعمل JWT validation هي نفسها.

الـ `getOrder()` بيرجع -1 عشان الـ filter ده يشتغل قبل أي filter تاني.

---

**[application.yml — Config Prefix Fix]**

في Spring Cloud 2025.x، الـ routes config prefix اتغير. بقى لازم تكتب:
`spring.cloud.gateway.server.webflux.routes`
مش
`spring.cloud.gateway.routes`

ده كان سبب إن كل الـ requests كانت بترجع 404. لما عرفت السبب وصلحت السطر ده، الـ routing اشتغل صح فوراً.

---

**[MongoDB على Kubernetes]**

عملت StatefulSet مش Deployment للـ MongoDB عشان MongoDB محتاجة هوية ثابتة وـ storage ثابت. الـ pod دايماً اسمه `mongo-0`، وفي PVC بـ 2Gi مربوط بيه — لو الـ pod مات وراح الـ PVC بيتلم تاني وكل الـ data موجودة.

الـ credentials مش hardcoded — جاية من Kubernetes Secret.

---

**[Grafana Datasource Fix + User Dashboard]**

عملت ConfigMap اسمه `grafana-datasources` بيعمل provision لـ Prometheus على port 9090 ولـ Loki على port 3100 أوتوماتيك لما Grafana بتشتغل.

وعملت `user-dashboard.json` فيه 6 panels:
- 3 PromQL: Request Rate, Error Rate, Average Latency
- 3 LogQL: Error Logs, Auth Logs, Log Volume

---

**[خلاصة]**

الـ PR بتاعي رقم 199، merge اتعمل على main. فيه 17 file تقريباً — بين Java code وـ k8s manifests وـ Grafana config. الشغل ده بيربط كل الـ services ببعض من خلال gateway واحد، وبيديها observability من خلال Grafana.

---

---

## PART 2 — Quick Notes (بصّ فيهم أثناء التقديم)

```
□ S1-INFRA = API Gateway + MongoDB k8s + Grafana datasource + user dashboard

□ S3 bugs صلحتها:
    - directory بنقاط → folders متداخلة
    - pom parent غلط (3.4.4 → 4.0.4)
    - Grafana من غير datasource ConfigMap

□ JwtGatewayFilter:
    - GlobalFilter + Ordered (order = -1)
    - /api/auth/ → bypass
    - Bearer token → parse → X-User-Id, X-User-Role
    - X-Correlation-ID → UUID لو مش موجود

□ application.yml:
    - spring.cloud.gateway.server.webflux.routes ← المهم
    - port: 8080 (اتغير في main من 8085)

□ MongoDB:
    - StatefulSet (مش Deployment) → stable name + stable PVC
    - Headless service (clusterIP: None) → DNS مباشر للـ pod
    - PVC: 2Gi ReadWriteOnce
    - Credentials من Secret

□ Grafana:
    - datasource ConfigMap → Prometheus (9090) + Loki (3100)
    - user-dashboard.json → 3 PromQL + 3 LogQL

□ PR #199 → github.com/yoyo12tech/14-ENGAZ-Amazon/pull/199
```

---

---

## PART 3 — إجابات أسئلة الـ Evaluation

---

### سؤال 1 — ليه StatefulSet للـ MongoDB مش Deployment؟

> الـ Deployment بيعامل كل pod إنه قابل للاستبدال — لو مات بيجيب واحد تاني باسم عشوائي ومن غير data. MongoDB مش تنفع كده عشان هي بتحتفظ بـ data.
>
> الـ StatefulSet بيديها حاجتين مش بيديهمهمش الـ Deployment: **اسم ثابت للـ pod** — دايماً `mongo-0` مش اسم random — و**نفس الـ PVC بترجع تتربط بيه** لو الـ pod اتعمله restart. يعني MongoDB بتصحى وتلاقي الـ data بتاعتها في نفس المكان. عشان كده أي database على Kubernetes بتستخدم StatefulSet.

---

### سؤال 2 — ليه في namespaces منفصلة؟ (amazon و monitoring)

> فيه سببين: **العزل** و**إعادة الاستخدام**.
>
> الـ namespace بتاع `amazon` فيه الـ application workloads — gateway, order-service, user-service. الـ namespace بتاع `monitoring` فيه الـ observability infrastructure — Prometheus, Grafana, Loki.
>
> لو الـ monitoring وقع مش هيأثر على الـ app. وكمان Prometheus في monitoring قادر يـ scrape metrics من أي namespace — مش مقيد بـ application واحد. لو حبينا نضيف project تاني في المستقبل، نفس الـ monitoring stack هيشتغل عليه من غير ما نغير حاجة.

---

### سؤال 3 — ليه الـ API Gateway بيستخدم NodePort مش ClusterIP؟

> الـ ClusterIP بيكون متاح جوه الـ cluster بس — pods بتقدر تكلمه بس الـ outside world لأ.
>
> الـ NodePort بيفتح port على كل node في الـ cluster ويخليه متاح من برا. الـ Gateway هو نقطة الدخول للـ external traffic — curl, Postman, الـ frontend — فلازم يكون NodePort.
>
> كل حاجة ورا الـ gateway (user-service, order-service, MongoDB) بتستخدم ClusterIP عشان بس الـ gateway هو اللي محتاج يوصلهم، مش أي حاجة من برا.

---

### سؤال 4 — ليه MongoDB بتستخدم NodePort مش ClusterIP؟ ⚠️ TRICK

> **MongoDB مش بتستخدم NodePort.** بتستخدم **headless service** — يعني `clusterIP: None`.
>
> الـ headless service مش بيعمل load balancer IP خالص — بدل كده بيعمل DNS entry مباشر للـ pod: `mongo-0.mongo.amazon.svc.cluster.local`. ده بيديها عنوان ثابت الـ services تتكلم معاه.
>
> لو عملنا NodePort للـ MongoDB ده معناه إننا بنفضح الـ database للـ outside world — ده security risk كبير. Database من المفروض متتكلمش معاها إلا الـ services من جوا الـ cluster.

---

### سؤال 5 — إزاي MongoDB بتحقق stable connection وـ stable storage؟

> تلت حاجات بيشتغلوا مع بعض:
>
> **الأول** — الـ StatefulSet بيديه اسم ثابت `mongo-0` — مش بيتغير أبداً.
>
> **التاني** — الـ headless service بيعمل DNS entry ثابت بيشاور على الـ pod مباشرة. الـ services دايماً عارفة تلاقيه.
>
> **التالت** — الـ PVC بـ 2Gi متربوط بـ `mongo-0` بشكل دايم. حتى لو الـ pod اتمسح وراح، Kubernetes بيربط نفس الـ volume تاني. اسم ثابت + DNS ثابت + storage ثابت = database ثابتة.

---

### التشبيهات (لو سألوك تشرح ببساطة)

| الـ concept | التشبيه |
|---|---|
| **API Gateway** | الـ reception في الفندق — كل حاجة بتعدي منه قبل ما توصل للأوضة |
| **JWT token** | البراسليت في الـ concert — Security بتشوفه مرة واحدة عند الدخول، بعدين بتمشي في كل حتة |
| **X-Correlation-ID** | رقم الأوردر في المطعم — بيتبع الطلب من الكاشير للمطبخ للجرسون |
| **X-User-Id / X-User-Role headers** | الـ gateway بيعمل زي موظف الجوازات — يشوف الـ passport، يكتب نوتة داخلية "العميل ده Admin id 42"، وبعدين الـ services تاني ما بتشوفش الـ passport |
| **StatefulSet vs Deployment** | Deployment = عربية فود تراك — أي واحد في أي مكان. StatefulSet = فرع بريد — ليه عنوان ثابت وصندوق بريد ثابت |
| **PVC** | إيجار عقار — حتى لو MongoDB راحت وجت، بترجع تلاقي الأوضة بتاعتها بنفس المفتاح |
| **Grafana datasource ConfigMap** | كابل الـ TV — S3 ركّب التليفزيون (Grafana) بس منسي يوصل الأنتينة. الـ ConfigMap هو الكابل |
| **Spring Cloud 2025.x prefix** | عنوان بريدي اتغير. الـ config كانت بتبعت على العنوان القديم فمفيش حاجة بتوصل |

---
