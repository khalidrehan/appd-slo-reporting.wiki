# AppDynamics SLO & Availability Reporter

A Python-based observability tool that bridges the gap between raw AppDynamics metrics and actionable business intelligence.

This tool automatically connects to the AppDynamics Controller API to calculate key Service Level Indicators (Availability, Latency, Error Budgets), assesses Infrastructure Health (Node counts), and delivers a consolidated, visually rich HTML report directly to your inbox.

## 🚀 Key Features

* **Automated Reporting:** Eliminates the need to log in to the Controller by delivering critical health metrics via email daily.
* **Dual-View Analysis:**
    * **Tactical:** Detailed breakdown of the last 24 hours for immediate troubleshooting.
    * **Strategic:** Aggregated 7-day view to identify long-term trends and stability issues.
* **SLO Tracking:**
    * **Availability:** Validates if request success rates meet the 99.0% target.
    * **Latency:** Checks if average response times stay under the 1000ms threshold.
    * **Error Budget:** Calculates the "burn rate" of allowed errors to prevent SLA violations.
* **Infrastructure Health:** Monitors specific application tiers to ensure the required minimum number of active nodes are online.
* **Visual Trends:** Generates and embeds PNG charts using `matplotlib` to visualize Error Budget, Availability, and Node Counts over time.

## 📂 Project Structure

```text
appd-slo-reporting/
├── appd_slo_reporter.py    # Main logic script
├── requirements.txt        # Python dependencies
├── .env.example            # Template for environment variables
├── .gitignore              # Git ignore file (Crucial for security)
└── README.md               # This documentation
🛠️ Prerequisites
Python 3.6+

AppDynamics Controller Access (API Client ID & Secret)

SMTP Server Access (Office365 or similar)

⚙️ Installation & Setup
1. Clone the repository
Bash

git clone [https://github.com/khalidrehan/appd-slo-reporting.git](https://github.com/khalidrehan/appd-slo-reporting.git)
cd appd-slo-reporting
2. Install Dependencies
Create a requirements.txt file with the following content:

Plaintext

requests==2.31.0
matplotlib==3.8.2
python-dotenv==1.0.0
Then install them:

Bash

pip install -r requirements.txt
3. Security Setup (.gitignore & .env)
Step A: Configure .gitignore To prevent leaking credentials, create a .gitignore file:

Plaintext

__pycache__/
*.pyc
.env
.DS_Store
*.log
output_charts/
Step B: Configure Environment Variables Create a .env file to store your secrets (do not commit this file):

Ini, TOML

# AppDynamics Credentials
APPD_SECRET=your_client_secret_here_12345

# SMTP Credentials
SMTP_PASSWORD=your_email_password_here
4. Configure the Script
Edit appd_slo_reporter.py to reference these variables and set your topology.

AppDynamics Connection:

Python

import os
from dotenv import load_dotenv

load_dotenv() # Load environment variables

CONTROLLER_URL = "[https://your-controller.saas.appdynamics.com](https://your-controller.saas.appdynamics.com)"
ACCOUNT_NAME = "customer1"
CLIENT_NAME = "api-client"
CLIENT_SECRET = os.getenv("APPD_SECRET") 
Target Tiers: Define which tiers require redundancy checks.

Python

TIME_BASED_CONFIG = {
    "EST": {"tier": "*", "threshold": 2},
    "Camunda": {"tier": "*", "threshold": 1}
}
Email Settings: Update SMTP_SERVER, SMTP_USER, and EMAIL_TO. Ensure SMTP_PASS is pulled from os.getenv("SMTP_PASSWORD").

🏃 Usage
Manual Execution
Run the script manually to generate an immediate report:

Bash

python3 appd_slo_reporter.py
Automation (Cron)
To schedule the report for every morning at 8:00 AM:

Bash

0 8 * * * /usr/bin/python3 /path/to/appd-slo-reporting/appd_slo_reporter.py >> /var/log/slo_report.log 2>&1
🔐 Security Note
CRITICAL: Never commit your CLIENT_SECRET or SMTP passwords directly to a public repository. Always use the .env method described above.