Welcome to the appd-slo-reporting wiki!
Configuration
Clone the repository:

Bash

git clone [https://github.com/khalidrehan/appd-slo-reporting.git](https://github.com/khalidrehan/appd-slo-reporting.git)
cd appd-slo-reporting
Edit appd_slo_reporter.py to set your environment details:

AppDynamics Connection:

Python

CONTROLLER_URL = "[https://your-controller.saas.appdynamics.com](https://your-controller.saas.appdynamics.com)"
ACCOUNT_NAME = "customer1"
CLIENT_NAME = "api-client"
# Best Practice: Use os.getenv("APPD_SECRET") instead of hardcoding
Target Tiers: Define which tiers require redundancy checks (e.g., must have 2+ nodes).

Python

TIME_BASED_CONFIG = {
    "EST": {"tier": "*", "threshold": 2},
    "Camunda": {"tier": "*", "threshold": 1}
}
Email Settings: Update SMTP_SERVER, SMTP_USER, and EMAIL_TO.

🏃 Usage
Run the script manually to generate an immediate report:

Bash

python3 appd_slo_reporter.py
Automation (Cron)
To schedule the report for every morning at 8:00 AM:

Bash

0 8 * * * /usr/bin/python3 /path/to/appd-slo-reporting/appd_slo_reporter.py >> /var/log/slo_r