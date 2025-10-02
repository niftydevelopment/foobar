# Tasks: RAG-baserad Studieplan Applikation

## Relevant Files

### Project Structure
- `Makefile` - Build and deployment automation
- `requirements.txt` - Python dependencies for all services
- `.env.example` - Environment variables template
- `.gitignore` - Git ignore patterns
- `README.md` - Project overview and setup instructions

### User Management Service
- `services/user-management/main.py` - Service entry point
- `services/user-management/app.py` - FastAPI application
- `services/user-management/models/user.py` - User data models
- `services/user-management/models/user.py` - User data models
- `services/user-management/services/auth_service.py` - Authentication logic
- `services/user-management/services/email_service.py` - Email notifications
- `services/user-management/api/auth.py` - Authentication endpoints
- `services/user-management/api/users.py` - User management endpoints
- `services/user-management/database/migrations/` - Database migrations
- `services/user-management/database/models.py` - SQLAlchemy models
- `services/user-management/config/settings.py` - Configuration management
- `services/user-management/tests/test_auth.py` - Authentication tests
- `services/user-management/tests/test_users.py` - User management tests
- `services/user-management/tests/test_integration.py` - Integration tests
- `services/user-management/README.md` - Service documentation
- `services/user-management/Dockerfile` - Container configuration
- `deployment/user-management/deployment.yaml` - Kubernetes deployment
- `deployment/user-management/service.yaml` - Kubernetes service
- `deployment/user-management/configmap.yaml` - Configuration

### File Analysis Service
- `services/file-analysis/main.py` - Service entry point
- `services/file-analysis/app.py` - FastAPI application
- `services/file-analysis/models/file.py` - File data models
- `services/file-analysis/services/file_processor.py` - File processing logic
- `services/file-analysis/services/ocr_service.py` - OCR for image files
- `services/file-analysis/services/pdf_parser.py` - PDF text extraction
- `services/file-analysis/services/content_analyzer.py` - Content analysis
- `services/file-analysis/api/files.py` - File upload/analysis endpoints
- `services/file-analysis/storage/file_storage.py` - File storage management
- `services/file-analysis/config/settings.py` - Configuration management
- `services/file-analysis/tests/test_file_processor.py` - File processing tests
- `services/file-analysis/tests/test_content_analyzer.py` - Content analysis tests
- `services/file-analysis/tests/test_integration.py` - Integration tests
- `services/file-analysis/README.md` - Service documentation
- `services/file-analysis/Dockerfile` - Container configuration
- `deployment/file-analysis/deployment.yaml` - Kubernetes deployment
- `deployment/file-analysis/service.yaml` - Kubernetes service

### RAG Service
- `services/rag/main.py` - Service entry point
- `services/rag/app.py` - FastAPI application
- `services/rag/models/study_plan.py` - Study plan data models
- `services/rag/services/langchain_service.py` - LangChain integration
- `services/rag/services/vector_service.py` - Vector database operations
- `services/rag/services/llm_service.py` - LLM API integration
- `services/rag/services/study_plan_generator.py` - Study plan generation
- `services/rag/chains/retrieval_chain.py` - LangChain retrieval chains
- `services/rag/chains/generation_chain.py` - LangChain generation chains
- `services/rag/prompts/study_plan_prompts.py` - Prompt templates
- `services/rag/api/study_plans.py` - Study plan endpoints
- `services/rag/config/settings.py` - Configuration management
- `services/rag/tests/test_langchain_service.py` - LangChain tests
- `services/rag/tests/test_study_plan_generator.py` - Generation tests
- `services/rag/tests/test_integration.py` - Integration tests
- `services/rag/README.md` - Service documentation
- `services/rag/Dockerfile` - Container configuration
- `deployment/rag/deployment.yaml` - Kubernetes deployment
- `deployment/rag/service.yaml` - Kubernetes service

### Configuration Service
- `services/configuration/main.py` - Service entry point
- `services/configuration/app.py` - FastAPI application
- `services/configuration/models/config.py` - Configuration data models
- `services/configuration/services/config_service.py` - Configuration logic
- `services/configuration/services/hot_reload_service.py` - Hot reload functionality
- `services/configuration/services/validation_service.py` - Config validation
- `services/configuration/api/config.py` - Configuration endpoints
- `services/configuration/storage/config_storage.py` - Configuration storage
- `services/configuration/config/settings.py` - Configuration management
- `services/configuration/tests/test_config_service.py` - Configuration tests
- `services/configuration/tests/test_hot_reload.py` - Hot reload tests
- `services/configuration/tests/test_integration.py` - Integration tests
- `services/configuration/README.md` - Service documentation
- `services/configuration/Dockerfile` - Container configuration
- `deployment/configuration/deployment.yaml` - Kubernetes deployment
- `deployment/configuration/service.yaml` - Kubernetes service

### ETL Pipeline Service
- `services/etl-pipeline/main.py` - Service entry point
- `services/etl-pipeline/app.py` - FastAPI application
- `services/etl-pipeline/models/data_source.py` - Data source models
- `services/etl-pipeline/services/skolverket_service.py` - Skolverket API integration
- `services/etl-pipeline/services/vector_ingestion.py` - Vector database ingestion
- `services/etl-pipeline/services/scheduler.py` - ETL scheduling
- `services/etl-pipeline/extractors/skolverket_extractor.py` - Data extraction
- `services/etl-pipeline/transformers/curriculum_transformer.py` - Data transformation
- `services/etl-pipeline/loaders/vector_loader.py` - Vector database loading
- `services/etl-pipeline/api/pipeline.py` - ETL endpoints
- `services/etl-pipeline/config/settings.py` - Configuration management
- `services/etl-pipeline/tests/test_extractors.py` - Extraction tests
- `services/etl-pipeline/tests/test_transformers.py` - Transformation tests
- `services/etl-pipeline/tests/test_integration.py` - Integration tests
- `services/etl-pipeline/README.md` - Service documentation
- `services/etl-pipeline/Dockerfile` - Container configuration
- `deployment/etl-pipeline/deployment.yaml` - Kubernetes deployment
- `deployment/etl-pipeline/service.yaml` - Kubernetes service

### Frontend Application
- `frontend/package.json` - Node.js dependencies
- `frontend/src/App.tsx` - Main React application
- `frontend/src/components/FileUpload.tsx` - File upload component
- `frontend/src/components/StudyPlanDisplay.tsx` - Study plan display
- `frontend/src/components/UserAuth.tsx` - Authentication component
- `frontend/src/services/api.ts` - API client
- `frontend/src/services/auth.ts` - Authentication service
- `frontend/src/store/authSlice.ts` - Redux auth state
- `frontend/src/store/studyPlanSlice.ts` - Redux study plan state
- `frontend/src/types/index.ts` - TypeScript type definitions
- `frontend/src/utils/constants.ts` - Application constants
- `frontend/src/styles/theme.ts` - Material-UI theme
- `frontend/src/styles/global.css` - Global styles
- `frontend/tests/components/FileUpload.test.tsx` - File upload tests
- `frontend/tests/components/StudyPlanDisplay.test.tsx` - Study plan tests
- `frontend/tests/services/api.test.ts` - API service tests
- `frontend/Dockerfile` - Container configuration
- `deployment/frontend/deployment.yaml` - Kubernetes deployment
- `deployment/frontend/service.yaml` - Kubernetes service

### API Gateway
- `services/api-gateway/main.py` - Service entry point
- `services/api-gateway/app.py` - FastAPI application
- `services/api-gateway/middleware/auth_middleware.py` - Authentication middleware
- `services/api-gateway/middleware/cors_middleware.py` - CORS middleware
- `services/api-gateway/middleware/rate_limit_middleware.py` - Rate limiting
- `services/api-gateway/routes/user_routes.py` - User service routing
- `services/api-gateway/routes/file_routes.py` - File service routing
- `services/api-gateway/routes/study_plan_routes.py` - Study plan routing
- `services/api-gateway/routes/config_routes.py` - Configuration routing
- `services/api-gateway/services/service_discovery.py` - Service discovery
- `services/api-gateway/services/load_balancer.py` - Load balancing
- `services/api-gateway/config/settings.py` - Configuration management
- `services/api-gateway/tests/test_middleware.py` - Middleware tests
- `services/api-gateway/tests/test_routing.py` - Routing tests
- `services/api-gateway/tests/test_integration.py` - Integration tests
- `services/api-gateway/README.md` - Service documentation
- `services/api-gateway/Dockerfile` - Container configuration
- `deployment/api-gateway/deployment.yaml` - Kubernetes deployment
- `deployment/api-gateway/service.yaml` - Kubernetes service

### Infrastructure
- `infrastructure/postgres/init.sql` - Database initialization
- `infrastructure/redis/redis.conf` - Redis configuration
- `infrastructure/chromadb/` - ChromaDB configuration
- `infrastructure/monitoring/prometheus.yml` - Prometheus configuration
- `infrastructure/monitoring/grafana/dashboards/` - Grafana dashboards
- `infrastructure/logging/elasticsearch.yml` - Elasticsearch configuration
- `infrastructure/logging/logstash.conf` - Logstash configuration
- `deployment/namespace.yaml` - Kubernetes namespace
- `deployment/ingress.yaml` - Ingress configuration
- `deployment/configmap.yaml` - Global configuration
- `deployment/secrets.yaml` - Secrets template

### CI/CD
- `.github/workflows/ci.yml` - Continuous integration
- `.github/workflows/cd.yml` - Continuous deployment
- `scripts/build.sh` - Build script
- `scripts/deploy.sh` - Deployment script
- `scripts/test.sh` - Test script

## Tasks

- [ ] 1.0 Setup grundläggande projektstruktur och infrastruktur
  - [ ] 1.1 Skapa projektmappar och grundläggande struktur
  - [ ] 1.2 Setup lokalt Kubernetes kluster för utveckling
  - [ ] 1.3 Konfigurera PostgreSQL databas
  - [ ] 1.4 Setup Redis för caching och message queue
  - [ ] 1.5 Konfigurera ChromaDB för vector storage
  - [ ] 1.6 Skapa grundläggande CI/CD pipeline
  - [ ] 1.7 Setup miljövariabler och konfiguration

- [ ] 2.0 Implementera User Management Service
  - [ ] 2.1 Skapa FastAPI applikation med grundläggande struktur
  - [ ] 2.2 Implementera User datamodell och SQLAlchemy integration
  - [ ] 2.3 Skapa JWT-baserad autentisering
  - [ ] 2.4 Implementera användarregistrering med e-postverifiering
  - [ ] 2.5 Skapa login/logout funktionalitet
  - [ ] 2.6 Implementera användarprofilhantering
  - [ ] 2.7 Skapa database migrations
  - [ ] 2.8 Implementera GDPR-kompatibel datahantering
  - [ ] 2.9 Skapa enhetstester och integrationstester
  - [ ] 2.10 Skapa README och Dockerfile

- [ ] 3.0 Implementera File Analysis Service
  - [ ] 3.1 Skapa FastAPI applikation för filbearbetning
  - [ ] 3.2 Implementera filuppladdning med drag-and-drop stöd
  - [ ] 3.3 Skapa PDF text extraktion
  - [ ] 3.4 Implementera OCR för bildfiler (JPG, PNG)
  - [ ] 3.5 Skapa innehållsanalys för ämne och svårighetsgrad
  - [ ] 3.6 Implementera filvalidering och säkerhetsscanning
  - [ ] 3.7 Skapa fil-lagring med MinIO integration
  - [ ] 3.8 Implementera asynkron filbearbetning
  - [ ] 3.9 Skapa enhetstester och integrationstester
  - [ ] 3.10 Skapa README och Dockerfile

- [ ] 4.0 Implementera RAG Service med LangChain integration
  - [ ] 4.1 Skapa FastAPI applikation för RAG-funktionalitet
  - [ ] 4.2 Implementera LangChain integration med OpenAI/Anthropic
  - [ ] 4.3 Skapa vector database integration med ChromaDB
  - [ ] 4.4 Implementera embedding generation för läroplaner
  - [ ] 4.5 Skapa retrieval chains för relevant kunskapsinhämtning
  - [ ] 4.6 Implementera studieplan-generering med LLM
  - [ ] 4.7 Skapa prompt templates för olika ämnen och årskurser
  - [ ] 4.8 Implementera kontextuell sökning i vector database
  - [ ] 4.9 Skapa fallback-mekanismer för LLM-fel
  - [ ] 4.10 Implementera caching för förbättrad prestanda
  - [ ] 4.11 Skapa enhetstester och integrationstester
  - [ ] 4.12 Skapa README och Dockerfile

- [ ] 5.0 Implementera Configuration Service
  - [ ] 5.1 Skapa FastAPI applikation för konfigurationshantering
  - [ ] 5.2 Implementera regelbaserad konfiguration med JSON/YAML
  - [ ] 5.3 Skapa hot-reload funktionalitet utan systemomstart
  - [ ] 5.4 Implementera konfigurationsvalidering
  - [ ] 5.5 Skapa versionering av konfigurationsregler
  - [ ] 5.6 Implementera konfigurationsdistribution till andra services
  - [ ] 5.7 Skapa backup och återställning av konfigurationer
  - [ ] 5.8 Implementera konfigurationsaudit trail
  - [ ] 5.9 Skapa enhetstester och integrationstester
  - [ ] 5.10 Skapa README och Dockerfile

- [ ] 6.0 Implementera ETL Pipeline Service
  - [ ] 6.1 Skapa FastAPI applikation för ETL-processer
  - [ ] 6.2 Implementera Skolverket API integration
  - [ ] 6.3 Skapa data extraction från externa källor
  - [ ] 6.4 Implementera data transformation för vector format
  - [ ] 6.5 Skapa batch loading till vector database
  - [ ] 6.6 Implementera schemalagd ETL med Cron
  - [ ] 6.7 Skapa felhantering och retry-mekanismer
  - [ ] 6.8 Implementera data kvalitetsvalidering
  - [ ] 6.9 Skapa monitoring för ETL-processer
  - [ ] 6.10 Implementera incremental updates
  - [ ] 6.11 Skapa enhetstester och integrationstester
  - [ ] 6.12 Skapa README och Dockerfile

- [ ] 7.0 Implementera React Frontend
  - [ ] 7.1 Skapa React 18 applikation med TypeScript
  - [ ] 7.2 Setup Material-UI tema för barnvänlig design
  - [ ] 7.3 Implementera Redux Toolkit för state management
  - [ ] 7.4 Skapa användarautentisering komponenter
  - [ ] 7.5 Implementera drag-and-drop filuppladdning
  - [ ] 7.6 Skapa studieplan visning med färgkodning
  - [ ] 7.7 Implementera responsiv design för olika enheter
  - [ ] 7.8 Skapa progressiva indikatorer för filbearbetning
  - [ ] 7.9 Implementera felhantering och användarvänliga meddelanden
  - [ ] 7.10 Skapa API client för backend integration
  - [ ] 7.11 Implementera caching för förbättrad prestanda
  - [ ] 7.12 Skapa enhetstester och integrationstester
  - [ ] 7.13 Skapa Dockerfile för containerisering

- [ ] 8.0 Implementera API Gateway och service integration
  - [ ] 8.1 Skapa FastAPI applikation för API Gateway
  - [ ] 8.2 Implementera service discovery och routing
  - [ ] 8.3 Skapa authentication middleware
  - [ ] 8.4 Implementera CORS och rate limiting
  - [ ] 8.5 Skapa load balancing mellan service instances
  - [ ] 8.6 Implementera request/response transformation
  - [ ] 8.7 Skapa circuit breaker pattern för felhantering
  - [ ] 8.8 Implementera API versioning
  - [ ] 8.9 Skapa request logging och monitoring
  - [ ] 8.10 Implementera health checks för alla services
  - [ ] 8.11 Skapa enhetstester och integrationstester
  - [ ] 8.12 Skapa README och Dockerfile

- [ ] 9.0 Setup monitoring, logging och deployment
  - [ ] 9.1 Konfigurera Prometheus för metrics collection
  - [ ] 9.2 Setup Grafana dashboards för alla services
  - [ ] 9.3 Implementera ELK stack för centralized logging
  - [ ] 9.4 Skapa alerting rules för kritiska händelser
  - [ ] 9.5 Konfigurera Kubernetes namespace och ingress
  - [ ] 9.6 Skapa deployment manifests för alla services
  - [ ] 9.7 Implementera secrets management
  - [ ] 9.8 Setup health checks och liveness probes
  - [ ] 9.9 Konfigurera auto-scaling policies
  - [ ] 9.10 Skapa backup strategier för databas och konfiguration
  - [ ] 9.11 Implementera security scanning i CI/CD
  - [ ] 9.12 Skapa produktionsklargöring och dokumentation

### Notes

- Alla microservices ska kunna köras lokalt utanför Kubernetes enligt användarregler
- Ingen kod ska finnas i deployment.yaml filerna - all applikationslogik i kodfoldern
- Varje microservice ska ha en README.md med beskrivning och körningsinstruktioner
- Alla services ska ha minst ett integrationstest som går att köra
- Använd `npx jest [optional/path/to/test/file]` för att köra tester
