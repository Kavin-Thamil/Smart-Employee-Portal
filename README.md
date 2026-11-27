# Smart Employee Portal

A cloud-based employee and document management platform built with Python, Flask and AWS.

Smart Employee Portal provides a platform for managing employee records and documents, with authentication, role-based access control and an AWS-hosted infrastructure.

---

### Features

- **Authentication:** Secure employee login, session handling and portal access.
- **Document Management:** Upload, retrieve and manage employee documents with role-based permissions.
- **Employee Management:** CRUD operations for employee records and administrative workflows.
- **Cloud Infrastructure:** Application deployment using Amazon EC2 within a custom Virtual Private Cloud (VPC).
- **Load Balancing:** Application Load Balancer (ALB) for distributing incoming traffic.
- **Cloud Storage:** Amazon S3 for document storage with IAM-based access permissions.
- **Database Management:** Amazon RDS (MySQL) for managed relational data storage.
- **Monitoring & Alerts:** CloudWatch for infrastructure monitoring and SNS for automated notifications.

---

### Tech Stack

**Backend:** Python, Flask, Flask-SQLAlchemy, Gunicorn

**Frontend:** HTML5, CSS3, Bootstrap 5

**Database:** MySQL, Amazon RDS

**Cloud Infrastructure:** Amazon EC2, VPC, ALB, S3, IAM, CloudWatch, SNS

**Environment & Tools:** Linux, python-dotenv, Git

---

### Architecture

```text
                  Client / Browser
                         |
                         v
              Application Load Balancer
                         |
             +-----------+-----------+
             |                       |
             v                       v
       Flask Application        Amazon RDS
       EC2 Instance             MySQL Database
             |
       +-----+------+
       |            |
       v            v
   Amazon S3    CloudWatch
   Documents        |
                    v
                  Amazon SNS
               Notifications
```

---

### Getting Started

#### Prerequisites

- Python 3.10+
- MySQL Server
- Git
- AWS Account (for S3 and RDS integration when testing cloud features locally)

#### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Kavin-Thamil/Smart-Employee-Portal.git
cd Smart-Employee-Portal
```

**2. Create a virtual environment**

```bash
python -m venv venv
```

Activate it:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Configure environment variables**

Create a `.env` file in the project root:

```env
SECRET_KEY=your_secret_key
FLASK_ENV=development

DB_HOST=127.0.0.1
DB_USER=root
DB_PASSWORD=your_local_db_password
DB_NAME=employee_portal_db

AWS_REGION=ap-south-1
S3_BUCKET_NAME=your-s3-bucket
```

**5. Start the development server**

```bash
python app.py
```

Open http://127.0.0.1:5000/ in your browser.

---

### What I Learned

- Working with AWS services to deploy and manage a web application.
- Configuring VPC networking, subnets and security groups.
- Implementing role-based access control and secure document management.
- Integrating Amazon S3 for document storage and Amazon RDS for database management.
- Configuring application load balancing and Linux-based deployment.
- Monitoring infrastructure with CloudWatch and automating alerts through SNS.
- Managing application configuration and credentials through environment variables and IAM roles.

---

### Author

**Kavin Thamil A**

[GitHub](https://github.com/Kavin-Thamil) · [LinkedIn](https://linkedin.com/in/kavinthamil) · [Email](mailto:kavinthamil01@gmail.com)
