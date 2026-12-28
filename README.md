<p align="center">
  <a href="https://www.linkedin.com/in/temesgen-meri"><img src="assets/header.png" width="100%" alt="Temesgen Meri, moving into Cloud and DevOps Engineering. Fifteen years of Tier-3 problem solving, now building on AWS."/></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/temesgen-meri"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:Temesgen.meri7@gmail.com"><img src="https://img.shields.io/badge/Email-Get%20in%20touch-B894FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://medium.com/@teme_24"><img src="https://img.shields.io/badge/Medium-Read%20my%20articles-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"/></a>
</p>

## 👋 About me

For fifteen years I owned **Tier-3 escalations at Bell Canada**, finding root causes for the problems everyone else had passed up. Now I build cloud infrastructure the same way: **everything as code, everything tested, nothing guessed.**

I hold a **Postgraduate Certificate in Cloud Computing** (George Brown Polytechnic), **AWS Certified Cloud Practitioner** and **Azure Fundamentals**, and I back them with hands-on projects in Terraform, GitHub Actions, Docker and Amazon Bedrock.

I'm looking for **Cloud Engineer, DevOps, Cloud Support, Cloud Administrator and Infrastructure Engineer** roles in the Greater Toronto Area or remote.

<p align="center">
  <img src="assets/stats.png" width="100%" alt="$89K saved a year, 30% higher CSAT, 20 to 25% shorter hold times, 50 to 60 Tier-3 cases a week"/>
</p>

## ☁️ What I've built

Four projects on AWS, each with how it works.

### 1. AWS Cost-Saver Pipeline
Stops development servers every weekday at 5:00 PM EST so nobody pays for idle compute. The whole stack rebuilds with one `terraform apply`.

```mermaid
flowchart LR
    A["EventBridge<br/>cron, weekdays 5 PM EST"] --> B["Lambda<br/>Python + Boto3"]
    B --> C["EC2 instances<br/>tag AutoStop = true"]
    C --> D(["Instances stopped"])
    T["Terraform"] -.provisions.-> A
    T -.provisions.-> B
    T -.provisions.-> C
```

`Terraform` · `Lambda` · `EventBridge` · `Python` · [View code](https://github.com/tmeri26/aws-cost-saver)

### 2. Three-Tier AWS Environment
A multi-AZ environment defined entirely in Terraform: network, load balancing, auto scaling, database, DNS and email alerts.

```mermaid
flowchart LR
    U(["Users"]) --> R53["Route 53"]
    R53 --> ALB
    subgraph VPC["VPC, two Availability Zones"]
        subgraph PUB["Public subnets"]
            ALB["Application<br/>Load Balancer"]
            NAT["NAT gateway"]
        end
        subgraph APP["Private app subnets"]
            ASG["Auto Scaling group<br/>EC2 web servers"]
        end
        subgraph DATA["Private data subnets"]
            DB[("RDS database")]
        end
        ALB --> ASG --> DB
        ASG -.outbound.-> NAT
    end
    SNS["SNS email alerts"]
```

`Terraform` · `VPC` · `ALB` · `Auto Scaling` · `RDS` · `Route 53` · `SNS` · [View code](https://github.com/tmeri26/terraform-projects)

### 3. AWS Cost and Compliance Optimizer
Brings governance into the pipeline: every push and pull request is format-checked, validated and security-scanned before it can reach AWS. A Python script reports cost-saving opportunities and compliance gaps.

```mermaid
flowchart LR
    A["Push or pull request"] --> B["GitHub Actions"]
    B --> C["terraform fmt<br/>and validate"]
    C --> D["Checkov<br/>policy-as-code scan"]
    P["audit.py<br/>Python script"] --> R(["Cost and compliance<br/>report"])
```

`Terraform` · `GitHub Actions` · `Checkov` · `Python` · [View code](https://github.com/tmeri26/aws-cost-compliance-optimizer)

### 4. CI/CD Pipeline
Catches defects before release: every push and pull request is linted and tested, and the Docker image is built.

```mermaid
flowchart LR
    A["Push or pull request"] --> B["GitHub Actions"]
    B --> C["flake8 lint"]
    C --> D["Pytest"]
    D --> E["Docker build"]
```

`GitHub Actions` · `Python` · `Flake8` · `Pytest` · `Docker` · [View code](https://github.com/tmeri26/github-actions-ci-cd-pipeline)

More code: [all repositories](https://github.com/tmeri26?tab=repositories)

## 🤖 AI agents

- **Amazon Bedrock agent** (AWS BeSA Agentic AI Program, 2026): a weather-lookup agent that returns city-specific answers in about 3 seconds across 15 validated queries, using a Lambda action group, scoped IAM permissions and CloudWatch monitoring
- **Gemini agentic assistant** (Google Developer Program, 2026): chooses the right Google Workspace tool and chains Drive and calendar calls over OAuth to look up documents and book appointments

## 💼 Experience

### 📞 Bell Canada · Toronto
*Oct 2010 – Sep 2025*

**Senior Case Manager** · Oct 2012 – Sep 2025
- **Owned the Tier-3 escalation queue**, closing **50–60 cases a week** across CRM, billing, dispatch and shipment platforms, ahead of AHT, FCR and Not-Ready targets
- **Improved CSAT by 30%** and **cut hold times by 20–25%** with a redesigned L2-to-L3 escalation path built from call-tracker data
- **Helped design the Max-Plus agent-resolution platform** as business SME, writing KPI requirements and logging defects, which enabled email integration and cut handling time per agent by **20–25%**
- **Traced a recurring return-label defect** through call patterns and drove the developer fix, saving Bell ExpressVu **$89K a year**

**Technical Support Specialist** · Oct 2010 – Sep 2012
- **Lifted first-call resolution by 40%** in year one by handling about 25 Tier-3 escalations a day
- **Avoided 20% of technician dispatches** by co-writing a troubleshooting framework adopted by 10 agents
- **Reduced repeat escalations** by turning live escalation patterns into reusable coaching guidance

### 🎓 AWS Cloud Engineering Bootcamp · LinkedLines
*Aug 2020 – Jul 2021 · Training projects in a 15-person team*

- **Built EC2, VPC, S3 and IAM resources** from Terraform and CloudFormation templates, verified by repeated teardown and redeploy
- **Designed multi-tier VPCs** with public and private subnets, keeping RDS private behind public-facing application servers
- **Applied least-privilege IAM** with groups and scoped roles, closed public S3 exposure and narrowed security groups to ports 22, 80 and 443

### 🙌 DevOps Team Member (volunteer) · The Peoples Church
*May 2023 – Apr 2024*

- **Worked on securing a website used by 4,000+ subscribers** with Let's Encrypt SSL/TLS certificates that configured and renewed
- **Ran a volunteer DevOps team** from a Trello board, with runbooks for updates, certificate upkeep and handoffs

## 🛠️ Skills and tools

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,azure,terraform,kubernetes,docker,githubactions,jenkins,prometheus,grafana,py,bash,linux,git&perline=13" alt="AWS, Azure, Terraform, Kubernetes, Docker, GitHub Actions, Jenkins, Prometheus, Grafana, Python, Bash, Linux, Git"/>
</p>
<p align="center">Also CloudFormation, Checkov, Boto3, CloudWatch, Amazon Bedrock, IAM least privilege and SSL/TLS</p>

## ✍️ Writing

I write step-by-step guides on [Medium](https://medium.com/@teme_24) covering Terraform, Docker, Kubernetes ConfigMaps, AWS ECR, Lambda with SQS, DynamoDB with Boto3 and Auto Scaling.

## 🎓 Certifications and education

- **AWS Certified Cloud Practitioner**, Amazon Web Services
- **Microsoft Certified: Azure Fundamentals**, Microsoft
- **Postgraduate Certificate, Cloud Computing**, George Brown Polytechnic, Toronto, 2026
- **DevOps Engineer Bootcamp**, Level Up in Tech, 2022 – 2023
- **Bachelor's Degree, Computer Management**, University of Pune (WES evaluated in Toronto, ON. Canada)

## 🤝 Let's connect

I'm looking at Cloud Engineer, DevOps Engineer, Cloud Support Engineer, Cloud Administrator and Infrastructure Engineer roles. If your team is hiring, message me on [LinkedIn](https://www.linkedin.com/in/temesgen-meri) or write to [Temesgen.meri7@gmail.com](mailto:Temesgen.meri7@gmail.com).
