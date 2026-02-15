# Smart Road Damage Reporting System - Design Document
## System Design & Architecture for Solapur Municipal Corporation

### 1. Architecture Overview
The system follows a **Serverless-First** architecture on AWS to ensure scalability, low maintenance, and cost-efficiency. The architecture is decoupled into five layers:
1. **Presentation Layer**: Mobile app (React Native) and Web dashboard (React)
2. **API Layer**: REST API via API Gateway + Lambda
3. **Business Logic Layer**: Serverless functions for workflow orchestration
4. **AI/ML Layer**: SageMaker endpoints for damage detection
5. **Data Layer**: RDS (PostgreSQL) for structured data, S3 for images, DynamoDB for real-time notifications

### 2. Tech Stack & AWS Services

#### 2.1 Frontend
*   **Mobile App**: React Native (iOS/Android)
    *   Camera integration: react-native-camera
    *   Maps: react-native-maps with Leaflet
    *   Offline storage: AsyncStorage
    *   Push notifications: Firebase Cloud Messaging (FCM)
*   **Web Dashboard**: React 18 + TypeScript + Vite
    *   UI Framework: Tailwind CSS + shadcn/ui
    *   Maps: Leaflet.js with heatmap plugin
    *   State Management: Zustand
    *   Charts: Recharts
*   **Hosting**: AWS Amplify (CI/CD, CDN, SSL)

#### 2.2 Backend API
*   **Framework**: Python 3.11 + FastAPI
*   **Compute**: AWS Lambda (serverless functions)
*   **API Gateway**: Amazon API Gateway (REST + WebSocket)
*   **Authentication**: AWS Cognito (User Pools for auth, Identity Pools for AWS resource access)
*   **Authorization**: Custom Lambda authorizer for RBAC

#### 2.3 AI/ML Layer
*   **Model**: YOLOv8 (trained on Indian road damage dataset)
*   **Inference**: Amazon SageMaker Real-Time Endpoints
    *   Instance type: ml.g4dn.xlarge (GPU-accelerated)
    *   Auto-scaling: 1-5 instances based on invocations per minute
*   **Model Training**: SageMaker Training Jobs (on-demand)
*   **Model Registry**: SageMaker Model Registry for versioning

#### 2.4 Database
*   **Primary Database**: Amazon RDS PostgreSQL 15
    *   Instance: db.t3.medium (2 vCPU, 4GB RAM)
    *   Multi-AZ deployment for high availability
    *   Automated backups: Daily, 30-day retention
    *   Extensions: PostGIS for geospatial queries
*   **Cache Layer**: Amazon ElastiCache (Redis)
    *   For session management and frequently accessed data
*   **Real-Time Data**: Amazon DynamoDB
    *   For notification queue and audit logs
    *   On-demand billing mode

#### 2.5 Storage
*   **Object Storage**: Amazon S3
    *   Buckets:
        *   `smc-complaints-images` (user uploads)
        *   `smc-contractor-evidence` (proof of work)
        *   `smc-ml-models` (model artifacts)
    *   Lifecycle policy: Move to S3 Glacier after 1 year
    *   Versioning enabled for compliance

#### 2.6 Notifications
*   **Amazon SNS**: Topic-based pub/sub for alerts
    *   Topics: HighSeverityAlert, ContractorAssignment, ComplaintResolved
*   **Amazon SES**: Email notifications with templates
*   **SMS**: SNS SMS for critical alerts (high-severity complaints)

#### 2.7 Monitoring & Logging
*   **CloudWatch**: Logs, metrics, alarms
*   **X-Ray**: Distributed tracing for API calls
*   **CloudTrail**: Audit logs for AWS API calls

### 3. Database Schema Design

#### 3.1 Core Tables

**users**
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    cognito_sub VARCHAR(255) UNIQUE NOT NULL,
    phone_number VARCHAR(15) UNIQUE NOT NULL,
    email VARCHAR(255),
    full_name VARCHAR(255) NOT NULL,
    role VARCHAR(50) NOT NULL CHECK (role IN ('citizen', 'admin', 'department_official', 'traffic_police', 'contractor')),
    preferred_language VARCHAR(10) DEFAULT 'en',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_phone ON users(phone_number);
```

**complaints**
```sql
CREATE TABLE complaints (
    complaint_id VARCHAR(20) PRIMARY KEY, -- Format: SMC-YYYY-NNNNNN
    user_id UUID REFERENCES users(user_id),
    image_url VARCHAR(500) NOT NULL,
    location GEOGRAPHY(POINT, 4326) NOT NULL, -- PostGIS type
    latitude DECIMAL(10, 8) NOT NULL,
    longitude DECIMAL(11, 8) NOT NULL,
    address TEXT,
    ward_number INTEGER,
    damage_type VARCHAR(50) CHECK (damage_type IN ('pothole', 'crack', 'surface_failure', 'waterlogging', 'debris')),
    severity INTEGER CHECK (severity BETWEEN 1 AND 10),
    ai_confidence DECIMAL(5, 2), -- 0.00 to 100.00
    bounding_box JSONB, -- {x, y, width, height}
    description TEXT,
    status VARCHAR(50) DEFAULT 'submitted' CHECK (status IN ('submitted', 'ai_verified', 'manual_review', 'assigned', 'in_progress', 'resolved', 'rejected', 'duplicate')),
    is_duplicate BOOLEAN DEFAULT FALSE,
    parent_complaint_id VARCHAR(20) REFERENCES complaints(complaint_id),
    priority VARCHAR(20) CHECK (priority IN ('low', 'medium', 'high')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    verified_at TIMESTAMP,
    assigned_at TIMESTAMP,
    resolved_at TIMESTAMP,
    estimated_resolution_time TIMESTAMP,
    sla_deadline TIMESTAMP
);
CREATE INDEX idx_complaints_status ON complaints(status);
CREATE INDEX idx_complaints_severity ON complaints(severity DESC);
CREATE INDEX idx_complaints_location ON complaints USING GIST(location);
CREATE INDEX idx_complaints_created_at ON complaints(created_at DESC);
CREATE INDEX idx_complaints_ward ON complaints(ward_number);
```

**departments**
```sql
CREATE TABLE departments (
    department_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL UNIQUE,
    code VARCHAR(20) NOT NULL UNIQUE, -- ENG, WATER, WARD, TRAFFIC, DRAINAGE
    head_official_id UUID REFERENCES users(user_id),
    contact_email VARCHAR(255),
    contact_phone VARCHAR(15),
    is_active BOOLEAN DEFAULT TRUE
);
```

**complaint_assignments**
```sql
CREATE TABLE complaint_assignments (
    assignment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id VARCHAR(20) REFERENCES complaints(complaint_id),
    department_id UUID REFERENCES departments(department_id),
    assigned_by UUID REFERENCES users(user_id),
    assigned_to UUID REFERENCES users(user_id), -- Department official
    contractor_id UUID REFERENCES users(user_id),
    assigned_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    accepted_at TIMESTAMP,
    rejected_at TIMESTAMP,
    rejection_reason TEXT,
    status VARCHAR(50) DEFAULT 'assigned' CHECK (status IN ('assigned', 'accepted', 'rejected', 'in_progress', 'completed'))
);
CREATE INDEX idx_assignments_complaint ON complaint_assignments(complaint_id);
CREATE INDEX idx_assignments_contractor ON complaint_assignments(contractor_id);
```

**work_orders**
```sql
CREATE TABLE work_orders (
    work_order_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id VARCHAR(20) REFERENCES complaints(complaint_id),
    assignment_id UUID REFERENCES complaint_assignments(assignment_id),
    contractor_id UUID REFERENCES users(user_id),
    estimated_cost DECIMAL(10, 2),
    actual_cost DECIMAL(10, 2),
    deadline TIMESTAMP NOT NULL,
    started_at TIMESTAMP,
    completed_at TIMESTAMP,
    before_image_url VARCHAR(500),
    after_image_url VARCHAR(500),
    after_image_location GEOGRAPHY(POINT, 4326),
    video_evidence_url VARCHAR(500),
    verification_status VARCHAR(50) DEFAULT 'pending' CHECK (verification_status IN ('pending', 'approved', 'rejected')),
    verified_by UUID REFERENCES users(user_id),
    verified_at TIMESTAMP,
    payment_status VARCHAR(50) DEFAULT 'pending' CHECK (payment_status IN ('pending', 'approved', 'paid')),
    payment_date TIMESTAMP
);
CREATE INDEX idx_work_orders_contractor ON work_orders(contractor_id);
CREATE INDEX idx_work_orders_status ON work_orders(verification_status);
```

**traffic_alerts**
```sql
CREATE TABLE traffic_alerts (
    alert_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    complaint_id VARCHAR(20) REFERENCES complaints(complaint_id),
    severity INTEGER NOT NULL,
    location GEOGRAPHY(POINT, 4326) NOT NULL,
    damage_type VARCHAR(50),
    alert_sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    acknowledged_by UUID REFERENCES users(user_id),
    acknowledged_at TIMESTAMP,
    traffic_action VARCHAR(100), -- e.g., "Diversion setup", "Personnel deployed"
    resolved_at TIMESTAMP
);
CREATE INDEX idx_traffic_alerts_acknowledged ON traffic_alerts(acknowledged_at);
```

**notifications**
```sql
CREATE TABLE notifications (
    notification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    complaint_id VARCHAR(20) REFERENCES complaints(complaint_id),
    type VARCHAR(50) NOT NULL, -- push, sms, email
    title VARCHAR(255) NOT NULL,
    message TEXT NOT NULL,
    sent_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    read_at TIMESTAMP,
    delivery_status VARCHAR(50) DEFAULT 'pending'
);
CREATE INDEX idx_notifications_user ON notifications(user_id, sent_at DESC);
```

**audit_logs**
```sql
CREATE TABLE audit_logs (
    log_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(user_id),
    action VARCHAR(100) NOT NULL, -- e.g., "complaint_assigned", "status_updated"
    entity_type VARCHAR(50), -- complaint, work_order, user
    entity_id VARCHAR(255),
    old_value JSONB,
    new_value JSONB,
    ip_address INET,
    user_agent TEXT,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
CREATE INDEX idx_audit_logs_user ON audit_logs(user_id, timestamp DESC);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
```

#### 3.2 Key Indexes and Constraints
*   **Geospatial Index**: GIST index on `complaints.location` for efficient radius queries (duplicate detection, heatmap)
*   **Composite Index**: `(status, severity DESC, created_at)` for priority queue queries
*   **Foreign Keys**: Enforce referential integrity with ON DELETE CASCADE where appropriate
*   **Check Constraints**: Validate enum values at database level

### 4. Data Flow & Component Interaction

#### 4.1 Citizen Report Submission Flow
```
1. Mobile App → Capture image + GPS coordinates
2. App → Generate pre-signed S3 URL via API Gateway → Lambda (auth check)
3. App → Upload image directly to S3 bucket (smc-complaints-images)
4. S3 → Trigger Lambda function (on ObjectCreated event)
5. Lambda → Extract metadata, generate complaint_id (SMC-YYYY-NNNNNN)
6. Lambda → Invoke SageMaker endpoint with image S3 URL
7. SageMaker → Return {damage_type, severity, confidence, bounding_box}
8. Lambda → Check duplicate (PostGIS query: ST_DWithin for 50m radius)
9. If duplicate → Link to parent_complaint_id, set status='duplicate'
10. If confidence ≥ 75% → status='ai_verified', insert into complaints table
11. If confidence < 75% → status='manual_review', add to review queue
12. Lambda → Insert record into RDS (complaints table)
13. Lambda → Publish to SNS topic (ComplaintCreated)
14. SNS → Trigger notification Lambda → Send push notification to user
15. Lambda → Return complaint_id and status to mobile app
```

**Error Handling**:
*   S3 upload failure → Retry 3 times with exponential backoff, then save to local queue
*   SageMaker timeout (>5s) → Mark for manual review, notify admin
*   Database connection failure → Use DynamoDB as fallback, sync later

#### 4.2 Admin Dashboard and Assignment Flow
```
1. Web Dashboard → Load complaints via API Gateway → Lambda
2. Lambda → Query RDS with filters (status, severity, ward, date range)
3. Lambda → Return paginated results (50 per page) with geojson for map
4. Dashboard → Render Leaflet map with markers + heatmap layer
5. Admin → Select complaint → Click "Assign to Department"
6. Dashboard → POST /complaints/{id}/assign with {department_id, official_id}
7. Lambda → Validate admin role (RBAC check)
8. Lambda → Update complaints table (status='assigned', assigned_at=NOW())
9. Lambda → Insert into complaint_assignments table
10. Lambda → Calculate SLA deadline based on priority
11. Lambda → Publish to SNS topic (ComplaintAssigned)
12. SNS → Trigger notification Lambda → Send email + push to department official
13. Lambda → Return success response to dashboard
```

**Bulk Assignment**:
*   Frontend sends array of complaint_ids
*   Lambda processes in batch (max 25 per request)
*   Uses RDS transaction to ensure atomicity

#### 4.3 High-Severity Traffic Alert Flow
```
1. AI Inference Lambda → Detect severity ≥ 7 on main road (road_type from geocoding)
2. Lambda → Insert into traffic_alerts table
3. Lambda → Publish to SNS topic (HighSeverityAlert)
4. SNS → Trigger notification Lambda
5. Lambda → Query users table for role='traffic_police'
6. Lambda → Send push notifications to all traffic police users
7. Lambda → Send SMS to on-duty traffic control center (from config)
8. Traffic Police Dashboard → WebSocket connection receives real-time alert
9. Dashboard → Display alert modal with map location and damage details
10. Traffic Police → Acknowledge alert → PATCH /traffic-alerts/{id}/acknowledge
11. Lambda → Update traffic_alerts table (acknowledged_at, acknowledged_by)
```

**Alert Escalation**:
*   If not acknowledged within 15 minutes → Send SMS to traffic police supervisor
*   If severity = 10 → Also notify disaster management team

#### 4.4 Contractor Work Order and Resolution Flow
```
1. Department Official → Assign to contractor via dashboard
2. Lambda → Insert into work_orders table, update complaint_assignments
3. Lambda → Publish to SNS (ContractorAssigned)
4. SNS → Send email + push notification to contractor
5. Contractor App → View work order details
6. Contractor → Accept/Reject within 4 hours
7. If Accept → PATCH /work-orders/{id}/accept
8. Lambda → Update work_orders (started_at=NOW()), complaints (status='in_progress')
9. Contractor → Complete repair → Upload before/after photos
10. App → Upload images to S3 (smc-contractor-evidence)
11. App → POST /work-orders/{id}/complete with {after_image_url, location}
12. Lambda → Validate GPS (ST_DWithin 100m from original complaint location)
13. If validation fails → Return error, request re-upload
14. Lambda → Update work_orders (completed_at, verification_status='pending')
15. Lambda → Notify department official for verification
16. Official → Review proof → Approve/Reject
17. If Approved → Lambda updates complaints (status='resolved', resolved_at=NOW())
18. Lambda → Calculate payment based on rate card
19. Lambda → Update work_orders (payment_status='approved')
20. Lambda → Notify citizen (ComplaintResolved)
```

**Payment Calculation**:
*   Rate card stored in `rate_card` table: {damage_type, severity_range, base_cost}
*   Formula: `actual_cost = base_cost * severity_multiplier`
*   Approval workflow: Department → Finance → Payment gateway integration

### 5. Security & Compliance

#### 5.1 Authentication & Authorization
*   **AWS Cognito User Pools**:
    *   Citizens: Phone number + OTP (SMS via SNS)
    *   Officials/Contractors: Email + password with MFA (TOTP)
    *   Password policy: Min 12 chars, uppercase, lowercase, number, special char
    *   Session timeout: 30 minutes for web, 7 days for mobile (refresh token)
*   **Role-Based Access Control (RBAC)**:
    *   Roles: citizen, admin, department_official, traffic_police, contractor
    *   Permissions stored in Cognito custom attributes
    *   Lambda authorizer validates JWT token and role for each API request
    *   Fine-grained permissions: e.g., department_official can only view complaints assigned to their department

#### 5.2 Data Encryption
*   **In Transit**: TLS 1.3 for all API calls, WebSocket connections
*   **At Rest**:
    *   S3: Server-side encryption with AWS KMS (SSE-KMS)
    *   RDS: Encryption enabled with KMS customer-managed key
    *   DynamoDB: Encryption at rest enabled
    *   Secrets Manager: Store database credentials, API keys

#### 5.3 API Security
*   **AWS WAF**: Rules to prevent:
    *   SQL injection, XSS attacks
    *   Rate limiting: 100 requests/minute per IP
    *   Geo-blocking: Allow only India region
*   **API Gateway**:
    *   Request validation: Schema validation for all POST/PUT requests
    *   Throttling: 10,000 requests/second burst, 5,000 steady state
    *   API keys for mobile app (rotated every 90 days)

#### 5.4 Data Privacy
*   **PII Protection**:
    *   Phone numbers hashed in logs
    *   GPS coordinates rounded to 5 decimal places in public feed (11m accuracy)
    *   User identity anonymized in community feed
*   **Data Retention**:
    *   Active complaints: Indefinite
    *   Resolved complaints: 2 years, then archived to S3 Glacier
    *   Audit logs: 2 years (compliance requirement)
    *   User data: Deleted 30 days after account deletion request

#### 5.5 Compliance
*   **IT Act 2000**: Data localization (all data stored in AWS Mumbai region)
*   **Audit Trail**: All admin actions logged in audit_logs table
*   **Backup & Recovery**: RDS automated backups, point-in-time recovery enabled


### 6. Scalability & Performance

#### 6.1 Auto-Scaling Strategy
*   **Lambda Functions**: Auto-scale based on concurrent executions (max 1000)
*   **SageMaker Endpoints**: Auto-scaling policy:
    *   Target metric: InvocationsPerInstance
    *   Scale out: Add instance when > 100 invocations/minute
    *   Scale in: Remove instance when < 20 invocations/minute for 10 minutes
    *   Min instances: 1, Max instances: 5
*   **RDS**: Read replicas (2) for dashboard queries, write to primary
*   **ElastiCache**: Redis cluster with 3 nodes for session caching

#### 6.2 Performance Optimization
*   **CDN**: CloudFront for static assets (React app, images)
*   **Image Optimization**: Lambda@Edge to resize images on-the-fly (thumbnails: 200x200, preview: 800x600)
*   **Database Query Optimization**:
    *   Materialized views for dashboard analytics (refreshed every 5 minutes)
    *   Connection pooling: Max 100 connections per Lambda
    *   Query timeout: 5 seconds
*   **Caching Strategy**:
    *   Redis: User sessions (TTL: 30 min), department list (TTL: 1 day)
    *   API Gateway caching: GET /complaints (TTL: 60 seconds)

#### 6.3 Load Testing Targets
*   **Peak Load**: 10,000 reports/day (monsoon season)
*   **Concurrent Users**: 1,000 citizens, 50 officials
*   **API Response Time**: p95 < 500ms, p99 < 1000ms
*   **AI Inference**: p95 < 3 seconds

### 7. Monitoring & Observability

#### 7.1 CloudWatch Metrics
*   **Custom Metrics**:
    *   ComplaintsSubmitted (per hour)
    *   AIInferenceLatency (milliseconds)
    *   DuplicateDetectionRate (percentage)
    *   SLABreachCount (per day)
    *   ContractorResponseTime (hours)
*   **Alarms**:
    *   Lambda error rate > 5% → SNS alert to DevOps team
    *   SageMaker endpoint latency > 5s → Auto-scale trigger
    *   RDS CPU > 80% → Alert + consider scaling up
    *   S3 upload failure rate > 1% → Investigate

#### 7.2 Logging Strategy
*   **Structured Logging**: JSON format with correlation_id for request tracing
*   **Log Levels**: ERROR, WARN, INFO, DEBUG
*   **Log Retention**: 30 days in CloudWatch, then archive to S3
*   **Sensitive Data**: Redact phone numbers, GPS coordinates in logs

#### 7.3 Distributed Tracing
*   **AWS X-Ray**: Trace requests across API Gateway → Lambda → SageMaker → RDS
*   **Service Map**: Visualize dependencies and bottlenecks
*   **Annotations**: Tag traces with complaint_id, user_id, severity

### 8. Disaster Recovery & Business Continuity

#### 8.1 Backup Strategy
*   **RDS**: Automated daily backups, 30-day retention, cross-region replication to AWS Hyderabad
*   **S3**: Versioning enabled, cross-region replication for critical buckets
*   **DynamoDB**: Point-in-time recovery enabled (35-day window)

#### 8.2 Recovery Objectives
*   **RTO (Recovery Time Objective)**: 4 hours
*   **RPO (Recovery Point Objective)**: 1 hour (max data loss)

#### 8.3 Failover Plan
*   **Multi-AZ Deployment**: RDS primary in ap-south-1a, standby in ap-south-1b
*   **Route 53**: Health checks on API Gateway, automatic failover to secondary region
*   **Runbook**: Documented procedures for common failure scenarios

### 9. Cost Optimization

#### 9.1 Cost Breakdown (Estimated Monthly)
*   **Compute**: Lambda (~$200), SageMaker (~$500)
*   **Database**: RDS (~$150), ElastiCache (~$100)
*   **Storage**: S3 (~$50), Glacier (~$10)
*   **Data Transfer**: CloudFront (~$30), API Gateway (~$50)
*   **Total**: ~$1,090/month (for 5,000 complaints/month)

#### 9.2 Cost Optimization Strategies
*   **SageMaker**: Use Spot Instances for training (70% cost savings)
*   **S3**: Lifecycle policy to move old images to Glacier after 1 year
*   **Lambda**: Right-size memory allocation (1024MB optimal for most functions)
*   **RDS**: Use Reserved Instances for 1-year commitment (40% savings)
*   **Monitoring**: Set budget alerts at $1,000/month threshold

### 10. Correctness Properties (For Testing)

#### Property 1: Duplicate Detection Accuracy
*   **Property**: No two unresolved complaints with same damage type can exist within 50m radius
*   **Test Strategy**: Generate random complaints, verify duplicate flagging
*   **Validation**: PostGIS query: `SELECT COUNT(*) FROM complaints WHERE ST_DWithin(location, $point, 50) AND status != 'resolved' AND damage_type = $type` should return ≤ 1

#### Property 2: SLA Compliance
*   **Property**: All high-priority complaints must have SLA deadline set to created_at + 24 hours
*   **Test Strategy**: Create complaints with severity ≥ 7, verify sla_deadline
*   **Validation**: `sla_deadline = created_at + INTERVAL '24 hours'` for all high-priority

#### Property 3: GPS Validation for Contractor Evidence
*   **Property**: Contractor's "after" photo GPS must be within 100m of original complaint location
*   **Test Strategy**: Submit work order completion with various GPS offsets
*   **Validation**: `ST_Distance(complaint.location, work_order.after_image_location) ≤ 100` meters

#### Property 4: Role-Based Access Control
*   **Property**: Citizens cannot access admin endpoints, contractors cannot view other contractors' work orders
*   **Test Strategy**: Attempt unauthorized API calls with different role tokens
*   **Validation**: API returns 403 Forbidden for unauthorized access

#### Property 5: Notification Delivery
*   **Property**: Every status change triggers exactly one notification to the complaint owner
*   **Test Strategy**: Update complaint status, verify notification count in database
*   **Validation**: `SELECT COUNT(*) FROM notifications WHERE complaint_id = $id AND type = 'push'` equals number of status changes

#### Property 6: AI Confidence Threshold
*   **Property**: All complaints with AI confidence < 75% must be routed to manual review
*   **Test Strategy**: Mock SageMaker responses with varying confidence levels
*   **Validation**: `status = 'manual_review'` when `ai_confidence < 75`

#### Property 7: Payment Calculation Consistency
*   **Property**: Payment amount must match rate card formula for given damage type and severity
*   **Test Strategy**: Generate work orders with different damage types, verify calculated cost
*   **Validation**: `actual_cost = rate_card.base_cost * severity_multiplier`

### 11. Deployment Strategy

#### 11.1 CI/CD Pipeline
*   **Source Control**: GitHub (main, develop, feature branches)
*   **CI**: GitHub Actions
    *   Lint: Ruff (Python), ESLint (TypeScript)
    *   Unit tests: pytest (backend), Vitest (frontend)
    *   Integration tests: Postman/Newman
*   **CD**: AWS CodePipeline
    *   Dev environment: Auto-deploy on push to develop
    *   Staging: Auto-deploy on push to main, manual approval for production
    *   Production: Blue-green deployment with Route 53 weighted routing

#### 11.2 Infrastructure as Code
*   **Tool**: AWS CDK (TypeScript)
*   **Stacks**: Network, Database, Compute, Storage, Monitoring
*   **Environments**: Dev, Staging, Production (separate AWS accounts)

#### 11.3 Rollback Strategy
*   **Lambda**: Versioning + aliases, instant rollback to previous version
*   **RDS**: Snapshot before schema changes, restore if needed
*   **Frontend**: CloudFront invalidation, revert to previous S3 version

### 12. Future Enhancements

*   **Predictive Maintenance**: ML model to predict high-risk areas based on historical data
*   **Chatbot Integration**: WhatsApp bot for report submission and status tracking
*   **Citizen Rewards**: Gamification with points, leaderboards, and municipal benefits
*   **IoT Integration**: Sensors on roads to auto-detect damage and trigger reports
*   **Analytics Dashboard**: Power BI integration for SMC leadership with KPIs and trends
