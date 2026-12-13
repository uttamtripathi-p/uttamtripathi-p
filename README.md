<h1 align="center">Uttam Tripathi</h1>

<p align="center">
  <b>DevOps & Cloud Engineer</b><br>
  Automating AWS infrastructure and Kubernetes delivery · Multi-cluster monitoring · Incident alerting
</p>

<p align="center">
  <a href="mailto:uttamtripathi2020@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"></a>
  <a href="https://linkedin.com/in/uttam-tripathi"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## 👨‍💻 About

DevOps engineer focused on running Kubernetes on AWS EKS, monitoring and alerting that teams can act on, Infrastructure as Code, and CI/CD pipelines that deploy reliably across environments. I like turning noisy, manual operations into automated, traceable systems.

- 💼 Intern – AI Systems (remote), working on EKS monitoring, alerting and CI/CD
- 🎓 B.Sc. Mathematics, CSJMU Kanpur (2022–2026)
- 🏅 Certified DevOps Engineer Associate, TrainWithShubham
- 🌍 India (IST) · Remote
- 🔎 Open to DevOps, Cloud Engineering, SRE and Platform Engineering roles

---

## 💼 Experience

### Intern – AI Systems · AI-Driven Continuous Cybersecurity Compliance
*Remote · Jul 2026 – Present*

- Built an **incident-numbered alerting pipeline** (`Alertmanager → API Gateway → Lambda (Python) → DynamoDB → Microsoft Teams`): every alert gets a trackable ID, repeat firings are counted, and a resolved notification closes the loop
- Added a **reconciliation CronJob** in every cluster so resolved alerts are not lost when Alertmanager restarts
- Run **Prometheus, Alertmanager and Grafana** (kube-prometheus-stack via Helm) across QA and prod EKS clusters, with per-cluster dashboards for node health, resource usage and kubelet certificate expiry
- Tuned noisy default alert rules and routing so the alerts that reach Teams are actionable
- Manage **Grafana on EC2, Lambda, DynamoDB and load balancers as Terraform IaC**
- Maintain **GitHub Actions CI/CD**: build and push to ECR, then Helm deploy to EKS across separate dev / QA / prod AWS accounts
- Investigated **Fluent Bit memory pressure** on the CloudWatch observability add-on and wrote up recommendations covering impact, action items and cost
- Support **Azure VDI infrastructure** (Terraform, Packer, GitHub Actions) and Microsoft Entra ID access management

### Freelance DevOps & Automation
*Self-employed · 8 months, until Jul 2026*

- Built a **PostHog self-host installer** that automates setup of a self-hosted PostHog instance for a US client
- Prototyped an **AI workflow** for a D2C brand: a Python content engine plus a Telegram reply bot using Gemini

---

## 🛠️ Tech Stack

**Cloud**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

Amazon EKS · EC2 · Lambda · DynamoDB · API Gateway · ECR · CloudWatch · S3 · VPC · IAM

**Containers & Orchestration**

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Monitoring & Observability**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=for-the-badge&logo=amazoncloudwatch&logoColor=white)

**CI/CD & IaC**

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**OS & Scripting**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

---

## 🚀 Featured Projects

| Project | What it shows |
|---|---|
| [kubernetes-projects](https://github.com/uttamtripathi-p/kubernetes-projects) | StatefulSets, HPA, probes, PVCs, Helm and a WordPress + MySQL capstone on Kind |
| [Github-actions](https://github.com/uttamtripathi-p/Github-actions) | Multi-job workflows, secrets, artifacts, dependency caching and reusable components |
| Docker optimization | Image size cut from **1 GB to 120 MB** with multi-stage builds and layer optimization |
| AWS with Terraform | Modular configs for VPC, subnets, security groups, EC2 and S3 |
| Shell automation | Repetitive tasks scripted in Bash and scheduled with cron |

---

## 🎓 Certifications & Education

- **Certified DevOps Engineer Associate**, TrainWithShubham (May 2026), Credential ID `CRD-JKWX83V2`
- **B.Sc. Mathematics**, CSJMU Kanpur (2022–2026)

## 📚 Currently Learning

☁️ Amazon ECS (EKS → ECS migration) · 🔷 Azure DevOps and Azure infrastructure with Terraform · 🔧 Ansible

---

<p align="center"><i>Open to opportunities and conversations around DevOps, Cloud and Kubernetes. Feel free to reach out.</i></p>
