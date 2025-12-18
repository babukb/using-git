
# DevOps vs CI/CD

## Arch Diagram

<img width="591" height="392" alt="image" src="https://github.com/user-attachments/assets/5082eac0-1ae0-48ac-a910-276aaa6bbd6f" />

## Business / Stakeholder Perspective (High-Level) ##

### Development Team (Dev):

Builds the product (React frontend, Node.js backend, Postgres database).

Their focus is on features, user experience, and innovation.

They push code changes to GitHub.

### Operations Team (Ops):

Ensures the product runs smoothly on infrastructure (Google Cloud VM).

Their focus is on stability, reliability, and performance.

They deploy code from GitHub to production and monitor systems.

### Applying DevOps:

DevOps is about breaking silos between Dev and Ops.

Instead of Dev handing off code and Ops manually deploying, both collaborate through automation, monitoring, and shared responsibility.

Business value: Faster releases, fewer outages, better customer satisfaction.

### CI/CD in Business Terms:

CI (Continuous Integration): Every code change is automatically tested when pushed to GitHub.

CD (Continuous Delivery/Deployment): Approved changes are automatically deployed to the GCE VM without manual intervention.

Business value: Speed + reliability — new features reach customers faster, with lower risk.

### DevOps Processes Involved (Business Lens):

Automation: Reduce manual steps in deployment.

Quality Assurance: Automated testing ensures fewer bugs.

Monitoring & Feedback: Ops shares system health with Dev so issues are fixed quickly.

Continuous Improvement: Teams iterate faster, improving both product and process.

## 🛠️ Solution Architecture Perspective (Technical)
### Development Team (Dev):

Writes code in VS Code (React, Node.js, Postgres).

Pushes code to GitHub.

Responsible for unit tests, integration tests, and code quality.

### Operations Team (Ops):

Manages Google Cloud VM (infrastructure, scaling, monitoring).

Ensures uptime, logging, backups, and security.

### Applying DevOps Technically:

Use Infrastructure as Code (IaC) (Terraform, Ansible, or GCP Deployment Manager) to provision VMs and databases.

Use CI/CD pipelines (GitHub Actions, GitLab CI, Jenkins, or Google Cloud Build).

### Automate deployments:

CI: Run tests on every commit.

CD: Deploy to staging → production automatically.

Add Monitoring & Logging (Stackdriver, Prometheus, Grafana).

Add Secrets Management (Google Secret Manager for DB credentials).

### CI/CD Workflow Example:

1. Developer pushes code to GitHub.
2. GitHub Actions pipeline runs:

- Install dependencies.

- Run unit/integration tests.

- Build React frontend.

- Package Node.js backend.

3. If tests pass → Deploy to GCE VM:

- SSH or use Cloud Build to push artifacts.

- Restart services (PM2, Docker, or Kubernetes).

4. Ops monitors logs and metrics.

### DevOps Processes Involved (Technical Lens):

Version Control: GitHub for source code.

Continuous Integration: Automated builds/tests.

Continuous Delivery/Deployment: Automated release pipeline to GCE VM.

Infrastructure as Code: VM setup scripted, not manual.

Monitoring & Alerting: Cloud-native tools for uptime and performance.

Collaboration: Shared dashboards, feedback loops between Dev and Ops.

✅ Summary:

Business View: DevOps = collaboration + automation → faster, safer releases. CI/CD = automated pipeline delivering value quickly.

Technical View: DevOps = IaC + monitoring + shared responsibility. CI/CD = GitHub Actions (or similar) automating build, test, deploy to GCE VM.

# Roles and Responsibility

<img width="578" height="382" alt="image" src="https://github.com/user-attachments/assets/6075109a-d40b-4f51-852a-660049604652" />

<img width="748" height="402" alt="image" src="https://github.com/user-attachments/assets/d3ad4be6-e55a-43e6-9c49-3abb76c89e8b" />

This diagram helps both technical and business stakeholders understand who does what, which tools are involved, and how DevOps + CI/CD enable smooth, automated delivery.
