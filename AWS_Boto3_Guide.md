# 🚀 AWS Boto3 & CLI — Complete Setup & Task Guide

> **Author:** Suhas | **Region:** us-east-1 | **Date:** 2026-06-16

---

## 📋 Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Setup: Boto3 & AWS CLI](#setup-boto3--aws-cli)
3. [Task 1 — List S3 Buckets](#task-1--list-s3-buckets)
4. [Task 2 — List EC2 Instances](#task-2--list-ec2-instances)
5. [Task 3 — Stop EC2 Instances](#task-3--stop-ec2-instances)
6. [Task 5 — Start EC2 Instances](#task-5--start-ec2-instances)
7. [Task 6 — Full AWS Inventory](#task-6--full-aws-inventory)
8. [Actual Outputs](#actual-outputs)
9. [IAM Permissions Reference](#iam-permissions-reference)
10. [Troubleshooting](#troubleshooting)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        YOUR LOCAL MACHINE                           │
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────┐  │
│  │   Python 3   │    │  Virtual Env │    │   AWS CLI / Boto3    │  │
│  │  (.venv)     │───▶│  boto3       │───▶│   ~/.aws/credentials │  │
│  └──────────────┘    └──────────────┘    └──────────┬───────────┘  │
└─────────────────────────────────────────────────────┼───────────────┘
                                                       │ HTTPS (443)
                        ┌──────────────────────────────▼───────────────┐
                        │              AWS CLOUD (us-east-1)            │
                        │                                               │
                        │  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
                        │  │   EC2    │  │    S3    │  │    IAM    │  │
                        │  │Instances │  │ Buckets  │  │   Users   │  │
                        │  └──────────┘  └──────────┘  └───────────┘  │
                        │                                               │
                        │  ┌──────────┐  ┌──────────┐  ┌───────────┐  │
                        │  │   VPC    │  │  Lambda  │  │    EBS    │  │
                        │  │ Networks │  │Functions │  │  Volumes  │  │
                        │  └──────────┘  └──────────┘  └───────────┘  │
                        └───────────────────────────────────────────────┘
```

---

## Boto3 Request Flow

```
Python Script
     │
     ▼
boto3.client("ec2", region_name="us-east-1")
     │
     ▼
┌────────────────────────────────┐
│   Credential Resolution Chain  │
│                                │
│  1. Explicit in code           │
│  2. Environment Variables      │
│  3. ~/.aws/credentials file    │
│  4. IAM Role (EC2/Lambda)      │
└──────────────┬─────────────────┘
               │
               ▼
     AWS API Endpoint
  (ec2.us-east-1.amazonaws.com)
               │
               ▼
       JSON Response
               │
               ▼
    Python Dictionary (parsed)
               │
               ▼
      Print / Process Output
```

---

## Setup: Boto3 & AWS CLI

### Step-by-Step Setup Flow

```
  STEP 1          STEP 2          STEP 3          STEP 4
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│  Check   │   │ Install  │   │ Create   │   │ Install  │
│ AWS CLI  │──▶│ Python 3 │──▶│  .venv   │──▶│  boto3   │
│          │   │          │   │          │   │          │
└──────────┘   └──────────┘   └──────────┘   └──────────┘
                                                    │
  STEP 7          STEP 6          STEP 5            ▼
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│   Test   │   │ Verify   │   │Configure │   │   AWS    │
│  Boto3   │◀──│   CLI    │◀──│ AWS CLI  │◀──│ CLI v2   │
│  Script  │   │  Access  │   │          │   │ Install  │
└──────────┘   └──────────┘   └──────────┘   └──────────┘
```

### Windows Commands

```powershell
# Step 1 — Check AWS CLI
aws --version

# Step 2 — Verify Python
python --version
pip --version

# Step 3 — Create virtual environment
cd "C:\Users\suhas\Documents\New project"
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# If PowerShell blocks:
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned

# Step 4 — Install Boto3
python -m pip install --upgrade pip
pip install boto3
python -c "import boto3; print(boto3.__version__)"

# Step 5 — Configure AWS
aws configure
# Enter: Access Key, Secret Key, Region (us-east-1), Format (json)

# Step 6 — Verify
aws configure list
aws sts get-caller-identity

# Step 7 — Test Boto3
python test_boto3.py
```

### AWS Credentials File Locations

```
Windows:
  C:\Users\suhas\.aws\credentials
  C:\Users\suhas\.aws\config

Linux/Mac:
  ~/.aws/credentials
  ~/.aws/config

─────────────────────────────────────
credentials file:
─────────────────────────────────────
[default]
aws_access_key_id     = YOUR_ACCESS_KEY
aws_secret_access_key = YOUR_SECRET_KEY

[dev]
aws_access_key_id     = DEV_ACCESS_KEY
aws_secret_access_key = DEV_SECRET_KEY

─────────────────────────────────────
config file:
─────────────────────────────────────
[default]
region = us-east-1
output = json

[profile dev]
region = us-east-1
output = json
```

---

## Task 1 — List S3 Buckets

### Script: `objectslist.py`

```python
import boto3

s3 = boto3.client("s3", region_name="us-east-1")

response = s3.list_buckets()
print("=" * 45)
print(f"  {'No.':<5} {'Bucket Name':<30} {'Created'}")
print("=" * 45)

for i, bucket in enumerate(response["Buckets"], start=1):
    name    = bucket["Name"]
    created = bucket["CreationDate"].strftime("%Y-%m-%d")
    print(f"  {i:<5} {name:<30} {created}")

print("=" * 45)
print(f"  Total buckets: {len(response['Buckets'])}")
print("=" * 45)
```

### S3 Bucket Structure

```
AWS Account
    │
    └── S3 (Global Service)
            │
            ├── amzn-s3-suhas-01      (Created: 2026-06-13)
            │       └── [objects...]
            │
            └── batch17b-bkt          (Created: 2026-05-23)
                    └── [objects...]
```

---

## Task 2 — List EC2 Instances

### Script: `ec2allrunins.py`

```python
import boto3

ec2 = boto3.client('ec2', region_name='us-east-1')

response = ec2.describe_instances(
    Filters=[{
        'Name': 'instance-state-name',
        'Values': ['running', 'stopped']
    }]
)

print("=" * 70)
print(f"{'Instance ID':<20} {'State':<10} {'Type':<15} {'Name':<20}")
print("=" * 70)

for reservation in response['Reservations']:
    for instance in reservation['Instances']:
        instance_id = instance['InstanceId']
        state       = instance['State']['Name']
        inst_type   = instance['InstanceType']

        name = "N/A"
        for tag in instance.get('Tags', []):
            if tag['Key'] == 'Name':
                name = tag['Value']
                break

        state_display = f"🟢 {state}" if state == 'running' else f"🔴 {state}"
        print(f"{instance_id:<20} {state_display:<20} {inst_type:<15} {name:<20}")

print("=" * 70)
print(f"Total instances: {sum(len(r['Instances']) for r in response['Reservations'])}")
```

### EC2 Instance States

```
  EC2 Instance Lifecycle
  ──────────────────────────────────────────────────────
                    ┌─────────┐
                    │ pending │
                    └────┬────┘
                         │
                         ▼
              ┌──────────────────────┐
              │   🟢  running        │ ◀── Script captures this
              └──┬───────────────────┘
                 │
          stop   │          terminate
                 ▼                 ▼
    ┌────────────────┐    ┌──────────────────┐
    │  🔴  stopped   │    │  ❌ terminated   │
    └────────┬───────┘    └──────────────────┘
             │  ◀── Script captures this
          start
             │
             ▼
    ┌──────────────────────┐
    │   🟢  running        │
    └──────────────────────┘
```

---

## Task 3 — Stop EC2 Instances

### Script: `Ec2stoping.py`

```python
import boto3

REGION = "us-east-1"
ec2    = boto3.client("ec2", region_name=REGION)

response = ec2.describe_instances(
    Filters=[{"Name": "instance-state-name", "Values": ["running"]}]
)

instance_ids = []
for r in response["Reservations"]:
    for i in r["Instances"]:
        instance_ids.append(i["InstanceId"])

confirm = input(f"⚠️  Stop all {len(instance_ids)} instance(s)? Type YES: ")
if confirm.strip().upper() != "YES":
    exit()

ec2.stop_instances(InstanceIds=instance_ids)

waiter = ec2.get_waiter("instance_stopped")
waiter.wait(InstanceIds=instance_ids)

print("✅ All instances stopped successfully!")
```

### Stop Flow

```
  ┌─────────────────────────────────────────────┐
  │           EC2 STOP WORKFLOW                  │
  └─────────────────────────────────────────────┘

  describe_instances(state=running)
              │
              ▼
     Collect Instance IDs
              │
              ▼
     ┌────────────────┐
     │  Confirm: YES? │──── NO ──▶  ❌ Aborted
     └───────┬────────┘
             │ YES
             ▼
     stop_instances(InstanceIds)
             │
             ▼
     waiter: instance_stopped   ◀── Polls every 15s (max 40 attempts)
             │
             ▼
     describe_instances()       ◀── Verify final state
             │
             ▼
     ✅ All Stopped
```

---

## Task 5 — Start EC2 Instances

### Script: `ec2startinst.py`

```python
import boto3

REGION = "us-east-1"
ec2    = boto3.client("ec2", region_name=REGION)

response = ec2.describe_instances(
    Filters=[{"Name": "instance-state-name", "Values": ["stopped"]}]
)

instance_ids = []
for r in response["Reservations"]:
    for i in r["Instances"]:
        instance_ids.append(i["InstanceId"])

confirm = input(f"▶️  Start all {len(instance_ids)} instance(s)? Type YES: ")
if confirm.strip().upper() != "YES":
    exit()

ec2.start_instances(InstanceIds=instance_ids)

waiter = ec2.get_waiter("instance_running")
waiter.wait(InstanceIds=instance_ids)

print("✅ All instances started successfully!")
```

### Start Flow

```
  ┌─────────────────────────────────────────────┐
  │           EC2 START WORKFLOW                 │
  └─────────────────────────────────────────────┘

  describe_instances(state=stopped)
              │
              ▼
     Collect Instance IDs
              │
              ▼
     ┌────────────────┐
     │  Confirm: YES? │──── NO ──▶  ❌ Aborted
     └───────┬────────┘
             │ YES
             ▼
     start_instances(InstanceIds)
             │
             ▼
     waiter: instance_running   ◀── Polls every 15s (max 40 attempts)
             │
             ▼
     describe_instances()       ◀── Get Public IP
             │
             ▼
     ✅ Running | Public IP: 44.214.136.97
```

---

## Task 6 — Full AWS Inventory

### Resources Scanned

```
  ┌─────────────────────────────────────────────────────────┐
  │              AWS INVENTORY SCRIPT                        │
  │                ALL_invetaws.py                           │
  └─────────────────────────────────────────────────────────┘

  boto3 clients created:
  ┌────────────┬────────────┬────────────┬────────────┐
  │  ec2       │  s3        │  iam       │  rds       │
  └────────────┴────────────┴────────────┴────────────┘
  ┌────────────────────────┐
  │  lambda                │
  └────────────────────────┘

  Resources Collected:
  ┌───┬─────────────────────┬────────────────────────────────┐
  │ # │ Service             │ Details                        │
  ├───┼─────────────────────┼────────────────────────────────┤
  │ 1 │ EC2 Instances       │ ID, Name, State, Type, IP      │
  │ 2 │ S3 Buckets          │ Name, Created Date             │
  │ 3 │ IAM Users           │ Username, Created, Last Login  │
  │ 4 │ Security Groups     │ ID, Name, VPC, Description     │
  │ 5 │ VPCs                │ ID, Name, CIDR, State          │
  │ 6 │ RDS Instances       │ ID, Engine, Class, Endpoint    │
  │ 7 │ Lambda Functions    │ Name, Runtime, Memory          │
  │ 8 │ EBS Volumes         │ ID, Size, State, Type, AZ      │
  └───┴─────────────────────┴────────────────────────────────┘
```

### Script: `ALL_invetaws.py`

```python
import boto3

REGION        = "us-east-1"
ec2_client    = boto3.client("ec2",    region_name=REGION)
s3_client     = boto3.client("s3",     region_name=REGION)
iam_client    = boto3.client("iam",    region_name=REGION)
rds_client    = boto3.client("rds",    region_name=REGION)
lambda_client = boto3.client("lambda", region_name=REGION)

def get_tag(tags, key):
    for tag in (tags or []):
        if tag["Key"] == key:
            return tag["Value"]
    return "N/A"

if __name__ == "__main__":
    list_ec2()
    list_s3()
    list_iam_users()
    list_security_groups()
    list_vpcs()
    list_rds()
    list_lambda()
    list_ebs()
```

---

## Actual Outputs

### ✅ S3 Buckets Output

```
=============================================
  No.   Bucket Name                    Created
=============================================
  1     amzn-s3-suhas-01               2026-06-13
  2     batch17b-bkt                   2026-05-23
=============================================
  Total buckets: 2
=============================================
```

### ✅ EC2 Instances Output

```
======================================================================
Instance ID          State      Type            Name
======================================================================
i-016bc8ee902bea72a  🟢 running  t2.micro        Ec2-Mern-APP
======================================================================
Total instances: 1
```

### ✅ Stop EC2 Output

```
📋 Running Instances BEFORE Stop:
=======================================================
  Instance ID : i-016bc8ee902bea72a
  Name        : Ec2-Mern-APP
  State       : running
  Type        : t2.micro
  Private IP  : 10.0.11.75
-------------------------------------------------------
  Total running: 1 instance(s)
=======================================================

⚠️  Stop all 1 instance(s)? Type YES to confirm: Yes
⏳ Stopping instances...

✅ Status AFTER Stop:
=======================================================
  Instance ID : i-016bc8ee902bea72a
  Name        : Ec2-Mern-APP
  State       : stopped
-------------------------------------------------------
✅ All instances stopped successfully!
```

### ✅ Start EC2 Output

```
📋 Stopped Instances BEFORE Start:
=======================================================
  Instance ID : i-016bc8ee902bea72a
  Name        : Ec2-Mern-APP
  State       : stopped
  Type        : t2.micro
  Private IP  : 10.0.11.75
-------------------------------------------------------
  Total stopped: 1 instance(s)
=======================================================

▶️  Start all 1 instance(s)? Type YES to confirm: Yes
⏳ Starting instances...

✅ Status AFTER Start:
=======================================================
  Instance ID : i-016bc8ee902bea72a
  State       : running
  Public IP   : 44.214.136.97
-------------------------------------------------------
✅ All instances started successfully!
```

### ✅ Full Inventory Output

```
===========================================================================
  🌍 AWS Account Inventory  |  Region: us-east-1
===========================================================================

🔹 EC2 Instances
  i-016bc8ee902bea72a   Ec2-Mern-APP   running   t2.micro   10.0.11.75
  Total EC2 Instances: 1

🔹 S3 Buckets
  1   amzn-s3-suhas-01   2026-06-13
  2   batch17b-bkt       2026-05-23
  Total S3 Buckets: 2

🔹 IAM Users
  1   suhasb17   2026-06-13   Never
  Total IAM Users: 1

🔹 Security Groups
  sg-0d2d3da672839b060   default   vpc-0c0d686e46b4448a8
  sg-0fdf8e9237e2d967c   default   vpc-0b05f000aa5900e54
  ... (5 total)
  Total Security Groups: 5

🔹 VPCs
  vpc-0b05f000aa5900e54   N/A                   172.31.0.0/16  True
  vpc-084c77d514b2b9539   VPC-B-Analytics       10.1.0.0/16    False
  vpc-028778f37321300e8   VPC-Demo-vpc          10.0.0.0/16    False
  vpc-0ef7e52e94fe8de50   VPC-C-SharedServices  10.2.0.0/16    False
  vpc-0c0d686e46b4448a8   VPC-A-Application     10.0.0.0/16    False
  Total VPCs: 5

🔹 RDS Instances
  ⚠️  AccessDenied — SCP policy restricts rds:DescribeDBInstances

🔹 Lambda Functions
  new_function                            python3.14   128 MB   2026-06-14
  aws-controltower-NotificationForwarder  python3.13   128 MB   2026-05-12
  Total Lambda Functions: 2

🔹 EBS Volumes
  vol-02f035ddae648c7fa   N/A   8 GB   in-use   gp3   us-east-1a
  Total EBS Volumes: 1

===========================================================================
  ✅ Inventory Complete!
===========================================================================
```

---

## IAM Permissions Reference

```
┌─────────────────────────────────────────────────────┐
│           REQUIRED IAM PERMISSIONS                   │
├──────────────────┬──────────────────────────────────┤
│  Script          │  Permissions Needed               │
├──────────────────┼──────────────────────────────────┤
│  objectslist.py  │  s3:ListAllMyBuckets              │
│  ec2allrunins.py │  ec2:DescribeInstances            │
│  Ec2stoping.py   │  ec2:DescribeInstances            │
│                  │  ec2:StopInstances                │
│  ec2startinst.py │  ec2:DescribeInstances            │
│                  │  ec2:StartInstances               │
│  ALL_invetaws.py │  ec2:Describe*                    │
│                  │  s3:ListAllMyBuckets              │
│                  │  iam:ListUsers                    │
│                  │  rds:DescribeDBInstances          │
│                  │  lambda:ListFunctions             │
└──────────────────┴──────────────────────────────────┘
```

---

## Troubleshooting

### Common Errors & Fixes

```
┌──────────────────────────────────────────────────────────────────┐
│  ERROR                          │  FIX                           │
├─────────────────────────────────┼────────────────────────────────┤
│  ProxyConnectionError           │  os.environ.pop('http_proxy')  │
│  tw-proxy-mum.oraclecorp.com   │  os.environ['NO_PROXY'] =      │
│                                 │  'amazonaws.com'               │
├─────────────────────────────────┼────────────────────────────────┤
│  No such file or directory      │  rm -rf .venv                  │
│  .venv/bin/python               │  python3 -m venv .venv         │
├─────────────────────────────────┼────────────────────────────────┤
│  AccessDenied                   │  Attach IAM policy with        │
│                                 │  required permissions          │
├─────────────────────────────────┼────────────────────────────────┤
│  NoCredentialsError             │  aws configure                 │
│                                 │  or set env variables          │
└─────────────────────────────────┴────────────────────────────────┘
```

### Proxy Fix (add to top of every script)

```python
import os
os.environ.pop('http_proxy',  None)
os.environ.pop('https_proxy', None)
os.environ.pop('HTTP_PROXY',  None)
os.environ.pop('HTTPS_PROXY', None)
os.environ['NO_PROXY'] = 'amazonaws.com,aws.amazon.com,169.254.169.254'
```

---

## Quick Reference Card

```
  ┌─────────────────────────────────────────────────────────┐
  │               BOTO3 QUICK REFERENCE                      │
  ├───────────────────────┬─────────────────────────────────┤
  │  Activate venv        │  source .venv/bin/activate      │
  │  Install boto3        │  pip install boto3              │
  │  Configure AWS        │  aws configure                  │
  │  Verify identity      │  aws sts get-caller-identity    │
  │  List S3              │  python objectslist.py          │
  │  List EC2             │  python ec2allrunins.py         │
  │  Stop EC2             │  python Ec2stoping.py           │
  │  Start EC2            │  python ec2startinst.py         │
  │  Full Inventory       │  python ALL_invetaws.py         │
  └───────────────────────┴─────────────────────────────────┘
```

---

*Generated with Boto3 | AWS Region: us-east-1 | Account: suhasb17*
