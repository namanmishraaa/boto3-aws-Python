# boto3-aws-Python

A beginner-friendly repo for learning **Boto3** (the AWS SDK for Python) and building AWS automation scripts.

---

## 🚀 What You'll Learn

- How to install and configure **AWS CLI** and **Boto3**
- Setting up **AWS credentials** securely
- Using Boto3 **clients** and **resources** for AWS services
- Automating common tasks (S3, EC2, IAM, Lambda, and more)
- Best practices for **error handling**, **logging**, and **idempotent scripts**

---

## 🧰 Prerequisites

- Python 3.7+ installed
- AWS account with access keys (Access Key ID + Secret Access Key)
- Basic familiarity with the command line

---

## ⚙️ Setup (Quick Start)

1. **Install AWS CLI**

   - Windows: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html

2. **Configure AWS CLI**

   ```bash
   aws configure
   ```

   Enter your AWS Access Key ID, Secret Access Key, default region (e.g., `us-east-1`), and output format (e.g., `json`).

3. **Install and initialize `uv` (recommended)**

   ```bash
   pip install uv

   # Initialize a project (creates pyproject.toml + uv.toml)
   uv init

   # Add Boto3 and any other dependencies
   uv add boto3

   # Sync creates the virtual environment and installs dependencies
   uv sync
   ```

4. **Run scripts inside the `uv` environment**

   ```bash
   uv run python examples/s3_basic.py
   ```

5. **Keep dependencies locked**

   ```bash
   uv lock
   ```

---

## 🧩 Recommended Project Structure

```
README.md
examples/
  ├─ s3_basic.py
  ├─ ec2_manage.py
  ├─ iam_user.py
  └─ lambda_deploy.py
requirements.txt
```

> Tip: Keep each service example in its own file to make the code easy to follow and re-use.

---

## 🧪 Example: List S3 Buckets (Boto3 Client)

```python
import boto3

s3 = boto3.client("s3")
response = s3.list_buckets()

print("Buckets:")
for b in response.get("Buckets", []):
    print(" -", b["Name"])
```

---

## 📚 Learning Resources

- Boto3 documentation: https://boto3.amazonaws.com/v1/documentation/api/latest/index.html
- AWS SDKs & Tools: https://aws.amazon.com/tools/
- AWS Well-Architected Framework: https://aws.amazon.com/architecture/well-architected/

---

## ✅ Next Steps (Common Automation Ideas)

- Automate S3 backups & lifecycle rules
- Manage EC2 instances (start/stop/reboot)
- Create & rotate IAM access keys
- Deploy Lambda functions programmatically
- Generate reports with CloudWatch logs/metrics

---

## ❤️ Contributing

Feel free to add more example scripts or share automation ideas by creating a PR.
