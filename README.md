# Hi, I'm Deepak Pun 👋

**Full-Stack Developer and Cloud / DevOps Engineer** based in Maryland, USA.
Focused on what happens *after* `git push`, building, containerizing, automating, and deploying resilient cloud infrastructure.

🌐 **Portfolio and Interactive Resume:** [deepakpun.com](https://deepakpun.com) ([View Resume](https://deepakpun.com/resume))
🚀 **Live Microservices Lab:** [labs.deepakpun.com](https://labs.deepakpun.com)
📝 **Technical Notes and Homelab Logs:** [notes.deepakpun.com](https://notes.deepakpun.com)
💼 **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/mrpun)

***

### 🏗 Featured Architecture: SnipScale URL Shortener (`https://labs.deepakpun.com`)

A containerized URL shortener microservices application deployed on a DigitalOcean Linux Droplet with automated GitHub Actions CI/CD, Vitest/Supertest integration checks, Nginx SSL/TLS reverse proxy, and health checks.

```text
                        ┌───────────────────────────────┐
                        │         Public Internet       │
                        └───────────────┬───────────────┘
                                        │ HTTPS (443)
                                        ▼
                        ┌───────────────────────────────┐
                        │  Nginx Reverse Proxy (SSL/TLS)│
                        └───────┬───────────────┬───────┘
                                │               │
                         /        │        /api/  │
                         ▼        ▼               ▼
               ┌─────────────────┐     ┌─────────────────┐
               │  Next.js Client │     │ Express Core API│
               │  (Create Links) │     │ (Shorten and    │
               │  (TypeScript)   │     │  Redirect)      │
               └─────────────────┘     └────────┬────────┘
                                                │
                                                ▼
                                      ┌─────────────────┐
                                      │     MongoDB     │
                                      │ (Links Store)   │
                                      └─────────────────┘
```

***

### 🚀 Highlighted Projects

| Project | Architecture and Highlights | Links |
| :--- | :--- | :--- |
| **SnipScale URL Shortener** *(Capstone 01)* | Decoupled microservices (**Next.js**, **Express**, **MongoDB**) orchestrated with **Docker Compose**. Creates short links, stores mappings, and redirects with health checks. Automated **GitHub Actions** CI/CD with **Vitest and Supertest** API checks, **Nginx** reverse proxy, and health checks. | [Live App](https://labs.deepakpun.com) • [Repo](https://github.com/DeepakPun/labs.deepakpun.com) |
| **Serverless Full-Stack** *(Capstone 02)* | Serverless **Express** API on **AWS Lambda** + **API Gateway (HTTP API)** with least-privilege **IAM**. Private **S3** React frontend served via **CloudFront (OAC)** and custom edge rewrite function, **AWS Amplify** CI/CD, and $0.00 FinOps teardown. | [Architecture Notes](https://notes.deepakpun.com/notes/en/aws-serverless-fullstack/) |
| **Tech Notes** | Fast, minimal static Markdown knowledge base documenting cloud setups, and troubleshooting logs with **bilingual (English and Nepali) i18n routing**, built with **Astro** and deployed via **Vercel**. | [Live Site](https://notes.deepakpun.com/) • [Repo](https://github.com/DeepakPun/noted.deepakpun.com) |
| **Portfolio Hub** | Central `whoami`-style developer hub and interactive Next.js resume component with built-in PDF preview/download, routed via **AWS Route 53**. | [Live Site](https://deepakpun.com) • [Repo](https://github.com/DeepakPun/deepakpun.com) |

***

### 🛠 Technical Stack

* **Cloud and DevOps:** Docker, Docker Compose, GitHub Actions (CI/CD), AWS (EC2, S3, Lambda, API Gateway, CloudFront, Route 53, IAM, Amplify, CloudWatch), DigitalOcean, Nginx, Linux CLI
* **Testing:** Vitest, Supertest
* **Frontend:** TypeScript, JavaScript (ES6+), Next.js, React, Astro, Tailwind CSS, HTML5/CSS3
* **Backend and Data:** Node.js, Express.js, REST APIs, MongoDB, Git / GitHub

***

### 🎯 Current Focus
* Preparing for the **AWS Certified Solutions Architect - Associate (SAA-C03)** certification.
* Open to **Entry-Level Full-Stack Developer**, **Junior DevOps Engineer**, and **Cloud Engineering** roles (Remote or Baltimore / Washington D.C. metro area).
