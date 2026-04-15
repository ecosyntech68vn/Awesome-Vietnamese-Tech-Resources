# Awesome Vietnamese Tech Resources

> Tuyển tập công cụ, API, và tài nguyên mở miễn phí cho lập trình viên và kỹ sư Việt Nam — phát triển sản phẩm, IoT, AI/ML, DevOps, và hạ tầng số.

*A curated collection of free tools, APIs, and resources for Vietnamese developers — product development, IoT, AI/ML, DevOps, and digital infrastructure.*

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg)](http://creativecommons.org/publicdomain/zero/1.0/)

---

## Mục lục / Table of Contents

- [IoT Platforms & LPWAN](#iot-platforms--lpwan)
- [Data Pipelines & Time-Series](#data-pipelines--time-series)
- [Việt Nam APIs & Dữ liệu mở](#việt-nam-apis--dữ-liệu-mở)
- [Deployment & DevOps](#deployment--devops)
- [AI / ML Infrastructure](#ai--ml-infrastructure)
- [Digital Public Infrastructure](#digital-public-infrastructure)
- [Free APIs cho Sản phẩm](#free-apis-cho-sản-phẩm)
- [Dự án mã nguồn mở Việt Nam](#dự-án-mã-nguồn-mở-việt-nam)
- [NLP cho Tiếng Việt](#nlp-cho-tiếng-việt)
- [Công cụ Developer](#công-cụ-developer)
- [Kiến thức & Học tập](#kiến-thức--học-tập)

---

## IoT Platforms & LPWAN

Nền tảng IoT mã nguồn mở và miễn phí để xây dựng hệ thống giám sát, điều khiển, và phân tích dữ liệu cảm biến.

### Nền tảng IoT tổng hợp / General IoT Platforms

- [ThingsBoard](https://thingsboard.io/) — Nền tảng IoT mã nguồn mở phổ biến nhất, hỗ trợ giao thức MQTT, CoAP, HTTP, LwM2M. Có Community Edition miễn phí, dashboard trực quan, rule engine, OTA updates. *Phù hợp cho nông nghiệp thông minh, giám sát môi trường.*
- [FIWARE](https://www.fiware.org/) — Kiến trúc reference cho Smart Cities và Smart Agriculture, dựa trên NGSI-LD context broker. Ecosystem lớn với 100+ Generic Enablers. *Phù hợp cho tích hợp đa ngành.*
- [EdgeX Foundry](https://www.lfedge.org/projects/edgexfoundry) — Framework edge computing của Linux Foundation, chạy trên Raspberry Pi, gateway công nghiệp. Device services cho Modbus, BACnet, BLE. *Phù hợp cho xử lý dữ liệu cạnh biên.*
- [Mainflux](https://www.mainflux.com/) — Nền tảng IoT SaaS/PaaS mã nguồn mở, multi-tenant, hỗ trợ giao thức MQTT, HTTP, LwM2M, WebSocket. *Nhẹ, dễ triển khai.*
- [Magistrala](https://magistrala.io/) — Nền tảng IoT mã nguồn mở viết bằng Go, hỗ trợ MQTT, CoAP, HTTP, WebSocket. *Kiến trúc microservices, scale tốt.*
- [Apache StreamPipes](https://streampipes.apache.org/) — Nền tảng xử lý dữ liệu thời gian thực (streaming), không cần lập trình. Data sink/source connectors cho Kafka, MQTT, REST. *Phù hợp cho phân tích dữ liệu cảm biến real-time.*
- [eKuiper](https://ekuiper.org/) —规则引擎 cho edge analytics, viết bằng Go, xử lý dữ liệu IoT tại edge. Tích hợp với MQTT, Kafka,neuron. *Nhẹ, chạy trên embedded devices.*
- [Eclipse Kapua](https://www.eclipse.org/kapua/) — Nền tảng IoT platform của Eclipse Foundation, hỗ trợ device management, data management, API gateway. *Được sử dụng trong công nghiệp.*

### Message Brokers & Protocol Gateways

- [EMQX](https://www.emqx.io/) — MQTT Broker mã nguồn mở phổ biến nhất, hỗ trợ MQTT 5.0, rule engine, cluster mode. Có EMQX Cloud miễn phí 1000连接. *Thiết yếu cho hệ thống IoT quy mô lớn.*
- [VerneMQ](https://vernemq.com/) — MQTT broker viết bằng Erlang/Elixir, high availability, cluster-ready. *Phù hợp cho production với yêu cầu uptime cao.*
- [Apache Mosquitto](https://mosquitto.org/) — MQTT broker nhẹ, dễ cài đặt, phù hợp cho edge/gateway. *Là lựa chọn phổ biến cho Raspberry Pi và embedded Linux.*
- [Eclipse Hono](https://www.eclipse.org/hono/) — IoT gateway service của Eclipse, hỗ trợ MQTT, HTTP, CoAP, LwM2M. Kết nối với AMQP, Kafka. *Được dùng trong Eclipse IoT reference architecture.*

### LPWAN & LoRa

- [ChirpStack](https://www.chirpstack.io/) — LoRaWAN Network Server mã nguồn mở, giao diện web, REST API, gRPC. Tương thích với nhiều LoRa gateways. *Phù hợp triển khai mạng LoRaWAN tại Việt Nam.*
- [The Things Stack](https://www.thethingsnetwork.org/) — LoRaWAN Network Server (Community Edition miễn phí), có private deployment option. *Dễ bắt đầu với cộng đồng TTN Việt Nam.*
- [Helium Console](https://www.helium.com/console) — Nếu sử dụng Helium network, console miễn phí để quản lý devices và data credits.

### Device Management & Edge

- [Eclipse Kura](https://www.eclipse.org/kura/) — Framework cho IoT gateway, OSGi-based, hỗ trợ Modbus, CAN bus, serial, GPIO. *Phù hợp cho gateway công nghiệp.*
- [Eclipse Ditto](https://www.eclipse.org/ditto/) — Digital Twin framework, quản lý trạng thái thiết bị ảo. Tích hợp với NGSI, MQTT, HTTP. *Dùng trong FIWARE ecosystem.*
- [Mender](https://mender.io/) — OTA update system miễn phí cho IoT devices, hỗ trợ ARM, x86, Yocto, Debian. *Bảo mật, atomic updates.*
- [Wyatt](https://github.com/ThingsPanel/wyatt) — Device protocol adapter gateway, chuyển đổi Modbus RTU/TCP, BACnet, KNX sang HTTP/MQTT. *Gateway protocol converter nhẹ.*

---

## Data Pipelines & Time-Series

Công cụ xử lý, lưu trữ và phân tích dữ liệu chuỗi thời gian — phù hợp cho cảm biến IoT, metrics, và analytics.

- [Apache Kafka](https://kafka.apache.org/) — Distributed event streaming platform, xử lý millions messages/giây. MirrorMaker 2 cho cross-cluster replication. *Nền tảng trung tâm cho data pipeline.*
- [Apache IoTDB](https://iotdb.apache.org/) — Time-series DB được phát triển bởi Apache và Tsinghua University, tối ưu cho IoT data (sensor timestamps, compression). Hỗ trợ MQTT, Grafana connector. *Rất phù hợp cho dữ liệu cảm biến nông nghiệp Việt Nam.*
- [InfluxDB](https://www.influxdata.com/) — Time-series DB với InfluxQL và Flux, built-in downsampling, retention policies. InfluxDB OSS miễn phí. *Dashboard tích hợp với Telegraf.*
- [TimescaleDB](https://www.timescale.com/) — PostgreSQL extension cho time-series data, hypertables, continuous aggregates. Dùng được ngay trên PostgreSQL infrastructure có sẵn. *Kết hợp tốt với GIS data.*
- [QuestDB](https://questdb.io/) — Time-series DB viết bằng Java, columnar storage, SQL interface, ingestion qua InfluxDB line protocol, HTTP, Kafka. *Performance rất cao.*
- [TDengine](https://www.taosdata.com/) — Time-series DB tối ưu cho IoT, super table, caching + stream processing trong một. Có REST API và connectors. *Khởi nguồn từ Trung Quốc, đang phổ biến ở Đông Á.*
- [Apache Druid](https://druid.apache.org/) — OLAP database cho real-time analytics, ingestion từ Kafka, Kinesis. *Phù hợp cho dashboard analytics với latency thấp.*
- [Airbyte](https://airbyte.com/) — Data integration platform (ELT), 300+ connectors, dùng được cho kéo dữ liệu từ API Vietnam (websites, government data) vào warehouse. *Miễn phí, self-hosted.*
- [Apache Flink](https://flink.apache.org/) — Stream processing framework, complex event processing, windowed aggregations. *Xử lý dữ liệu thời gian thực phức tạp.*
- [Apache Pulsar](https://pulsar.apache.org/) — Distributed messaging và streaming, multi-tenancy, geo-replication. *Thay thế Kafka với kiến trúc cloud-native hơn.*

---

## Việt Nam APIs & Dữ liệu mở

API và cổng dữ liệu mở liên quan đến Việt Nam — chất lượng không khí, nông nghiệp, môi trường, thời tiết.

### Chất lượng không khí / Air Quality

- [AQICN.org](https://aqicn.org/) — Dữ liệu chất lượng không khí real-time từ hơn 30 trạm đo tại Việt Nam (Hà Nội, TP.HCM, Đà Nẵng, Cần Thơ, Hải Phòng, ...). Token-based API miễn phí. Dùng token `demo` để test, hoặc đăng ký free account cho quota cao hơn.
  - API format: `https://api.waqi.info/feed/{city}/?token={TOKEN}`
  - Supported cities: `hanoi`, `ho-chi-minh`, `da-nang`, `can-tho`, `hai-phong`, `bien-hoa`, `vung-tau`, `nha-trang`, `hue`, `da-lat`
- [IQAir AirVisual API](https://www.iqair.com/air-pollution-data-api) — API mở rộng với data từ 70,000+ trạm toàn cầu. Free tier: 10,000 credits/tháng.
- [OpenAQ](https://openaq.org/) — Nền tảng dữ liệu không khí mở toàn cầu, API miễn phí, có data cho các thành phố lớn VN.

### Dữ liệu mở Chính phủ / Government Open Data

- [Open Data Portal Vietnam](https://open.data.gov.vn/) — Cổng dữ liệu mở quốc gia (CKAN-based), chứa dữ liệu kinh tế, xã hội, môi trường. Không cần authentication cho phần lớn datasets.
- [Data Mekong / MRC](https://www.mrcmekong.org/) — Dữ liệu thủy văn sông Mekong (lưu lượng, mực nước, chất lượng nước). APIs và downloadable datasets.
- [FAO Digital Agriculture Vietnam](https://www.fao.org/vietnam/what-we-do/sustainable-agriculture/fao-and-digital-agriculture/en/) — Dữ liệu nông nghiệp, crops, livestock từ FAO.
- [SNNMT Đắk Lắk](http://snnmt.daklak.gov.vn/) — Sở TN&MT tỉnh Đắk Lắk có portal dữ liệu môi trường.
- [Trung tâm Chuyển giao Tri thức Việt](https://knolwedge-center.vn/) — Dữ liệu nông nghiệp, khí hậu, đất đai.
- [NIWE](https://niwe.io/) — National Institute of Water and Environment (Viện Khoa học Thủy lợi) có dữ liệu quan trắc nước.

### Thời tiết & Khí hậu / Weather & Climate

- [Open-Meteo](https://open-meteo.com/) — Weather API miễn phí, không cần API key, data cho toàn cầu bao gồm Việt Nam. Forecast 16 ngày, historical data, solar radiation.
- [WeatherAPI.com](https://www.weatherapi.com/) — Free tier: 1M calls/tháng, có dữ liệu cho tất cả tỉnh thành VN.
- [OpenWeatherMap](https://openweathermap.org/api) — Free tier: 60 calls/phút, forecast 5 ngày, historical.
- [Tomorrow.io](https://www.tomorrow.io/) — Hyper-local weather forecasting, free tier cho developers.
- [NOAA Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/) — Dữ liệu khí hậu lịch sử toàn cầu, bao gồm các trạm tại Việt Nam.

### Bản đồ & Địa lý / Mapping & Geospatial

- [Vietnam OpenStreetMap](https://www.openstreetmap.org/#map=7/16.5/107.5) — Dữ liệu bản đồ mở Việt Nam, tải về qua Overpass API.
- [MapTiler Cloud](https://www.maptiler.com/) — Free tier: 100k tile requests/tháng, vector tiles cho Việt Nam.
- [Mapbox](https://www.mapbox.com/) — Free tier: 50k map loads/tháng, vector tiles, geocoding cho VN.

### Tỷ giá & Kinh tế / Finance & Economy

- [SBV Exchange Rates](https://sbv.gov.vn/) — Tỷ giá chính thức từ Ngân hàng Nhà nước VN, có thể scrape từ website hoặc dùng API bên thứ ba.
- [XE Currency Data API](https://www.xe.com/currency-data/) — Free tier: 1500 requests/tháng, VND exchange rates.
- [Frankfurter API](https://www.frankfurter.app/) — Miễn phí, open source, VND supported.

---

## Deployment & DevOps

Nền tảng triển khai miễn phí và mã nguồn mở cho web app, API, và backend.

### Self-Hosted (Miễn phí, tự host)

- [CapRover](https://caprover.com/) — PaaS self-hosted miễn phí hoàn toàn, giao diện web, one-click apps (WordPress, Node.js, Python, PostgreSQL, MongoDB). Tương tự Heroku. *Rất phù hợp cho server riêng tại Việt Nam.*
- [Coolify](https://coolify.io/) — Self-hosted alternative to Heroku/Vercel, hỗ trợ Docker, git deploy, database. *Open source, đang phát triển rất nhanh.*
- [Yunohost](https://yunohost.org/) — OS cho self-hosting, đóng gói sẵn 200+ apps, perfect cho VPS Việt Nam.
- [CasaOS](https://www.casaos.io/) — Cloud home OS đơn giản, giao diện đẹp, quản lý Docker containers.
- [ProxySQL](https://proxysql.com/) — High-performance MySQL proxy cho load balancing và query routing.
- [Caddy](https://caddyserver.com/) — Web server tự động HTTPS, reverse proxy, dễ cấu hình. *Không cần certbot.*
- [Traefik](https://traefik.io/) — Reverse proxy và load balancer cho Docker/Kubernetes, auto-discovery.

### Cloud Platforms (Free Tier)

- [Railway](https://railway.app/) — NixOS-based deployment, $5 credit/tháng free, PostgreSQL, MySQL, MongoDB, Redis, Python, Node, Go, Rust. *Rất dễ dùng.*
- [Render](https://render.com/) — Free tier: web services (750h/tháng), PostgreSQL, Redis, cron jobs. *Auto-deploy từ GitHub.*
- [Fly.io](https://fly.io/) — Run apps close to users, 3 shared VMs free, edge deployments. *Tốt cho latency thấp ở Châu Á.*
- [Vercel](https://vercel.com/) — Frontend và serverless, hobby tier miễn phí. *Tốt nhất cho Next.js và static sites.*
- [Supabase](https://supabase.com/) — Firebase alternative, PostgreSQL + Auth + Storage + Realtime. Free tier: 500MB DB, 1GB storage, 50k monthly users.
- [PlanetScale](https://planetscale.com/) — Serverless MySQL, free tier: 1 database, 1B row reads.
- [Neon](https://neon.tech/) — Serverless PostgreSQL, free tier: 0.5GB storage, 3 branches.
- [MongoDB Atlas](https://www.mongodb.com/atlas) — Free tier: 512MB shared cluster.
- [Redis Cloud](https://redis.com/) — Free tier: 30MB, 1 database.

### Database-as-a-Service (Miễn phí)

- [ElephantSQL](https://www.elephantsql.com/) — PostgreSQL as a Service, free tier: 20MB, 5 concurrent connections.
- [CockroachDB Cloud](https://www.cockroachlabs.com/lp/serverless/) — Free tier: 10GB storage, Global distribution.
- [InfluxDB Cloud](https://www.influxdata.com/products/influxdb-cloud/) — Free tier: 30-day retention, 5GB storage.
- [ScyllaDB Cloud](https://www.scylladb.com/) — Free tier: 0.5 node, Cassandra-compatible.
- [QuestDB Cloud](https://questdb.io/cloud/) — Free tier: 1GB storage, hosted time-series DB.

### Monitoring & Observability

- [Grafana](https://grafana.com/) — Visualization và monitoring, miễn phí self-hosted, có Grafana Cloud free tier.
- [Prometheus](https://prometheus.io/) — Metrics collection và alerting, tích hợp với Grafana.
- [Sentry](https://sentry.io/) — Error tracking, free tier: 5k errors/tháng, 1 user.
- [Better Uptime](https://betteruptime.com/) — Uptime monitoring, free tier: 1 monitor.
- [UptimeRobot](https://uptimerobot.com/) — Free tier: 50 monitors, 30s intervals.
- [Checkly](https://www.checklyhq.com/) — API monitoring và synthetic testing, free tier: 50k checks/tháng.
- [Gatus](https://gatus.io/) — Health check dashboard tự host, nhẹ, cấu hình qua YAML.
- [kuma](https://kuma.io/) — Service mesh cho Kubernetes và VM, open source từ Kong.

---

## AI / ML Infrastructure

Công cụ hạ tầng cho huấn luyện, triển khai và vận hành mô hình AI/ML.

### Training & Distributed Computing

- [Horovod](https://horovod.ai/) — Distributed training framework for TensorFlow, PyTorch, MXNet. Hỗ trợ multi-GPU, multi-node qua NCCL, MPI. *Từ Uber, dùng cho training LLM scale.*
- [Ray](https://ray.io/) — Distributed computing Python framework, Ray Tune (hyperparameter search), Ray Serve (serving), RLlib (reinforcement learning). *Nền tảng cho nhiều AI frameworks.*
- [PyTorch Distributed](https://pytorch.org/tutorials/intermediate/dist_tuto.html) — Native distributed training trong PyTorch, DDP, FSDP.
- [DeepSpeed](https://www.deepspeed.ai/) — Optimization library for PyTorch, 3D parallelism, ZeRO optimization, inference optimization. *Từ Microsoft, dùng trong many open LLMs.*
- [Lightning AI](https://lightning.ai/) — PyTorch wrapper cho distributed training, multi-GPU, TPU, auto-logging. *Đơn giản hóa training pipeline.*

### Experiment Tracking & ML Ops

- [MLflow](https://mlflow.org/) — Open source ML lifecycle platform, tracking experiments, model registry, serving. *Phổ biến nhất trong open source ML tools.*
- [DVC](https://dvc.org/) — Data version control cho ML, git-like commands cho data/artifacts, pipeline tracking. *Tích hợp với S3, GCS, Azure Blob.*
- [Weights & Biases](https://wandb.ai/) — Experiment tracking, model versioning, free tier: 100GB, collaboration tools. *Tiêu chuẩn trong research community.*
- [Neptune.ai](https://neptune.ai/) — Unified experiment tracking, free tier: 100GB.
- [Aim](https://aimstack.io/) — Open source experiment tracker với giao diện đẹp, tìm kiếm mạnh.
- [ClearML](https://clear.ml/) — ML/DL experiment manager, orchestrator, data management. Open source và free tier.
- [Metaflow](https://metaflow.org/) — Workflow framework từ Netflix, human-friendly Python, non-technical team members có thể dùng.

### Model Serving & Deployment

- [Seldon Core](https://www.seldon.io/tech/products/core/) — Model serving platform cho Kubernetes, A/B testing, canary deployment, explainers. *Production-grade ML serving.*
- [Kubeflow](https://kubeflow.org/) — ML toolkit for Kubernetes, pipeline (KFP), training operators, serving (KServe). *Comprehensive MLOps platform.*
- [BentoML](https://www.bentoml.org/) — Framework cho packaging và serving ML models, multi-framework support, auto-generate Docker images. *Đơn giản hóa deployment.*
- [Ray Serve](https://docs.ray.io/en/latest/serve/) — Scalable model serving built on Ray, async, multi-model.
- [Triton Inference Server](https://developer.nvidia.com/nvidia-triton-inference-server) — GPU-optimized inference server từ NVIDIA, TensorFlow, PyTorch, ONNX support.
- [vLLM](https://github.com/vllm-project/vllm) — High-throughput LLM inference engine với PagedAttention, continuous batching. *Fast inference cho open LLMs.*
- [Ollama](https://ollama.ai/) — Run LLMs locally (Llama, Mistral, Phi, etc.) với simple CLI. *Tốt cho development và testing.*

### Feature Stores & Data Management

- [Feast](https://feast.dev/) — Open source feature store, online/offline stores, point-in-time joins. *Phổ biến trong MLOps.*
- [Tecton](https://www.tecton.ai/) — Feature platform (cloud), free tier available.
- [DVC](https://dvc.org/) — Data versioning (xem Training & Distributed Computing).
- [Quix](https://quix.io/) — Streaming feature store for real-time ML, Kafka-based.

### Vector Databases

- [Qdrant](https://qdrant.tech/) — Vector similarity search engine, Rust, production-ready, self-hosted hoặc cloud. *Phù hợp cho RAG và semantic search.*
- [Weaviate](https://weaviate.io/) — Vector database với built-in ML models, hybrid search,GraphQL API.
- [Milvus](https://milvus.io/) — Open source vector database, high scalability, Zilliz Cloud managed option.
- [Chroma](https://trychroma.com/) — Vector database đơn giản cho LLM apps, embedding storage. *Perfect cho prototyping.*
- [pgvector](https://github.com/pgvector/pgvector) — Vector similarity search trong PostgreSQL, dùng chung DB với app data.

---

## Digital Public Infrastructure

Hạ tầng số công cộng mã nguồn mở được triển khai thành công ở nhiều quốc gia — có thể tham khảo cho Việt Nam.

- [DHIS2](https://dhis2.org/) — Health Information System được dùng bởi 80+ quốc gia (WHO recommended), quản lý dữ liệu y tế, vaccination, disease surveillance. *Có thể áp dụng cho nông nghiệp, thú y.*
- [MOSIP](https://mosip.io/) — Modular Open Source Identity Platform, biometric ID system, được dùng bởi India Aadhaar-like systems.
- [OpenCRVS](https://opencrvs.org/) — Civil registration system (birth/death/marriage), open source, deploy-ready.
- [Mojaloop](https://mojaloop.io/) — Open source payment platform cho financial inclusion, real-time payments, được dùng ở Philippines, Tanzania.
- [OpenG2P](https://openg2p.org/) — Government-to-Person (G2P) payment and social protection platform.
- [X-Road](https://x-road.global/) — National data exchange layer của Estonia, được 30+ quốc gia adopt (Finland, Iceland, Japan, etc.). *Reference architecture cho e-government integration.*
- [OpenEDX](https://open.edx.org/) — Learning Management System (LMS), từ edX/MIT/Harvard. Dùng bởi nhiều trường đại học.
- [Moodle](https://moodle.org/) — LMS phổ biến nhất thế giới, free, self-hosted, 400M users.
- [OpenMRS](https://openmrs.org/) — Medical record system cho low-resource settings, được dùng ở nhiều nước đang phát triển.
- [CommCare](https://dimagi.com/commcare/) — Mobile data collection cho field workers (health, agriculture), offline-capable.

---

## Free APIs cho Sản phẩm

API miễn phí có thể tích hợp trực tiếp vào sản phẩm startup hoặc enterprise.

### Communication & Notifications

- [Resend](https://resend.com/) — Email API, free tier: 3,000 emails/tháng, React Email templates.
- [Mailgun](https://www.mailgun.com/) — Transactional email API, free tier: 5,000 emails/tháng.
- [Brevo (Sendinblue)](https://www.brevo.com/) — Email, SMS, marketing automation, free tier: 300 emails/ngày.
- [Termii](https://termii.com/) — SMS API cho châu Phi, bao gồm Việt Nam, pricing rẻ.
- [Vonage (Nexmo)](https://www.vonage.com/) — SMS, Voice, Verify API, free credits cho developers.
- [Twilio](https://www.twilio.com/) — SMS, Voice, WhatsApp API, $15 credit free.
- [Fonnte](https://fonnte.com/) — SMS gateway Indonesia, có coverage Đông Nam Á.
- [OneSignal](https://onesignal.com/) — Push notifications, email, SMS, free tier: unlimited web push.

### Authentication & Security

- [Auth0](https://auth0.com/) — Identity platform, free tier: 7,000 active users, social login, MFA.
- [Supabase Auth](https://supabase.com/) — Auth miễn phí trong Supabase, email/password, OAuth, magic links.
- [Clerk](https://clerk.com/) — User authentication cho React/Next.js, free tier: 10,000 monthly active users.
- [Keycloak](https://www.keycloak.org/) — Open source identity và access management, SSO, OAuth2, LDAP.
- [Ory](https://www.ory.sh/) — Open source identity (Ory Kratos), permissions (Ory Keto), sessions.
- [Zitadel](https://zitadel.com/) — Open source identity management, Go-based, Cloud-ready.

### Payments

- [Stripe](https://stripe.com/) — Payment processing, free tier development, 2.9% + 30¢ per transaction.
- [PayPal Developer](https://developer.paypal.com/) — PayPal APIs, sandbox miễn phí.
- [Coinbase Commerce](https://commerce.coinbase.com/) — Crypto payments, miễn phí, 100+ cryptocurrencies.
- [Paymaya](https://www.paymaya.com/) — Philippines payment gateway, có cross-border option.

### Search & NLP

- [Algolia](https://www.algolia.com/) — Search-as-a-Service, free tier: 10,000 search units/tháng.
- [Typesense](https://typesense.org/) — Open source search engine, typo-tolerant, faceted search, self-hosted hoặc Cloud.
- [Meilisearch](https://www.meilisearch.com/) — Open source search engine, typo-tolerant, easy setup.
- [OpenAI API](https://platform.openai.com/) — GPT-4, GPT-4o, embeddings, Whisper. Free $5 credit, pay-as-you-go.
- [Anthropic API](https://www.anthropic.com/) — Claude models, $5 free credits.
- [Groq](https://console.groq.com/) — Fast LLM inference, free tier: 14,000 tokens/phút.
- [Cohere](https://cohere.com/) — Embeddings, Command models, Rerank. Free tier: trial credits.

### Storage & Media

- [Cloudflare R2](https://www.cloudflare.com/developer-platform/r2/) — Object storage, egress-free (không tính phí download). 10GB/month free.
- [Supabase Storage](https://supabase.com/storage) — File storage, 1GB free, image resize.
- [Uploadcare](https://uploadcare.com/) — File uploads, transformations, CDN, free tier.
- [Imgix](https://www.imgix.com/) — Image processing, CDN, free tier: 25GB bandwidth.
- [Cloudflare Images](https://www.cloudflare.com/developer-platform/cloudflare-images/) — Image storage và delivery, 100k transformations/tháng free.
- [Gumlet](https://www.gumlet.com/) — Video và image optimization, free tier: 25k minutes/month.

### Geocoding & Maps

- [Nominatim (OpenStreetMap)](https://nominatim.org/) — Free geocoding, reverse geocoding từ OSM data.
- [Photon](https://photon.komoot.io/) — Free geocoding engine, based on OSM.
- [MapTiler](https://www.maptiler.com/) — Maps SDK, free tier: 100k tile requests/tháng.
- [Mapbox](https://www.mapbox.com/) — (xem Bản đồ & Địa lý ở trên).

---

## Dự án mã nguồn mở Việt Nam

Những dự án mã nguồn mở do người Việt Nam phát triển hoặc liên quan đến Việt Nam.

### Enterprise & Business Software

- [Viet-ERP](https://vietpartner.com.vn/) — Full enterprise ERP system tích hợp sẵn compliance Việt Nam (hóa đơn điện tử, chứng từ kế toán, thuế, BHXH). Mã nguồn mở có giấy phép thương mại. *Hệ thống ERP hoàn chỉnh nhất cho doanh nghiệp Việt Nam.*
- [mERP](https://github.com/anhit01/mERP) — Open source ERP nhẹ cho SMEs Việt Nam.
- [VietBank](https://github.com/) — Các dự án fintech mã nguồn mở liên quan đến banking Việt Nam (search GitHub với "vietbank", "vietqr").
- [HRM.vn](https://github.com/) — Open source HRM/HCM systems cho doanh nghiệp VN.

### NLP & Vietnamese Language

- [underthesea](https://github.com/undertheseanlp/underthesea) — Thư viện NLP tiếng Việt, word segmentation, POS tagging, NER, text classification. *Dự án NLP tiếng Việt phổ biến nhất.*
- [underthesea Chatbot](https://github.com/undertheseanlp/chatbot) — Framework chatbot tiếng Việt.
- [vi NLP](https://github.com/VinAIResearch/PhoNER) — Vietnamese NLP resources từ VinAI Research (PhoBERT, PhoNER-CoNLL).
- [VinAI BPE](https://github.com/VinAIResearch/BPE-JAvi) — Byte Pair Encoding cho tiếng Việt.
- [phobert](https://github.com/VinAIResearch/PhoBERT) — Pre-trained BERT cho tiếng Việt, fine-tuned for NER, POS, text classification.
- [vi spaCy](https://github.com/trungtv/vi_spacy) — spaCy models cho tiếng Việt.
- [vncorenlp](https://github.com/vncorenlp/VnCoreNLP) — Core NLP pipeline cho tiếng Việt (word segmentation, POS tagging, NER, dependency parsing).
- [vi-go-emotion](https://github.com/) — Emotion classification cho tiếng Việt.
- [viettel AI](https://github.com/viettel-AI/) — Các model AI/ML từ Viettel AI team.

### Awesome Lists Việt Nam

- [awesome-vietnamese](https://github.com/awesome-vietnamese) — Tổ chức GitHub tổng hợp các awesome lists liên quan đến Việt Nam.
- [awesome-vietnamese-news](https://github.com/awesome-vietnamese/awesome-vietnamese-news) — Nguồn tin tức tiếng Việt.
- [awesome-vietnamese-datasets](https://github.com/awesome-vietnamese/awesome-vietnamese-datasets) — Dữ liệu mở liên quan đến Việt Nam.
- [Viet-Cybersec](https://github.com/ngtri88/viet-cybersec) — Tài liệu an ninh mạng Việt Nam.
- [vn-stock](https://github.com/phamdinh Khanh/vnquant) — Công cụ lấy dữ liệu chứng khoán Việt Nam (VN30, HOSE, HNX).

### Development Tools từ Việt Nam

- [VNTechies](https://github.com/vntechies) — Tổng hợp công cụ và tài nguyên dev Việt Nam.
- [Vietnam Dev Weekly](https://vietnamdev weekly.com/) — Bản tin tuần về công nghệ Việt Nam.
- [Soi-Certificate](https://github.com/soifou/soi-certificate) — Tra cứu chứng chỉ SSL, domain Việt Nam.
- [vn-tlds](https://github.com/quangminh1173/vn-tlds) — Danh sách TLDs .vn.

### AI/ML Projects từ Việt Nam

- [VinAI Research](https://github.com/VinAIResearch) — AI research lab của VinBigdata, có PhoBERT, BLUEE, BPE-JAvi.
- [FPT AI](https://github.com/fpt-aio/) — Các sản phẩm và tools AI từ FPT.
- [Viettel AI](https://github.com/viettel-AI/) — Model và dataset từ Viettel.
- [MMLab VN](https://github.com/lamdainl) — Computer vision research từ các lab Việt Nam.
- [Zalo AI](https://github.com/zinggai/) — Các dự án AI từ Zalo/VCorp.

---

## NLP cho Tiếng Việt

Tài nguyên xử lý ngôn ngữ tự nhiên cho tiếng Việt.

### Models & Pre-trained

- [PhoBERT](https://github.com/VinAIResearch/PhoBERT) — RoBERTa pre-trained cho tiếng Việt, base và large variants. Fine-tuned for NER, POS tagging, text classification.
- [viBERT](https://github.com/VinAIResearch/BPE-JAvi) — BERT-based model với BPE tokenization.
- [mBERT (Vietnamese)](https://huggingface.co/bert-base-multilingual-cased) — Multilingual BERT có support tiếng Việt.
- [XLM-RoBERTa](https://huggingface.co/xlm-roberta-base) — Cross-lingual model tốt hơn mBERT, xử lý 100 languages.
- [BARTpho](https://github.com/VinAIResearch/BARTpho) — BART pre-trained model cho tiếng Việt (sequence-to-sequence tasks).
- [ViDeBERTa](https://github.com/VinAIResearch/ViDeBERTa) — DeBERTa-v3 pre-trained cho tiếng Việt, state-of-the-art performance.
- [vietnamese-embedding](https://github.com/namtpham/vietnamese-embedding) — Word embeddings cho tiếng Việt (Word2Vec, FastText).
- [fastText Vietnamese](https://fasttext.cc/docs/en/crawl-vectors.html) — Pre-trained fastText vectors for Vietnamese (2GB, 2M words).

### Tokenization & Libraries

- [underthesea](https://github.com/undertheseanlp/underthesea) — (xem Dự án mã nguồn mở Việt Nam)
- [VnCoreNLP](https://github.com/vncorenlp/VnCoreNLP) — (xem Dự án mã nguồn mở Việt Nam)
- [pyvi](https://github.com/trungtv/pyvi) — Python Vietnamese NLP toolkit, word segmentation, POS tagging.
- [vi-spacy](https://github.com/trungtv/vi_spacy) — spaCy Vietnamese language model.
- [visenna](https://github.com/namphuonn/visenna) — Vietnamese sentence segmentation và tokenization.
- [vietnamese-word-segmentation](https://github.com/duyvuleo/vietnamese-word-segmentation) — Various Vietnamese word segmentation algorithms.

### Datasets & Benchmarks

- [UIT-VSFC](https://github.com/sonlam198165/UIT-VSFC) — Vietnamese Student Feedback Corpus (sentiment analysis).
- [UIT-VSMFC](https://github.com/sonlam198165/UIT-VSMFC) — Vietnamese Student Feedback Mining Corpus.
- [Viettel-Sentiment](https://github.com/viettel-AI/sentiment_analysis_data) — Vietnamese sentiment analysis dataset.
- [Vietnamese Text-to-Speech](https://github.com/datnguyen2001/VietnameseTTS) — TTS dataset và models.
- [Vietnamese Speech Recognition](https://github.com/) — Các dataset ASR tiếng Việt (search "Vietnamese ASR dataset").
- [VLSP](https://vlsp.org.vn/) — Vietnamese Language and Speech Processing workshop, có datasets cho NER, POS, dependency parsing.

---

## Công cụ Developer

Công cụ hàng ngày giúp tăng năng suất lập trình.

### API Testing & Development

- [Hoppscotch](https://hoppscotch.io/) — API development ecosystem, open source, alternative cho Postman. Chạy trên trình duyệt (hoppscotch.io) hoặc self-hosted. *Nhẹ, nhanh, miễn phí.*
- [HTTPie](https://httpie.io/) — CLI HTTP client thân thiện, `http GET api.example.com`. Thay thế curl.
- [Insomnia](https://insomnia.rest/) — API client, open source, design-first API development.
- [Bruno](https://www.usebruno.com/) — API client mã nguồn mở, lưu collections trong git-friendly format (BRU files).
- [Thunder Client](https://www.thunderclient.com/) — API client như extension VS Code.
- [Postman](https://www.postman.com/) — API platform, free tier cho individuals và small teams.
- [SoapUI](https://www.soapui.org/) — API testing cho SOAP và REST, open source version available.
- [Schemathesis](https://schemathesis.io/) — Property-based testing cho API schemas (OpenAPI, AsyncAPI).

### API Management

- [Fusio](https://fusio-project.org/) — Open source API management platform, tạo APIs từ backend code, rate limiting, OAuth.
- [Tyk](https://tyk.io/) — Open source API gateway và management platform, dashboard, analytics.
- [Kong](https://konghq.com/) — Cloud-native API gateway, free tier (Kong Gateway OSS).
- [APISIX](https://apisix.apache.org/) — Apache API gateway, high performance, plugin-based.
- [Gravitee](https://www.gravitee.io/) — Open source API Platform, management, developer portal.

### Code Quality & CI/CD

- [SonarQube](https://www.sonarqube.org/) — Code quality và security, free community edition.
- [CodeClimate](https://codeclimate.com/) — Code quality analysis, free cho open source.
- [Snyk](https://snyk.io/) — Dependency vulnerability scanning, free tier.
- [Dependabot](https://github.com/dependabot) — Auto dependency updates, tích hợp GitHub.
- [Renovate](https://www.renovatebot.com/) — Auto dependency updates, self-hosted option.
- [Danger](https://danger.systems/) — Automate code review, enforce conventions.
- [GitHub Actions](https://github.com/features/actions) — CI/CD miễn phí cho public repos, 2000 phút/tháng cho private repos.
- [GitLab CI](https://docs.gitlab.com/ee/ci/) — CI/CD tích hợp trong GitLab, unlimited CI minutes cho public repos.
- [Woodpecker CI](https://woodpecker-ci.org/) — Self-hosted CI, fork of Drone, lightweight.
- [Drone CI](https://www.drone.io/) — Container-based CI, self-hosted.

### Container & Orchestration

- [Docker](https://docker.com/) — Container platform, miễn phí cho individuals và small businesses.
- [Podman](https://podman.io/) — Daemonless container engine, rootless containers, Docker-compatible.
- [Portainer](https://www.portainer.io/) — Docker container management GUI, miễn phí cho single node.
- [Yacht](https://github.com/SelfhostedPRO/yacht) — Docker container management với giao diện web, template-based.
- [Rancher](https://www.rancher.com/) — Multi-cluster Kubernetes management platform, free tier.
- [K3s](https://k3s.io/) — Lightweight Kubernetes, production-grade, dễ cài đặt (less than 512MB RAM).
- [Minikube](https://minikube.sigs.k8s.io/) — Single-node Kubernetes cluster cho local development.
- [K0s](https://k0sproject.io/) — Zero dependency Kubernetes, single binary.

### AI-Powered Development

- [Jentic](https://github.com/jentic-ai/jentic) — Framework mới (2025) cho xây dựng API execution layer cho AI agents. Quản lý prompts, tools, retries, context.
- [Cursor](https://cursor.sh/) — AI-first code editor (VS Code fork), miễn phí tier.
- [GitHub Copilot](https://github.com/features/copilot) — AI pair programmer, $10/tháng hoặc miễn phí cho students.
- [Cody](https://sourcegraph.com/cody) — AI coding assistant từ Sourcegraph, miễn phí.
- [Continue](https://continue.dev/) — Open source AI code assistant, works with any LLM, self-hosted.
- [Devin](https://devin.ai/) — AI software engineer từ Cognition, subscription-based.

### Documentation

- [Docusaurus](https://docusaurus.io/) — Documentation framework từ Meta, React-based, MDX support.
- [VitePress](https://vitepress.dev/) — Static site generator cho documentation, Vue-based, fast.
- [MkDocs](https://www.mkdocs.org/) — Documentation generator từ Markdown, Material for MkDocs theme.
- [Read the Docs](https://readthedocs.org/) — Documentation hosting, miễn phí cho open source.
- [GitBook](https://www.gitbook.com/) — Modern documentation platform, free tier cho open source.
- [Mintlify](https://mintlify.com/) — Documentation với AI features, beautiful default theme.

### Design & Prototyping

- [Figma](https://figma.com/) — Collaborative design tool, free tier: 3 projects, unlimited viewers.
- [Penpot](https://penpot.app/) — Open source design tool, web-based, Figma alternative.
- [Excalidraw](https://excalidraw.com/) — Virtual whiteboard cho sketches, free, open source.
- [Pencil Project](https://pencil.evolus.vn/) — Diagram/GUI prototyping tool, open source.
- [Draw.io (diagrams.net)](https://www.diagrams.net/) — Diagram editor miễn phí, web và desktop.
- [Canva](https://www.canva.com/) — Design platform, free tier: many templates và assets.
- [Unsplash](https://unsplash.com/) — Free high-resolution photos cho design và landing pages.

---

## Kiến thức & Học tập

Sách, khóa học, và tài liệu chất lượng cao.

### Sách kỹ thuật miễn phí

- [The Pragmatic Programmer](https://pragprog.com/titles/tpp20/) — 20th Anniversary Edition, available as ebook.
- [Designing Data-Intensive Applications](https://dataintensive.net/) — Sách kinh điển về distributed systems, ebook miễn phí.
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) — Operating systems textbook, miễn phí online.
- [Computer Systems: A Programmer's Perspective](http://csapp.cs.cmu.edu/) — Sách systems programming, website có resources.
- [Deep Learning](https://www.deeplearningbook.org/) — Cuốn sách Deep Learning từ Goodfellow, Bengio, Courville, miễn phí online.
- [Dive into Systems](https://diveint systems.sydney.edu.au/) — Introduction to Computer Systems, Networks, OS.

### Nền tảng học tập

- [Coursera](https://www.coursera.org/) — Khóa học từ đại học hàng đầu, audit miễn phí (không có certificate).
- [edX](https://www.edx.org/) — Tương tự Coursera, có chứng chỉ verified miễn phí cho audit.
- [MIT OpenCourseWare](https://ocw.mit.edu/) — Toàn bộ khóa học MIT, miễn phí hoàn toàn.
- [Stanford Online](https://online.stanford.edu/) — Khóa học từ Stanford, many free.
- [FreeCodeCamp](https://www.freecodecamp.org/) — Full curriculum web development, miễn phí, có certifications.
- [The Odin Project](https://www.theodinproject.com/) — Full-stack curriculum, open source.
- [CS50](https://cs50.harvard.edu/) — Khóa CS nổi tiếng nhất từ Harvard, miễn phí.
- [Khan Academy](https://www.khanacademy.org/) — Toàn bộ nội dung miễn phí, từ K-12 đến university level.
- [Codecademy](https://www.codecademy.com/) — Interactive coding lessons, free tier available.

### Việt Nam-specific

- [Hanoi Aptech](https://aptech.fpt.edu.vn/) — FPT Aptech, khóa học CNTT.
- [MindX Technology Academy](https://mindx.edu.vn/) — Coding bootcamp Việt Nam.
- [Techmaster Vietnam](https://techmaster.vn/) — Khóa học ngắn hạn về lập trình.
- [Codelearn.io](https://codelearn.io/) — Học lập trình tương tác, có chứng chỉ.
- [VnExpert](https://vnexpert.net/) — Nền tảng học tập CNTT Việt Nam.
- [Edumall](https://edumall.vn/) — Marketplace khóa học trực tuyến tại Việt Nam.
- [Kyna English](https://kynaenglish.vn/) — Học tiếng Anh cho lập trình viên.

### Podcasts & Newsletters

- [Chasing Product](https://chasingproduct.com/) — Podcast về product development.
- [Software Engineering Daily](https://softwareengineeringdaily.com/) — Daily interviews về software engineering.
- [The Vergecast](https://www.theverge.com/the-vergecast) — Tech news podcast.
- [Tech News Vietnamese](https://khoinguonsangtao.vn/) — Bản tin công nghệ tiếng Việt.
- [Vietnam Tech Newsletter](https:///) — (Tìm kiếm trên Substack, nhiều newsletter tiếng Việt về tech).

### Tiếng Anh cho Developers

- [English for Developers](https://github.com/awesome-vietnamese/awesome-vietnamese-datasets) — Dataset cho tiếng Anh ngành CNTT.
- [YouGlish](https://youglish.com/) — Tìm cách phát âm từ YouTube videos.
- [Grammarly](https://grammarly.com/) — Grammar checker, free tier available.
- [DeepL Write](https://www.deepl.com/write) — AI writing assistant, better than Grammarly cho formal writing.
- [Google Developer Documentation Style Guide](https://developers.google.com/style) — Hướng dẫn viết tài liệu kỹ thuật.

---

## Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork this repository
2. Create a new branch (`git checkout -b add-new-resource`)
3. Add your resource in the appropriate section
4. Follow the existing format: `- [Name](URL) — Description in Vietnamese`
5. Commit your changes (`git commit -m 'Add [Resource Name]'`)
6. Push to the branch (`git push origin add-new-resource`)
7. Open a Pull Request

**Guidelines / Tiêu chí:**
- Chỉ thêm tài nguyên **miễn phí** hoặc có free tier
- Ưu tiên mã nguồn mở
- Giữ mô tả ngắn gọn, rõ ràng
- Giữ code, URLs, và technical terms bằng tiếng Anh
- Mô tả bằng tiếng Việt
- Sắp xếp theo bảng chữ cái trong mỗi section

---

## License

[![License: CC0-1.0](https://licensebuttons.net/l/zero/1.0/80x15.png)](http://creativecommons.org/publicdomain/zero/1.0/)

Toàn bộ nội dung trong danh sách này được public domain. Sử dụng tự do cho bất kỳ mục đích nào.
