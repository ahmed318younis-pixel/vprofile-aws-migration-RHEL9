# 🚀 VProfile AWS Migration & Deployment

A production-style deployment of the **VProfile Java/Spring web application** on AWS using a highly available multi-tier architecture.

The project demonstrates the deployment, networking, service discovery, load balancing, troubleshooting, and validation of a Java web application running on multiple Apache Tomcat servers.

---

## 📌 Project Overview

The VProfile application is deployed across multiple AWS EC2 instances using a multi-tier architecture.

### Application Tier
- Apache Tomcat
- Java / Spring application
- Two application servers
- AWS Application Load Balancer

### Backend Tier
- MariaDB
- Memcached
- RabbitMQ

### Networking & Service Discovery
- Amazon VPC
- Security Groups
- Route 53 Private Hosted Zone
- Internal DNS names

### Build & Deployment
- Git / GitHub
- Maven
- WAR deployment
- Apache Tomcat

---

# 🏗️ Architecture

```mermaid
flowchart TB

    USER((Internet User))

    ALB[AWS Application Load Balancer<br/>HTTP :80]

    TG[Target Group<br/>HTTP :8080]

    T1[Tomcat 1<br/>EC2<br/>HTTP :8080]
    T2[Tomcat 2<br/>EC2<br/>HTTP :8080]

    DB[(MariaDB<br/>db01.vprofile<br/>:3306)]

    MC[(Memcached<br/>mc01.vprofile<br/>:11211)]

    RMQ[(RabbitMQ<br/>rmq01.vprofile<br/>:5672)]

    DNS[Route 53<br/>Private Hosted Zone<br/>vprofile]

    USER --> ALB
    ALB --> TG

    TG --> T1
    TG --> T2

    T1 --> DB
    T1 --> MC
    T1 --> RMQ

    T2 --> DB
    T2 --> MC
    T2 --> RMQ

    T1 -. DNS .-> DNS
    T2 -. DNS .-> DNS

    DNS -.-> DB
    DNS -.-> MC
    DNS -.-> RMQ
```

---

# 🔄 Application Request Flow

When a user accesses the application:

```mermaid
sequenceDiagram

    participant User
    participant ALB as Application Load Balancer
    participant TG as Target Group
    participant Tomcat as Tomcat Server
    participant DB as MariaDB
    participant MC as Memcached
    participant RMQ as RabbitMQ

    User->>ALB: HTTP Request :80
    ALB->>TG: Forward Request
    TG->>Tomcat: HTTP Request :8080

    Tomcat->>DB: JDBC :3306
    DB-->>Tomcat: Database Response

    Tomcat->>MC: Cache Request :11211
    MC-->>Tomcat: Cache Response

    Tomcat->>RMQ: Message :5672
    RMQ-->>Tomcat: Message Response

    Tomcat-->>ALB: HTTP Response
    ALB-->>User: Application Response
```

---

# 🧩 Infrastructure Components

| Component | Purpose | Port |
|---|---|---:|
| AWS Application Load Balancer | Distributes incoming traffic | 80 |
| Target Group | Routes traffic to Tomcat | 8080 |
| Tomcat 1 | Application server | 8080 |
| Tomcat 2 | Application server | 8080 |
| MariaDB | Relational database | 3306 |
| Memcached | Application caching | 11211 |
| RabbitMQ | Message broker | 5672 |
| Route 53 | Private DNS / service discovery | 53 |

---

# 🌐 Network Architecture

The architecture separates the application and backend services.

```mermaid
flowchart LR

    Internet((Internet))

    ALBSG[ALB Security Group]
    TOMCATSG[Tomcat Security Group]
    DBSG[Database Security Group]
    MEMSG[Memcached Security Group]
    RMQSG[RabbitMQ Security Group]

    ALB[AWS ALB]

    T1[Tomcat 1]
    T2[Tomcat 2]

    DB[(MariaDB)]
    MC[(Memcached)]
    RMQ[(RabbitMQ)]

    Internet --> ALB

    ALB --> T1
    ALB --> T2

    T1 --> DB
    T1 --> MC
    T1 --> RMQ

    T2 --> DB
    T2 --> MC
    T2 --> RMQ
```

---

# 🔐 Security Group Design

The intended traffic flow between Security Groups is:

```mermaid
flowchart TD

    Internet((Internet))

    ALB_SG[ALB Security Group]

    TOMCAT_SG[Tomcat Security Group]

    DB_SG[Database Security Group]

    MEM_SG[Memcached Security Group]

    RMQ_SG[RabbitMQ Security Group]

    Internet -->|HTTP :80| ALB_SG

    ALB_SG -->|TCP :8080| TOMCAT_SG

    TOMCAT_SG -->|TCP :3306| DB_SG
    TOMCAT_SG -->|TCP :11211| MEM_SG
    TOMCAT_SG -->|TCP :5672| RMQ_SG
```

### Security principle

Only the required communication should be allowed.

```text
Internet
   ↓
ALB :80
   ↓
Tomcat :8080
   ↓
├── MariaDB :3306
├── Memcached :11211
└── RabbitMQ :5672
```

Backend services should **not** be directly exposed to the Internet.

---

# 🌍 Route 53 Private DNS

The application uses internal DNS names instead of hard-coded IP addresses.

### DNS Records

```text
db01.vprofile   → 10.0.42.187
mc01.vprofile   → 10.0.42.85
rmq01.vprofile  → 10.0.42.199
```

Architecture:

```mermaid
flowchart TB

    T1[Tomcat 1]
    T2[Tomcat 2]

    R53[Route 53 Private Hosted Zone<br/>vprofile]

    DB[db01.vprofile<br/>10.0.42.187]
    MC[mc01.vprofile<br/>10.0.42.85]
    RMQ[rmq01.vprofile<br/>10.0.42.199]

    T1 --> R53
    T2 --> R53

    R53 --> DB
    R53 --> MC
    R53 --> RMQ
```

This allows the application to use:

```text
db01.vprofile
mc01.vprofile
rmq01.vprofile
```

instead of directly depending on IP addresses.

---

# ⚙️ Application Configuration

The application uses internal DNS names for its backend services.

Example configuration:

```properties
jdbc.driverClassName=com.mysql.jdbc.Driver

jdbc.url=jdbc\:mysql://db01.vprofile:3306/accounts?useUnicode=true&characterEncoding=UTF-8&zeroDateTimeBehavior=convertToNull

jdbc.username=<DB_USERNAME>
jdbc.password=<DB_PASSWORD>

memcached.active.host=mc01.vprofile
memcached.active.port=11211

memcached.standBy.host=mc01.vprofile
memcached.standBy.port=11211

rabbitmq.address=rmq01.vprofile
rabbitmq.port=5672
rabbitmq.username=<RABBITMQ_USERNAME>
rabbitmq.password=<RABBITMQ_PASSWORD>
```

> ⚠️ Never commit real credentials to GitHub. Use AWS Secrets Manager, HashiCorp Vault, environment variables, or another secrets-management solution in production.

---

# 🗄️ Database

The application uses MariaDB as its relational database.

Database:

```text
accounts
```

The database contains application tables required by the VProfile application.

Example:

```sql
USE accounts;

SHOW TABLES;
```

---

# 🐇 RabbitMQ

RabbitMQ is used as the messaging layer.

Configuration:

```properties
rabbitmq.address=rmq01.vprofile
rabbitmq.port=5672
```

Connectivity test:

```bash
timeout 5 bash -c '</dev/tcp/rmq01.vprofile/5672' \
&& echo "RABBIT OK" \
|| echo "RABBIT FAILED"
```

Expected:

```text
RABBIT OK
```

---

# ⚡ Memcached

Memcached provides application caching.

Configuration:

```properties
memcached.active.host=mc01.vprofile
memcached.active.port=11211

memcached.standBy.host=mc01.vprofile
memcached.standBy.port=11211
```

Connectivity test:

```bash
timeout 5 bash -c '</dev/tcp/mc01.vprofile/11211' \
&& echo "MEM OK" \
|| echo "MEM FAILED"
```

Expected:

```text
MEM OK
```

---

# 🐬 MariaDB Connectivity

The application connects to MariaDB using:

```text
db01.vprofile:3306
```

Connectivity test:

```bash
timeout 5 bash -c '</dev/tcp/db01.vprofile/3306' \
&& echo "DB OK" \
|| echo "DB FAILED"
```

Expected:

```text
DB OK
```

---

# ☕ Tomcat Deployment

The application is built using Maven.

Build:

```bash
mvn clean package -DskipTests
```

The generated WAR file is:

```text
target/vprofile-v2.war
```

Deploy it to Tomcat:

```bash
sudo systemctl stop tomcat

sudo rm -rf /usr/local/tomcat/webapps/ROOT
sudo rm -f /usr/local/tomcat/webapps/ROOT.war

sudo cp target/vprofile-v2.war /usr/local/tomcat/webapps/ROOT.war

sudo chown tomcat:tomcat /usr/local/tomcat/webapps/ROOT.war

sudo systemctl start tomcat
```

---

# 🔧 Tomcat Management

Check Tomcat:

```bash
sudo systemctl status tomcat --no-pager
```

Start:

```bash
sudo systemctl start tomcat
```

Stop:

```bash
sudo systemctl stop tomcat
```

Restart:

```bash
sudo systemctl restart tomcat
```

Check port 8080:

```bash
sudo ss -lntp | grep 8080
```

Expected:

```text
LISTEN ... *:8080 ... java
```

---

# 🩺 Application Testing

Test Tomcat locally:

```bash
curl -I http://localhost:8080/
```

A successful application response should return an HTTP response such as:

```text
HTTP/1.1 200
```

If Tomcat is running but the application failed to deploy correctly, you may see:

```text
HTTP/1.1 404
```

In that case, check the application logs.

---

# 📜 Tomcat Logs

View recent logs:

```bash
sudo tail -n 100 /usr/local/tomcat/logs/catalina.out
```

Follow logs in real time:

```bash
sudo tail -f /usr/local/tomcat/logs/catalina.out
```

Search for errors:

```bash
sudo grep -iE "ERROR|SEVERE|Exception|failed" \
/usr/local/tomcat/logs/catalina.out | tail -n 50
```

---

# 🔍 Troubleshooting Methodology

The project included real troubleshooting of application, networking, DNS, and load-balancer issues.

The troubleshooting workflow:

```mermaid
flowchart TD

    A[Application Problem]

    B[Check Tomcat Service]
    C[Check Port 8080]
    D[Test localhost:8080]
    E[Check Tomcat Logs]
    F[Find Exception]
    G[Identify Root Cause]
    H[Fix Configuration]
    I[Rebuild WAR]
    J[Redeploy Application]
    K[Test Again]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J --> K
```

---

# 🐛 Example: Spring Application Failure

During deployment, Tomcat was running and listening on port 8080, but the application returned:

```text
HTTP/1.1 404
```

The first step was:

```bash
sudo systemctl status tomcat --no-pager
```

Then:

```bash
sudo ss -lntp | grep 8080
```

The Java process was listening on port 8080.

The next step was checking the application logs:

```bash
sudo tail -n 100 /usr/local/tomcat/logs/catalina.out
```

The Spring application failed during context initialization.

One of the important errors was:

```text
Could not resolve placeholder 'jdbc.driverClassName'
```

This indicated that Spring expected:

```properties
jdbc.driverClassName
```

but the property was missing from the configuration being loaded by the application.

The configuration was corrected, the application was rebuilt, and the WAR was redeployed.

---

# 🔎 DNS Troubleshooting

Test DNS resolution:

```bash
getent hosts db01.vprofile
```

Expected:

```text
10.0.42.187    db01.vprofile
```

Memcached:

```bash
getent hosts mc01.vprofile
```

Expected:

```text
10.0.42.85     mc01.vprofile
```

RabbitMQ:

```bash
getent hosts rmq01.vprofile
```

Expected:

```text
10.0.42.199    rmq01.vprofile
```

If DNS does not resolve, check:

```bash
cat /etc/resolv.conf
```

and verify:

- Route 53 Private Hosted Zone
- VPC association
- VPC DNS support
- VPC DNS hostnames

---

# 🔌 Network Connectivity Troubleshooting

After DNS resolution is confirmed, test the actual TCP connection.

### MariaDB

```bash
timeout 5 bash -c '</dev/tcp/db01.vprofile/3306' \
&& echo "DB OK" \
|| echo "DB FAILED"
```

### Memcached

```bash
timeout 5 bash -c '</dev/tcp/mc01.vprofile/11211' \
&& echo "MEM OK" \
|| echo "MEM FAILED"
```

### RabbitMQ

```bash
timeout 5 bash -c '</dev/tcp/rmq01.vprofile/5672' \
&& echo "RABBIT OK" \
|| echo "RABBIT FAILED"
```

---

# 📡 TCP Troubleshooting with tcpdump

`tcpdump` was used to investigate connectivity between the ALB and Tomcat instances.

Example:

```bash
sudo tcpdump -ni any port 8080
```

To monitor traffic from a specific source:

```bash
sudo tcpdump -ni any host <SOURCE_IP> and port 8080
```

Example:

```bash
sudo tcpdump -ni any host 10.0.2.18 and port 8080
```

TCP behavior can help identify the problem.

For example:

```text
SYN
↓
SYN/ACK
↓
Connection established
```

indicates a successful TCP connection.

Whereas:

```text
SYN
↓
RST
```

usually indicates that the destination rejected the connection because nothing was listening on that port or the connection was actively reset.

---

# ⚖️ Load Balancer Health Checks

The Target Group uses:

```text
Protocol: HTTP
Port: 8080
```

The ALB checks the registered Tomcat targets.

Architecture:

```mermaid
flowchart LR

    ALB[AWS Application Load Balancer]

    TG[Target Group<br/>HTTP :8080]

    T1[Tomcat 1<br/>:8080]
    T2[Tomcat 2<br/>:8080]

    ALB --> TG

    TG --> T1
    TG --> T2
```

Both targets should eventually show:

```text
Healthy
Healthy
```

If a target becomes unhealthy, troubleshoot in this order:

```text
Target Group
      ↓
Target Port
      ↓
Security Group
      ↓
Tomcat Service
      ↓
Port 8080
      ↓
Local curl
      ↓
Application logs
      ↓
Health Check Path
```

---

# 🚦 ALB Traffic Flow

```mermaid
flowchart TB

    USER((User))

    ALB[Application Load Balancer<br/>Port 80]

    TG[Target Group<br/>Port 8080]

    T1[Tomcat 1<br/>Port 8080]
    T2[Tomcat 2<br/>Port 8080]

    USER -->|HTTP :80| ALB
    ALB --> TG

    TG --> T1
    TG --> T2
```

The ALB sends traffic only to healthy targets.

---

# 📦 Project Structure

```text
vprofile-aws-migration-RHEL9/
│
├── login/
│
├── scripts/
│
└── README.md
```

The application source repository contains the Java/Spring project, Maven configuration, resources, and deployment artifacts.

---

# 🔄 Deployment Workflow

```mermaid
flowchart LR

    DEV[Developer]

    GIT[GitHub Repository]

    CLONE[Git Clone]

    CONFIG[Configure Application]

    BUILD[Maven Build]

    WAR[vprofile-v2.war]

    TOMCAT1[Tomcat 1]
    TOMCAT2[Tomcat 2]

    ALB[AWS ALB]

    DEV --> GIT
    GIT --> CLONE
    CLONE --> CONFIG
    CONFIG --> BUILD
    BUILD --> WAR

    WAR --> TOMCAT1
    WAR --> TOMCAT2

    TOMCAT1 --> ALB
    TOMCAT2 --> ALB
```

---

# 🔁 End-to-End Architecture

```mermaid
flowchart TB

    USER((Users))

    subgraph AWS[AWS Cloud]

        ALB[AWS Application Load Balancer<br/>HTTP :80]

        TG[Target Group<br/>HTTP :8080]

        subgraph APP[Application Tier]

            T1[Tomcat 1<br/>EC2 :8080]

            T2[Tomcat 2<br/>EC2 :8080]

        end

        subgraph BACKEND[Backend Tier]

            DB[(MariaDB<br/>:3306)]

            MC[(Memcached<br/>:11211)]

            RMQ[(RabbitMQ<br/>:5672)]

        end

        R53[Route 53<br/>Private Hosted Zone]

    end

    USER --> ALB

    ALB --> TG

    TG --> T1
    TG --> T2

    T1 --> DB
    T1 --> MC
    T1 --> RMQ

    T2 --> DB
    T2 --> MC
    T2 --> RMQ

    R53 -. DNS .-> DB
    R53 -. DNS .-> MC
    R53 -. DNS .-> RMQ
```

---

# 🧪 Validation Checklist

## Infrastructure

- [x] EC2 instances deployed
- [x] Tomcat 1 deployed
- [x] Tomcat 2 deployed
- [x] MariaDB deployed
- [x] Memcached deployed
- [x] RabbitMQ deployed
- [x] Application Load Balancer configured

## Networking

- [x] Target Group configured for port 8080
- [x] Tomcat Security Group configured
- [x] Backend Security Groups configured
- [x] Internal connectivity tested
- [x] TCP connectivity verified

## DNS

- [x] Route 53 Private Hosted Zone created
- [x] VPC associated with Hosted Zone
- [x] `db01.vprofile` configured
- [x] `mc01.vprofile` configured
- [x] `rmq01.vprofile` configured

## Application

- [x] Application source cloned
- [x] Maven build performed
- [x] WAR generated
- [x] WAR deployed to Tomcat
- [x] Tomcat listening on 8080
- [x] Backend connectivity verified
- [x] ALB configured
- [x] Target health validated

---

# 📊 Technologies Used

| Technology | Role |
|---|---|
| AWS EC2 | Compute |
| AWS VPC | Networking |
| AWS Application Load Balancer | Load Balancing |
| AWS Target Groups | Application Routing |
| AWS Route 53 | Private DNS |
| AWS Security Groups | Network Security |
| Apache Tomcat | Application Server |
| Java | Application Runtime |
| Spring | Application Framework |
| Maven | Build Tool |
| MariaDB | Database |
| Memcached | Caching |
| RabbitMQ | Messaging |
| Linux / RHEL | Server OS |
| Git | Version Control |
| GitHub | Source Control |

---

# 🎯 Key DevOps Skills Demonstrated

This project demonstrates practical experience with:

- AWS EC2
- AWS VPC
- AWS Application Load Balancer
- Target Groups
- Route 53 Private Hosted Zones
- Security Groups
- Linux administration
- Apache Tomcat
- Java / Spring deployment
- Maven
- MariaDB
- Memcached
- RabbitMQ
- DNS troubleshooting
- TCP connectivity troubleshooting
- Application log analysis
- WAR deployment
- Multi-tier architecture
- High availability
- Load balancing
- Service discovery
- Infrastructure troubleshooting

---

# 🧠 DevOps Troubleshooting Mindset

A major objective of this project was learning how to troubleshoot infrastructure systematically instead of changing random configurations.

The approach:

```mermaid
flowchart TD

    A[Problem]

    B[Observe]
    C[Collect Evidence]
    D[Test]
    E[Analyze]
    F[Find Root Cause]
    G[Apply Fix]
    H[Validate]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
```

The core principle:

> **Do not troubleshoot by guessing. Collect evidence, isolate the layer, identify the root cause, then apply the smallest required fix.**

---

# 🔐 Security Considerations

For production environments, the following improvements are recommended:

- Use AWS Secrets Manager for credentials
- Never commit passwords to GitHub
- Use IAM roles instead of long-lived AWS credentials
- Restrict Security Groups using least privilege
- Do not expose MariaDB directly to the Internet
- Do not expose Memcached directly to the Internet
- Do not expose RabbitMQ directly to the Internet
- Enable HTTPS on the ALB
- Use AWS Certificate Manager
- Enable CloudWatch monitoring
- Enable centralized logging
- Rotate credentials regularly
- Keep operating systems and packages updated

---

# 🚀 Future Improvements

The next stage of the project can include:

- [ ] Terraform Infrastructure as Code
- [ ] Jenkins CI/CD
- [ ] GitHub Actions CI/CD
- [ ] Dockerize the application
- [ ] Kubernetes deployment
- [ ] Amazon EKS
- [ ] Helm
- [ ] Prometheus
- [ ] Grafana
- [ ] SonarQube
- [ ] Trivy
- [ ] AWS Secrets Manager
- [ ] HashiCorp Vault
- [ ] HTTPS with ACM
- [ ] Auto Scaling
- [ ] CloudWatch monitoring
- [ ] Centralized logging
- [ ] Infrastructure automation

---

# 🏆 Project Outcome

The final architecture provides:

```text
                    INTERNET
                       │
                       ▼
              ┌─────────────────┐
              │   AWS ALB :80   │
              └────────┬────────┘
                       │
                 TARGET GROUP
                    :8080
                       │
             ┌─────────┴─────────┐
             │                   │
             ▼                   ▼
       ┌───────────┐       ┌───────────┐
       │  Tomcat 1 │       │  Tomcat 2 │
       │   :8080   │       │   :8080   │
       └─────┬─────┘       └─────┬─────┘
             │                   │
             └─────────┬─────────┘
                       │
          ┌────────────┼────────────┐
          │            │            │
          ▼            ▼            ▼
      MariaDB      Memcached     RabbitMQ
       :3306         :11211        :5672
```

The project demonstrates the complete path from:

**User Request → Load Balancer → Application Servers → Database / Cache / Messaging**

while applying real-world DevOps concepts such as:

**Networking → Security → DNS → Deployment → Monitoring → Troubleshooting → High Availability**

---

# 👨‍💻 Author

## Ahmed Younis

**Communication Engineering Graduate | DevOps & Cloud Enthusiast**

### Areas of Interest

- AWS
- DevOps
- Cloud Infrastructure
- Linux
- Docker
- Kubernetes
- CI/CD
- Terraform
- Jenkins
- Monitoring
- Cloud Security
- Infrastructure Automation

---

# ⭐ Project Goal

The goal of this project is to demonstrate how a traditional Java web application can be deployed on AWS using a scalable and modular multi-tier architecture.

The project focuses on:

**Architecture → Networking → Security → Service Discovery → Application Deployment → Troubleshooting → Validation**

> **Build it. Break it. Troubleshoot it. Understand every layer.**
