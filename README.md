# Forhopp Enterprise Backend - Optimized Multi-Cloud Architecture

A fully scalable, enterprise-grade microservices backend for the Forhopp freelance marketplace using **AWS and GCP where each excels best**.

## 🏗️ **Optimized Multi-Cloud Strategy**

### **AWS-First for Core Services (Where AWS Excels)**
| Component                | AWS Service                              | Why AWS?                                |
| ------------------------ | ---------------------------------------- | ---------------------------------------- |
| **Frontend hosting**     | AWS Amplify + CloudFront + S3           | Best global CDN, edge computing         |
| **API Gateway**          | AWS API Gateway + Lambda@Edge           | Superior API management, edge functions |
| **Primary Database**     | AWS RDS Aurora PostgreSQL               | Best managed PostgreSQL, read replicas  |
| **NoSQL & Sessions**     | AWS DynamoDB                            | Superior NoSQL performance, auto-scaling|
| **File Storage**         | AWS S3 + CloudFront                     | Best object storage, global delivery    
| **Caching**              | AWS ElastiCache (Redis)                 | Superior Redis managed service         |
| **Search**               | AWS OpenSearch                          | Best search analytics, ML insights      |
| **Message Queue**        | AWS SQS + SNS + EventBridge             | Superior messaging, event-driven       |
| **AI/ML**                | AWS SageMaker + Comprehend + Bedrock    | Best ML platform, generative AI        |
| **Monitoring**           | AWS CloudWatch + X-Ray                  | Superior observability, tracing        |
| **Security**             | AWS IAM + KMS + Secrets Manager         | Best security, compliance              |
| **CDN & Edge**           | AWS CloudFront + Lambda@Edge            | Best edge computing, global performance|

### **GCP-First for Specialized Services (Where GCP Excels)**
| Component                | GCP Service                              | Why GCP?                                |
| ------------------------ | ---------------------------------------- | ---------------------------------------- |
| **Container Orchestration** | GKE (Google Kubernetes Engine)       | Best Kubernetes, auto-pilot mode               |
| **Real-time Analytics**     | Google BigQuery + Dataflow              | Superior data analytics, streaming          |
| **Machine Learning**        | Google Vertex AI + AutoML               | Best ML platform, AutoML capabilities |
| **AI Services**             | Google AI Platform + Vision API         | Superior AI services, pre-trained models  |
| **Global Load Balancing**   | Google Cloud Load Balancer              | Best global load balancing, health checks|
| **Network Security**     | Google Cloud Armor                      | Superior DDoS protection, WAF          |
| **Container Registry**   | Google Container Registry               | Best container registry, vulnerability scanning|
| **CI/CD Pipeline**       | Google Cloud Build + Cloud Run          | Superior CI/CD, serverless containers  |
| **Monitoring**           | Google Cloud Monitoring + Logging       | Superior monitoring, SRE practices      |
| **Security**             | Google Security Command Center          | Best security posture management        |

## 🏗️ **Optimized Infrastructure Architecture**

```
┌─────────────────────────────────────────────────────────────────┐
│                    AWS CloudFront (CDN)                         │
│                    Global Edge Delivery + Lambda@Edge           │
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                    AWS API Gateway                              │
│                    Rate Limiting + Authentication               │
└─────────────────────────────────────────────────────────────────┘
                                │
┌─────────────────────────────────────────────────────────────────┐
│                    GKE Cluster (GCP)                            │
│                    Kubernetes Orchestration                     │
└─────────────────────────────────────────────────────────────────┘
                                │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │  Auth Service   │    │  User Service   │    │AutoApply Service│
    │   (Spring Boot) │    │   (Spring Boot) │    │   (Spring Boot) │
    │   Port: 8081    │    │   Port: 8082    │    │   Port: 9001    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
            │                       │                       │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │  Job Service    │    │ Project Service │    │ Service Service │
    │   (Spring Boot) │    │   (Spring Boot) │    │   (Spring Boot) │
    │   Port: 8084    │    │   Port: 8085    │    │   Port: 8086    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
            │                       │                       │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │ Payment Service │    │ Message Service │    │ Review Service  │
    │   (Spring Boot) │    │   (Spring Boot) │    │   (Spring Boot) │
    │   Port: 8087    │    │   Port: 8088    │    │   Port: 8089    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
            │                       │                       │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │  File Service   │    │ Search Service  │    │ Notification    │
    │   (Spring Boot) │    │   (Spring Boot) │    │   (Spring Boot) │
    │   Port: 8090    │    │   Port: 8091    │    │   Port: 8092    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
            │                       │                       │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │ Analytics Svc   │    │ Recommendation  │    │ Content Service │
    │   (Python)      │    │   (Python)      │    │   (Spring Boot) │
    │   Port: 8093    │    │   Port: 8094    │    │   Port: 8095    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
            │                       │                       │
    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
    │ Real-time Svc   │    │ Email Service   │    │ SMS Service     │
    │   (Go)          │    │   (Go)          │    │   (Go)          │
    │   Port: 8096    │    │   Port: 8097    │    │   Port: 8098    │
    └─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 🗄️ **Multi-Cloud Database Architecture**

### **AWS Database Services (Primary)**
- **Aurora PostgreSQL**: Primary database with read replicas
- **DynamoDB**: Session storage, user preferences, real-time data
- **ElastiCache Redis**: High-performance caching
- **OpenSearch**: Full-text search and analytics
- **S3**: File storage with CloudFront CDN

### **GCP Database Services (Analytics)**
- **BigQuery**: Data warehouse for analytics
- **Cloud SQL**: Secondary PostgreSQL for analytics
- **Firestore**: Real-time document database
- **Cloud Storage**: Analytics data lake

## 🏗️ **Microservices Database Isolation Architecture**

### **Database-per-Service Pattern**
We implement **database isolation** for core business services to ensure proper microservices architecture:

```
┌─────────────────────────────────────────────────────────────────┐
│                    Database Isolation Strategy                  │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Shared Database │    │ Projects DB     │    │ Gigs DB         │    │ Jobs DB         │    │ Payments DB     │
│ (postgres:5432) │    │ (postgres:5433) │    │ (postgres:5434) │    │ (postgres:5435) │    │ (postgres:5436) │
│                 │    │                 │    │                 │    │                 │    │                 │
│ • users         │    │ • projects      │    │ • services      │    │ • jobs          │    │ • payments      │
│ • messages      │    │ • proposals     │    │ • orders        │    │ • applications  │    │ • transactions  │
│ • reviews       │    │ • milestones    │    │ • packages      │    │ • job_categories│    │ • invoices      │
│ • files         │    │ • deliverables  │    │ • extras        │    │ • job_skills    │    │ • subscriptions │
│ • search_data   │    │ • collaborators │    │ • requirements  │    │ • job_bookmarks │    │ • escrow        │
│ • auth_tokens   │    │ • timesheets    │    │ • revisions     │    │ • job_views     │    │ • payment_logs  │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │                       │                       │
         ▼                       ▼                       ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Shared Services │    │ Project Service │    │ Gigs Service    │    │ Job Service     │    │ Payment Service │
│                 │    │                 │    │                 │    │                 │    │                 │
│ • auth-service  │    │ • Project CRUD  │    │ • Service CRUD  │    │ • Job CRUD      │    │ • Payment Proc  │
│ • user-service  │    │ • Proposal Mgmt │    │ • Order Mgmt    │    │ • Job Search    │    │ • Stripe Integ  │
│ • message-svc   │    │ • Milestone Mgmt│    │ • Package Mgmt  │    │ • Application   │    │ • Escrow Mgmt   │
│ • review-svc    │    │ • Team Collab   │    │ • Delivery Mgmt │    │ • Job Matching  │    │ • Invoice Mgmt  │
│ • file-service  │    │ • Time Tracking │    │ • Quality Assur │    │ • Job Analytics │    │ • Subscription  │
│ • search-svc    │    │ • Progress Track│    │ • Custom Reqs   │    │ • Job Reports   │    │ • Tax Calc      │
└─────────────────┘    │ • Invoicing     │    │ • Revision Mgmt │    │ • Job Alerts    │    │ • Payout Mgmt   │
                       └─────────────────┘    │ • Analytics     │    │ • Job Archive   │    │ • Fraud Detect  │
                                              └─────────────────┘    └─────────────────┘    └─────────────────┘
```

### **Service Communication Pattern**
```
┌─────────────────┐    HTTP API Call     ┌─────────────────┐
│ Project Service │ ──────────────────▶  │ User Service    │
│                 │                      │                 │
│ Needs user info │                      │ Returns user    │
│ for client_id   │ ◀──────────────────  │ profile data    │
└─────────────────┘                      └─────────────────┘
         │                                        │
         ▼                                        ▼
┌─────────────────┐                      ┌─────────────────┐
│ forhopp_projects│                      │ forhopp (shared)│
│ Database        │                      │ Database        │
│                 │                      │                 │
│ • No user data  │                      │ • Complete user │
│ • Only references│                      │   profiles      │
│   to user IDs   │                      │ • Authentication│
└─────────────────┘                      └─────────────────┘
```

### **Dedicated Database Services**

#### **Project Service Database** (`postgres-projects`)
- **Port**: `5433` (external) → `5432` (internal)
- **Database**: `forhopp_projects`
- **Purpose**: Isolated project and proposal data
- **Tables**: `projects`, `proposals`, `milestones`, `deliverables`, `timesheets`
- **Benefits**: 
  - Independent scaling
  - Project-specific optimizations
  - Isolated schema changes
  - Dedicated performance tuning

#### **Gigs Service Database** (`postgres-gigs`)
- **Port**: `5434` (external) → `5432` (internal)
- **Database**: `forhopp_gigs`
- **Purpose**: Isolated service marketplace data
- **Tables**: `services`, `orders`, `packages`, `extras`, `requirements`
- **Benefits**:
  - Service-specific indexing
  - Independent backup schedules
  - Isolated performance monitoring
  - Dedicated connection pooling

#### **Jobs Service Database** (`postgres-jobs`)
- **Port**: `5435` (external) → `5432` (internal)
- **Database**: `forhopp_jobs`
- **Purpose**: Isolated job marketplace data
- **Tables**: `jobs`, `job_applications`, `job_categories`, `job_skills`, `job_bookmarks`
- **Benefits**:
  - Job-specific search optimizations
  - Independent job analytics
  - Isolated job matching algorithms
  - Dedicated job indexing

#### **Payments Service Database** (`postgres-payments`)
- **Port**: `5436` (external) → `5432` (internal)
- **Database**: `forhopp_payments`
- **Purpose**: Isolated payment and financial data
- **Tables**: `payments`, `transactions`, `invoices`, `subscriptions`, `escrow`
- **Benefits**:
  - Financial data isolation
  - PCI compliance focused design
  - Independent payment processing
  - Dedicated fraud detection

### **Inter-Service Communication Benefits**
1. **Data Ownership**: Each service owns its domain data
2. **Loose Coupling**: Services communicate via APIs, not direct DB access
3. **Independent Evolution**: Services can evolve schemas independently
4. **Fault Isolation**: Database issues don't cascade across services
5. **Technology Diversity**: Different services can use different database technologies
6. **Security**: Fine-grained access control per service
7. **Scalability**: Independent scaling of databases based on service load

### **Implementation Example**
```java
// Project Service - Getting user information
@Service
public class ProjectService {
    
    @Autowired
    private UserServiceClient userServiceClient;
    
    public ProjectDto getProject(UUID projectId) {
        Project project = projectRepository.findById(projectId);
        
        // Get user info from user-service via HTTP call
        UserDto client = userServiceClient.getUser(project.getClientId());
        UserDto freelancer = userServiceClient.getUser(project.getFreelancerId());
        
        return ProjectDto.builder()
            .project(project)
            .client(client)
            .freelancer(freelancer)
            .build();
    }
}
```

### **Database Connection Configuration**
```yaml
# Project Service
spring:
  datasource:
    url: jdbc:postgresql://postgres-projects:5432/forhopp_projects
    
# Gigs Service  
spring:
  datasource:
    url: jdbc:postgresql://postgres-gigs:5432/forhopp_gigs

# Jobs Service
spring:
  datasource:
    url: jdbc:postgresql://postgres-jobs:5432/forhopp_jobs

# Payments Service
spring:
  datasource:
    url: jdbc:postgresql://postgres-payments:5432/forhopp_payments
    
# Other Services (Shared Database)
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/forhopp
```

### **Deployment Commands**
```bash
# Start specific services with their dedicated databases
docker-compose up -d postgres-projects project-service
docker-compose up -d postgres-gigs gigs-service
docker-compose up -d postgres-jobs job-service
docker-compose up -d postgres-payments payment-service

# Start all database instances
docker-compose up -d postgres postgres-projects postgres-gigs postgres-jobs postgres-payments

# Start all services
docker-compose up -d

# Scale services independently based on load
docker-compose up -d --scale project-service=3
docker-compose up -d --scale gigs-service=2
docker-compose up -d --scale job-service=4
docker-compose up -d --scale payment-service=2

# Monitor service health
docker-compose ps
docker-compose logs -f project-service
docker-compose logs -f gigs-service
docker-compose logs -f job-service
docker-compose logs -f payment-service
```

## 🚀 **Deployment Strategy**

### **Multi-Environment Setup**
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Development   │    │     Staging     │    │   Production    │
│   (Local/GKE)   │    │   (GKE + AWS)  │    │   (GKE + AWS)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

### **CI/CD Pipeline**
```
GitHub Push → GitHub Actions → Multi-Cloud Deployment
├── AWS: ECR + EKS + CloudFormation
└── GCP: GCR + GKE + Cloud Build
```

## 🛠️ **Technology Stack**

### **Spring Boot Services (Core Business Logic)**
- **Auth Service**: JWT, OAuth2, RBAC, Rate Limiting
- **User Service**: User management, profiles, verification
- **Job Service**: Job posting, matching, applications, search
- **Project Service**: Project lifecycle, milestones, collaboration
- **Service Service**: Service marketplace, catalog management
- **Payment Service**: Stripe integration, escrow, subscriptions
- **Message Service**: Real-time messaging, notifications
- **Review Service**: Ratings, reviews, moderation
- **File Service**: File upload/download, S3 integration
- **Search Service**: OpenSearch integration, faceted search
- **Content Service**: Blog, articles, SEO, CMS

### **Python Services (AI/ML & Analytics)**
- **Analytics Service**: User behavior, business metrics, KPI tracking
- **Recommendation Service**: ML-based job matching, personalized suggestions
- **Fraud Detection**: AI-powered fraud prevention, risk scoring
- **Content Moderation**: AI content filtering, spam detection

### **Go Services (High-Performance)**
- **Real-time Service**: WebSocket connections, live updates
- **Email Service**: High-volume email processing, templates
- **SMS Service**: SMS notifications, verification codes
- **Notification Service**: Push notifications, in-app alerts
- **Search Indexer**: Real-time search indexing, data sync

## 🔧 **Enterprise Features**

### **Security & Compliance**
- **Authentication**: JWT + OAuth2 + SSO
- **Authorization**: RBAC with fine-grained permissions
- **Encryption**: TLS 1.3, data at rest encryption
- **Compliance**: GDPR, SOC 2, PCI DSS ready
- **Rate Limiting**: API rate limiting, DDoS protection
- **Audit Logging**: Complete audit trail

### **Scalability & Performance**
- **Auto-scaling**: Horizontal pod autoscaling
- **Load Balancing**: Multi-cloud load balancing
- **Caching**: Multi-layer caching (Redis, CloudFront)
- **Database**: Read replicas, connection pooling
- **CDN**: Global content delivery network
- **Monitoring**: Real-time performance monitoring

### **Observability**
- **Logging**: CloudWatch + Cloud Logging
- **Tracing**: AWS X-Ray + Cloud Trace
- **Metrics**: CloudWatch + Cloud Monitoring
- **Alerting**: Proactive alerting and incident response
- **Health Checks**: Comprehensive health monitoring

## 🚀 **Quick Start**

### **Prerequisites**
- Java 17+
- Go 1.21+
- Python 3.11+
- Docker & Docker Compose
- kubectl
- AWS CLI
- gcloud CLI
- Terraform

### **Multi-Cloud Development Setup**

1. **Clone and Setup**
```bash
cd backend
./scripts/setup-multicloud.sh
```

2. **Start Infrastructure**
```bash
# Start AWS infrastructure
./scripts/setup-aws.sh

# Start GCP infrastructure  
./scripts/setup-gcp.sh
```

3. **Start Services**
```bash
# Start all services
./scripts/start-all-services.sh

# Or start individually
./scripts/start-spring-services.sh
./scripts/start-python-services.sh
./scripts/start-go-services.sh
```

4. **Run Tests**
```bash
./scripts/run-tests.sh
```

### **Multi-Cloud Deployment**

1. **Setup Multi-Cloud Infrastructure**
```bash
# AWS Setup
./scripts/setup-aws.sh

# GCP Setup
./scripts/setup-gcp.sh
```

2. **Deploy to Multi-Cloud**
```bash
# Deploy to staging
./scripts/deploy-staging.sh

# Deploy to production
./scripts/deploy-production.sh
```

## 📊 **Multi-Cloud Monitoring & Observability**

### **AWS Monitoring**
- **CloudWatch**: Metrics, logs, alarms
- **X-Ray**: Distributed tracing
- **Datadog**: Advanced monitoring
- **Sentry**: Error tracking

### **GCP Monitoring**
- **Cloud Monitoring**: Metrics, dashboards
- **Cloud Logging**: Centralized logging
- **Cloud Trace**: Distributed tracing
- **Error Reporting**: Error tracking

### **Key Metrics**
- **Application**: Response time, error rate, throughput
- **Infrastructure**: CPU, memory, disk, network
- **Business**: User registrations, job postings, revenue
- **Security**: Failed logins, suspicious activities

## 🔄 **Multi-Cloud CI/CD Pipeline**

### **GitHub Actions + Multi-Cloud Deployment**
```yaml
# .github/workflows/ci-cd.yml
name: Forhopp Multi-Cloud CI/CD Pipeline

on:
  push:
    branches: [main, develop, feature/*]
  pull_request:
    branches: [main, develop]

jobs:
  # Security Scan
  security-scan:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Run Trivy vulnerability scanner
      uses: aquasecurity/trivy-action@master
    - name: Upload to GitHub Security
      uses: github/codeql-action/upload-sarif@v2

  # Build and Test
  build-test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - name: Set up JDK 17
      uses: actions/setup-java@v3
    - name: Run Tests
      run: ./scripts/run-tests.sh
    - name: Build Docker Images
      run: ./scripts/build-images.sh

  # Deploy to Multi-Cloud
  deploy:
    runs-on: ubuntu-latest
    needs: build-test
    if: github.ref == 'refs/heads/main'
    steps:
    - uses: actions/checkout@v4
    - name: Configure AWS credentials
      uses: aws-actions/configure-aws-credentials@v1
    - name: Configure GCP credentials
      uses: google-github-actions/setup-gcloud@v0
    - name: Deploy to Multi-Cloud
      run: ./scripts/deploy-production.sh
```

## 🏢 **Enterprise Features**

### **Multi-tenancy Support**
- Tenant isolation
- Custom domains
- White-label solutions

### **API Management**
- API Gateway integration
- Rate limiting
- API documentation
- Developer portal

### **Data Management**
- S3 lifecycle policies
- Aurora backup automation
- Data retention policies
- Data export/import

### **Compliance & Security**
- GDPR compliance
- Data encryption
- Access controls
- Audit logging
- Penetration testing

## 📈 **Scalability Features**

### **Horizontal Scaling**
- GKE auto-scaling
- Multi-cloud load balancing
- Aurora read replicas
- CloudFront for static assets

### **Performance Optimization**
- ElastiCache connection pooling
- Database indexing
- API response caching
- Background job processing
- Microservice communication optimization

## 🔐 **Security Features**

### **Authentication & Authorization**
- Multi-factor authentication
- OAuth2 integration
- Role-based access control
- API key management
- Session management

### **Data Protection**
- Encryption at rest and in transit
- Data masking
- Secure file uploads
- Input validation
- SQL injection prevention

## 📚 **API Documentation**

- **Swagger UI**: https://api.forhopp.com/swagger-ui.html
- **GraphQL Playground**: https://api.forhopp.com/graphql
- **API Gateway**: https://api.forhopp.com
- **Developer Portal**: https://developers.forhopp.com
- **Support**: support@forhopp.com
- **Contact**: info@forhopp.com

## 🚨 **Incident Response**

### **Monitoring & Alerting**
- Multi-cloud alarms
- Proactive alerting
- Incident escalation
- Performance dashboards

### **Disaster Recovery**
- Multi-AZ Aurora
- S3 cross-region replication
- GKE backup strategies
- Recovery time objectives

## 📋 **Contributing**

1. Follow enterprise coding standards
2. Write comprehensive tests
3. Update documentation
4. Security review process
5. Performance testing
6. Create pull requests

## 📄 **License**

Forhopp Inc.
