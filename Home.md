*Copy and paste this into the **Home** page of your GitHub Wiki. It includes a workflow diagram.*

```markdown
# Welcome to the AppDynamics SLO Reporter Wiki

This documentation covers the installation, configuration, and operation of the **AppDynamics SLO & Availability Reporter**.

## 📊 Workflow Overview

```mermaid
graph TD
    A[Cron Job / User] -->|Trigger| B(appd_slo_reporter.py)
    B -->|Auth Request| C{AppDynamics Controller}
    C -->|Token| B
    B -->|Fetch Metrics| C
    B -->|Process Data| D[Calculate SLOs & Error Budget]
    D -->|Generate Charts| E[Matplotlib PNGs]
    E -->|Embed Images| F[HTML Report]
    F -->|SMTP Send| G[Email Inbox]