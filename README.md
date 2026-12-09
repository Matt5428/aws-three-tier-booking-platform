# High-Availability AWS Three-Tier Web Architecture

## 1. Project Overview & Problem Statement

Online reservation and scheduling platforms face a distinct operational challenge: transforming manual, bottleneck-prone booking workflows into a reliable self-service web portal capable of handling sharp traffic spikes without double-booking inventory.

This repository presents a fault-tolerant, scalable **AWS Three-Tier Architecture** designed for a multi-location online booking platform. The design prioritizes zero-trust network isolation, elastic compute scaling, and strict transactional integrity for customer personally identifiable information (PII) and live time-slot inventory.

<img width="1462" height="1531" alt="圖片" src="https://github.com/user-attachments/assets/aa831b3d-4a66-452e-854e-1502e149f970" />

## 2. Architectural Requirements

- **Elastic Scalability.** Traffic remains low overnight and steady during afternoons, with predictable 5x surges between 7:30 AM and 9:00 AM when daily reservation slots open. Compute resources must scale automatically without manual intervention.

- **High Availability.** The platform must maintain uninterrupted uptime and prevent data loss during single Availability Zone (AZ) disruptions.

- **Defense-in-Depth Security.** Backend application servers and database instances must remain completely isolated from the public internet, enforcing strict tier-to-tier firewall rules.

- **Transactional Integrity.** Concurrent user requests must never result in double-booked time slots, requiring ACID-compliant relational storage.

## 3. Architecture Breakdown & Service Justifications

### Network Foundation (Custom VPC)

- **Multi-AZ Topology.** Deployed across two Availability Zones (us-east-1a and us-east-1b) to eliminate single points of failure.

- **Subnet Segmentation.** Partitioned into six subnets: two Public Subnets (Load Balancers and NAT Gateways), two Private Application Subnets (compute tier), and two Isolated Database Subnets (zero internet routing).

### Presentation Tier (Edge & Routing)

- **Amazon S3 & CloudFront.** Hosts static frontend assets on S3 and distributes them globally via CloudFront with HTTPS encryption, reducing latency and offloading static traffic from backend servers.

- **Application Load Balancer (ALB).** Resides in the Public Subnets to terminate TLS connections, perform health checks, and distribute incoming API requests evenly across healthy backend instances.

### Application Tier (Compute & Business Logic)

- **Amazon EC2 & Auto Scaling Group (ASG).** Runs stateless REST API servers inside Private Application Subnets. Target-tracking scaling policies automatically provision additional instances when average CPU utilization exceeds 60% during morning booking spikes.

- **Security Group Chaining.** Application instances accept inbound traffic exclusively from the ALB Security Group, blocking all direct external access.

### Data Tier (Persistent Storage)

- **Amazon RDS (PostgreSQL Multi-AZ).** Deployed within Isolated Database Subnets to ensure ACID compliance and prevent race conditions during concurrent bookings. Synchronous standby replication across Availability Zones enables automatic failover in under 60 seconds.

- **Database Isolation.** The RDS Security Group restricts inbound port 5432 access solely to the Application Tier Security Group.

## 4. Key Architectural Trade-Offs

- **Amazon RDS over Amazon DynamoDB.** While DynamoDB offers lower operational overhead, a relational engine was selected to enforce strict foreign-key constraints and ACID transactions required to prevent double-booking inventory.

- **EC2 Auto Scaling over AWS Lambda.** Because morning traffic surges are predictable and sustained for 90-minute windows, pre-warmed EC2 instances behind an ALB provide consistent latency and predictable cost without cold-start penalties.

## 5. Implementation Roadmap

- Define system requirements and operational constraints
- Design Multi-AZ three-tier network and security architecture
- Provision VPC, subnets, and security groups via Terraform
- Deploy backend API and verify RDS Multi-AZ failover behavior

## 6. Design Considerations & Future Improvements

The architecture diagram shows the baseline design. The items below are planned refinements that extend it without changing the core three-tier structure.

### Scaling for the Morning Surge

Target-tracking on CPU reacts after load has already risen. Because the 7:30 AM surge is predictable, **scheduled scaling** can be added to bring capacity up shortly before the booking window opens, with target tracking remaining in place to handle anything beyond the forecast.

### Preventing Double Booking

RDS provides ACID-compliant storage, but correctness also depends on how the application uses it:

- **Database constraints.** A unique constraint on location and time slot ensures the database rejects a second booking for the same slot, even if two requests arrive at the same moment.
- **Transactions and row locking.** Booking logic should run inside a transaction, using row-level locking where needed.
- **Optional SQS FIFO queue.** Booking requests can be placed on an SQS FIFO queue, using the time slot as the message group ID so that requests for the same slot are processed one at a time and in order. FIFO deduplication also prevents a retried or double-submitted request from being processed twice. The queue additionally buffers the morning surge, so workers write to RDS at a steady rate.

The queue does not replace the database as the source of truth. Workers should be idempotent, and the unique constraint remains the final safeguard.

**Trade-off:** a queue makes booking asynchronous. The API would need a way to report the outcome, such as a status endpoint or a notification, including the case where the slot has already been taken. It also adds a worker process and a dead-letter queue for failed messages.

### Security Hardening

The current design focuses on network isolation. Further layers could include:

- Encryption at rest for the database
- Secrets management for database credentials
- A web application firewall in front of the edge tier
- Centralized monitoring and logging

### Operational Improvements

- DNS and certificate management
- Automated database backups
- Caching or read replicas for read-heavy traffic
- Confirming the RDS failover time through testing, since the under-60-seconds figure is a target to be validated during the failover verification step in the roadmap
