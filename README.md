<div align="center">

# 🚀 StackPilot

### A trek-booking website that **updates itself** and **stays online** even if a server fails

*Three-Tier Application · Automated CI/CD · VPC · Load Balancer · Auto Scaling · Docker · Jenkins · MySQL · Grafana*

<br>

![AWS](https://img.shields.io/badge/AWS-VPC%20%7C%20EC2-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Load Balancer](https://img.shields.io/badge/Application-Load%20Balancer-8C4FFF?style=for-the-badge&logo=amazonaws&logoColor=white)
![Auto Scaling](https://img.shields.io/badge/Auto%20Scaling-2%20Servers-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Webhooks-181717?style=for-the-badge&logo=github&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-Monitoring-F46800?style=for-the-badge&logo=grafana&logoColor=white)

<br>

<img src="docs/images/13-website-home.gif" alt="ExploreWithUs website demo" width="85%">

</div>

---

## 📌 In One Sentence

**Push your code to GitHub, and a robot builds it, tests it and publishes it on the cloud in about 50 seconds, behind a load balancer and an Auto Scaling group that keep the website running even when a server breaks.**

---

## 🧒 What Is This? (No Tech Knowledge Needed)

Imagine a restaurant. Two things can go wrong:

1. **Every recipe change is slow.** Someone has to walk to the kitchen, stop the old dish, cook the new one and taste it.
2. **One cook is not enough.** If the only cook falls sick, the restaurant closes.

**StackPilot fixes both.**

| Problem | StackPilot's answer | Everyday comparison |
|---|---|---|
| Updating is slow and manual | **CI/CD** with GitHub and Jenkins | A kitchen assistant who follows a written checklist every time the recipe changes |
| One server can fail | **Two servers** in two separate data centres | Two cooks in two kitchens |
| Visitors need one address | A **load balancer** | A receptionist who seats every guest at a free table |
| Someone must replace a broken server | An **Auto Scaling group** | A manager who hires a new cook the moment one leaves |
| Everything should be separate and safe | A private network (**VPC**) | A fenced plot of land with its own gates |

The example app is **ExploreWithUs**, a website where people browse treks across Maharashtra and book a spot.

---

## ✨ Features

- 🥾 **Trek booking website**: browse treks, see difficulty, date and price, and book in a pop-up form
- 🗄️ **Real database**: every booking is stored permanently in MySQL
- 🤖 **Fully automated deployment**: GitHub → Jenkins → Docker, triggered by one `git push`
- ✅ **Built-in health check**: a broken release is caught right after deploying
- 🌐 **One stable web address**: an Application Load Balancer is the single front door
- 🛡️ **Self-healing servers**: an Auto Scaling group keeps 2 healthy servers running across 2 zones
- 🔒 **Private network**: everything sits inside its own VPC
- 📊 **Live server monitoring**: a Grafana dashboard shows the server's health

---

## 🧱 How the Website Is Built: The Three Tiers

A **three-tier application** splits a website into three layers, like a shop.

| Tier | Shop comparison | In this project | Folder |
|---|---|---|---|
| **1. Presentation** | The shop window customers see | Web pages with trek cards and the booking form | `frontend/` |
| **2. Application** | The staff who take your order | Receives a booking, works out the price, talks to the database | `backend/` |
| **3. Data** | The storage room and register | MySQL database `explorewithus` with tables `treks` and `bookings` | `database/` |

Why split it? Each layer can be fixed or improved without breaking the others, and the database can stay **private**.

---

## 🗺️ The Big Picture

```mermaid
flowchart TB
    subgraph CICD["🤖 Automatic delivery (CI/CD)"]
        direction LR
        Dev["👩‍💻 Developer<br/>git push"] --> GH["🐙 GitHub"]
        GH -- "🔔 webhook" --> J["🤖 Jenkins<br/>port 8080"]
        J --> P1["Git Checkout"] --> P2["Verify Compose"] --> P3["Build and Deploy"] --> P4["Health Check"]
    end

    subgraph AWS["☁️ AWS, inside our own VPC"]
        direction TB
        User["🧑 Visitor"] --> ALB["⚖️ Application Load Balancer<br/>StackPilot-ALB<br/>one fixed web address"]
        ALB --> S1["🖥️ Server 1<br/>zone ap-south-1a"]
        ALB --> S2["🖥️ Server 2<br/>zone ap-south-1b"]
        ASG["🛡️ Auto Scaling group<br/>StackPilot-ASG<br/>keeps 2 healthy servers"] -. "launches and replaces" .-> S1
        ASG -. "launches and replaces" .-> S2
    end

    NE["📡 node-exporter<br/>port 9100"] --> G["📊 Grafana<br/>port 3000"]
```

---

## 🧰 Tech Stack

| Purpose | Tool | Simple meaning |
|---|---|---|
| Private network | **AWS VPC** | Your own fenced plot inside AWS |
| Front door | **Application Load Balancer** | One web address that shares visitors between servers |
| Server manager | **Auto Scaling group** + **Launch template** | Keeps the right number of identical servers running |
| Servers | **AWS EC2** (Ubuntu) | Computers rented from Amazon, always on |
| Code storage | **GitHub** | An online locker for the code, with full history |
| Automation | **Jenkins** | The robot that follows the checklist |
| Packaging | **Docker** and **Docker Compose** | Sealed lunchboxes, started together by one sheet |
| Database | **MySQL 8.0** | The digital register of bookings |
| Monitoring | **Grafana** and **node-exporter** | A dashboard of the server's vital signs |

---

## 🏗️ The AWS Building Blocks in Plain English

| Block | In this project | What it does for you |
|---|---|---|
| **VPC** | `StackPilot-VPC-vpc` | Keeps StackPilot in its own private network, separate from everything else |
| **Availability Zone** | `ap-south-1a` and `ap-south-1b` | Two separate data-centre buildings. If one fails, the other keeps working |
| **Load balancer** | `StackPilot-ALB` (internet-facing, application type) | Receives every visitor and sends each to a healthy server |
| **DNS name** | `StackPilot-ALB-…ap-south-1.elb.amazonaws.com` | The one web address. It never changes, even when servers are replaced |
| **Launch template** | `StackPilot-Launch-Template` | A saved blueprint of a server, so every new one is identical |
| **Auto Scaling group** | `StackPilot-ASG` (2 desired servers) | Keeps 2 servers alive, replaces unhealthy ones and can add more when busy |

---

## 📁 Project Structure

```text
StackPilot-Three-Tier-CICD/
├── frontend/             # Tier 1: web pages (what visitors see)
├── backend/              # Tier 2: booking logic (includes initDb.js)
├── database/             # Tier 3: database setup files
├── Dockerfile            # Recipe to pack the app into a container
├── docker-compose.yml    # Starts the app + database together
├── Jenkinsfile           # The robot's checklist (the pipeline)
├── .env.example          # Template for your private settings
├── .dockerignore
├── .gitignore
└── docs/images/          # Screenshots used in this README
```

---

## ⚡ Quick Start: Run It on Your Own Computer

No cloud needed. You only need **Docker**.

### 1. Install the requirements

- [Git](https://git-scm.com/downloads)
- [Docker](https://docs.docker.com/get-docker/) (Docker Desktop on Windows/Mac, Docker Engine on Linux) with **Docker Compose**

### 2. Download the project

```bash
git clone https://github.com/Avishkar5658/StackPilot-Three-Tier-CICD.git
cd StackPilot-Three-Tier-CICD
```

### 3. Add your private settings

The `.env` file holds passwords, so **it is never shared**. Create yours from the template:

```bash
cp .env.example .env
```

Then open `.env` and set your own values. Example:

```env
# Example only. Use the names found in .env.example
DB_HOST=db
DB_USER=root
DB_PASSWORD=choose_a_strong_password
DB_NAME=explorewithus
```

### 4. Start everything with one command

```bash
docker compose up -d --build
```

### 5. Open the website

Go to **http://localhost** in your browser. 🎉

> 💡 **Port 80 already in use?** In `docker-compose.yml` change `"80:5000"` to `"8081:5000"`, then open `http://localhost:8081`.

### 6. Check and stop

```bash
docker ps                   # you should see 2 containers running
docker compose logs -f      # watch what the app is saying
docker compose down         # stop everything
```

---

## 🖥️ See It in Action

The screenshots below were taken through the **load balancer's web address**.

<div align="center">
<img src="docs/images/14-website-treks.png" alt="Treks served through the load balancer" width="85%">
<br><b>Treks page served through the load balancer</b>
</div>

<br>

<table>
<tr>
<td align="center" width="50%"><img src="docs/images/15-booking-form.png" alt="Booking form"><br><b>Fill in the booking form</b></td>
<td align="center" width="50%"><img src="docs/images/16-booking-confirmed.png" alt="Booking confirmed"><br><b>Booking confirmed instantly</b></td>
</tr>
</table>

---

## ☁️ Build It on AWS, Step by Step

Follow the phases in order. You can reuse this repository's `Dockerfile`, `docker-compose.yml` and `Jenkinsfile` as a template: fork the repo, then swap in your own app.

| Phase | Steps | What you build |
|---|---|---|
| **A. Cloud foundation** | 1 to 3 | Private network, load balancer, Auto Scaling group |
| **B. Build and automation** | 4 to 8 | Terminal and Docker, Jenkins, GitHub, webhook, pipeline |
| **C. Test** | 9 to 10 | Open the website, check the database |
| **D. Monitor** | 11 | Grafana dashboard |

---

### 🅰️ Phase A: Cloud Foundation

#### Step 1: Create a private network (VPC)

A **VPC** is your own fenced plot of land inside AWS. In the AWS console, open **VPC → Create VPC** and create one with **two subnets in two different Availability Zones** (this project used `ap-south-1a` and `ap-south-1b`). Ours is named `StackPilot-VPC-vpc`.

<div align="center"><img src="docs/images/01-vpc.png" alt="StackPilot VPC" width="85%"></div>

#### Step 2: Add a load balancer (the one front door)

Create an **Application Load Balancer**: **EC2 → Load Balancers → Create load balancer → Application Load Balancer**.

| Setting | Value used here |
|---|---|
| Name | `StackPilot-ALB` |
| Scheme | **Internet-facing** |
| IP address type | IPv4 |
| Network | the StackPilot VPC |
| Zones | **2** (`ap-south-1a` and `ap-south-1b`) |
| Listener | HTTP port **80** forwarding to a target group (the servers) |

When it is **Active**, copy its **DNS name**. That is your website's address.

<div align="center"><img src="docs/images/02-load-balancer.png" alt="StackPilot-ALB load balancer" width="85%"></div>

#### Step 3: Let AWS manage the servers (Auto Scaling group)

1. **Create a launch template** (`StackPilot-Launch-Template`): the saved blueprint of one server (Ubuntu, `m7i-flex.large`, with Docker set up and the app started).
2. **Create an Auto Scaling group** (`StackPilot-ASG`) from that template:
   - Use the same VPC and **both** zones
   - Attach it to the load balancer's target group
   - Turn on load balancer **health checks**
   - Set **desired capacity = 2**

When it shows **At desired capacity** and **2/2 Healthy**, it works. If a server fails its health check, the group removes it and starts a fresh one automatically.

<div align="center"><img src="docs/images/03-auto-scaling-group.png" alt="StackPilot-ASG with 2 healthy servers" width="85%"></div>

<br>

The two servers it created, one in each zone:

<div align="center"><img src="docs/images/04-asg-instances.png" alt="Two servers launched by the Auto Scaling group" width="85%"></div>

> ⚠️ **Good to know:** if every server runs its **own** MySQL container, each server keeps its own separate bookings. For real use, move the database to one shared place, such as **Amazon RDS**.

---

### 🅱️ Phase B: Build and Automation

#### Step 4: Connect with a terminal and prepare Docker

A build server named **Project** runs Jenkins and Docker.

<div align="center"><img src="docs/images/05-build-server.png" alt="Build server running" width="85%"></div>

<br>

Connect with **EC2 Instance Connect** (a terminal in your browser), then install Docker and the Compose plugin: <https://docs.docker.com/engine/install/ubuntu/>

Jenkins is a separate "user" on the server and is not allowed to control Docker at first. Give it a key:

```bash
sudo usermod -aG docker jenkins
sudo usermod -aG docker ubuntu
sudo systemctl restart docker
sudo systemctl restart jenkins
sudo -u jenkins docker ps      # should print a table with no "permission denied"
```

<div align="center"><img src="docs/images/06-terminal-docker-fix.png" alt="Fixing the Docker permission error" width="85%"></div>

#### Step 5: Set up Jenkins

Install Jenkins: <https://www.jenkins.io/doc/book/installing/linux/>, then open `http://<build-server-ip>:8080`. Port **8080** is Jenkins' front door.

<div align="center"><img src="docs/images/07-jenkins-dashboard.png" alt="Jenkins dashboard with a green job" width="85%"></div>

#### Step 6: Put the code on GitHub

Push the project to a GitHub repository (this one has the folders `frontend`, `backend` and `database`, plus the `Dockerfile`, `docker-compose.yml` and `Jenkinsfile`).

<div align="center"><img src="docs/images/08-github-repo.png" alt="GitHub repository" width="85%"></div>

#### Step 7: Ring the doorbell (GitHub webhook)

On GitHub: repo → **Settings → Webhooks → Add webhook**

| Field | Value |
|---|---|
| Payload URL | `http://<build-server-ip>:8080/github-webhook/` |
| Content type | `application/json` |
| Event | **Just the push event** |

A green tick with *Last delivery was successful* means the doorbell works.

<div align="center"><img src="docs/images/09-github-webhook.png" alt="GitHub webhook with successful delivery" width="85%"></div>

#### Step 8: Create and run the Jenkins pipeline

In Jenkins create a **Pipeline** job and set:

| Setting | Value |
|---|---|
| Definition | **Pipeline script from SCM** |
| SCM | **Git** |
| Repository URL | your GitHub repo URL (`https://github.com/<you>/<repo>.git`) |
| Credentials | none (for a public repo) |
| Branch Specifier | `*/main` |
| Script Path | `Jenkinsfile` |
| Trigger | tick **GitHub hook trigger for GITScm polling** |

<table>
<tr>
<td align="center" width="50%"><img src="docs/images/10-pipeline-from-scm.png" alt="Pipeline from SCM settings"><br><b>Pipeline settings</b></td>
<td align="center" width="50%"><img src="docs/images/11-jenkins-trigger.png" alt="Jenkins trigger"><br><b>Trigger ticked ✅</b></td>
</tr>
</table>

**Test the magic ✨** Change any file, then:

```bash
git add .
git commit -m "My first automatic deployment"
git push
```

Jenkins starts a build by itself. It follows the checklist in the `Jenkinsfile`:

<div align="center"><img src="docs/images/12-pipeline-stages.png" alt="Jenkins pipeline stages all green" width="85%"></div>

<br>

| Stage | In plain English | Time |
|---|---|---:|
| Declarative: Checkout SCM | Jenkins fetches the checklist | 1 s |
| Git Checkout | Download the newest code | 775 ms |
| Verify Docker Compose | Make sure the tool that starts containers exists | 385 ms |
| **Build and Deploy** | Pack the app and start the containers (the main work) | **39 s** |
| Health Check | Ask the site "are you alive?" | 350 ms |
| Declarative: Post Actions | Final clean-up and reporting | 138 ms |

**Total: about 50 seconds from `git push` to a live website.**

---

### 🧪 Phase C: Test

#### Step 9: Open the website through the load balancer

Open the load balancer's DNS name in your browser:

```text
http://<your-load-balancer-dns-name>
```

You see the ExploreWithUs home page (the animation at the top of this README). Visitors use this one link, and the load balancer picks a healthy server behind it. The browser shows *Not secure* because the address uses plain http. See the [security notes](#-security-notes).

Make a test booking, as in the **See It in Action** screenshots above.

#### Step 10: Check that the data is really saved

```bash
docker ps                                          # app + database are running
docker exec -it explorewithus-db mysql -u root -p  # enter the DB password from .env
```

Inside MySQL:

```sql
SHOW DATABASES;
USE explorewithus;
SHOW TABLES;                 -- bookings, treks
SELECT * FROM bookings;      -- your test booking appears here
```

<div align="center"><img src="docs/images/17-database-record.png" alt="Booking saved in MySQL" width="85%"></div>

---

### 📊 Phase D: Monitor

#### Step 11: Watch the server's health

Deploying is not the end of the job: someone has to know the server stays healthy. Two small tools do this:

- **node-exporter** (port `9100`): measures the server and publishes the numbers
- **Grafana** (port `3000`): turns the numbers into an easy dashboard at `http://<build-server-ip>:3000`

<div align="center"><img src="docs/images/18-grafana-dashboard.png" alt="Grafana EC2 Server Monitoring dashboard" width="85%"></div>

---

## 🛠️ Troubleshooting

| Problem | Likely reason | Fix |
|---|---|---|
| `permission denied` when running Docker | The user is not in the `docker` group | Run the commands in **Step 4**, then log in again |
| Jenkins build does not start after `git push` | Webhook or trigger missing | Check **GitHub → Webhooks → Recent Deliveries** and that the Jenkins trigger box is ticked |
| Load balancer shows **502 / 503** | No healthy server behind it yet | Check the target group and the Auto Scaling group: servers must show **Healthy** |
| Servers keep being replaced | They fail the health check | Make sure the app answers on the health-check port and path, and the server security group allows the load balancer |
| Website or Jenkins page will not open | Port blocked | Allow the port in the EC2 **Security Group** (80, 8080, 3000) |
| App cannot reach the database | Database still starting | Wait a few seconds, then `docker compose logs` |
| `port is already allocated` | Another program uses port 80 | Change the left number in `"80:5000"` |

---

## 🔐 Security Notes

This is a learning project. Before using the idea for something real:

- [ ] **Never commit `.env`.** Keep it in `.gitignore` and share only `.env.example`. Store secrets in **Jenkins Credentials**.
- [ ] **Do not run `chmod 777 /var/run/docker.sock`.** Adding the user to the `docker` group (Step 4) is enough.
- [ ] Use **HTTPS** on the load balancer (a free AWS Certificate Manager certificate) and a domain name.
- [ ] Open Jenkins (8080), Grafana (3000) and SSH (22) **only to your own IP**.
- [ ] Let the servers accept web traffic **only from the load balancer**, and move them into **private subnets** (they do not need public addresses).
- [ ] Use strong passwords for MySQL, Jenkins and Grafana.

---

## 🗺️ Roadmap

- [x] Three-tier app with Docker Compose
- [x] Jenkins pipeline with GitHub webhook
- [x] Automatic health check after deploy
- [x] Grafana monitoring dashboard
- [x] Custom VPC, Application Load Balancer and Auto Scaling group
- [ ] Scaling rules (add a server when busy, remove it when quiet)
- [ ] HTTPS with a domain name
- [ ] One shared database (Amazon RDS) with backups
- [ ] Automated tests as a pipeline stage
- [ ] Build failure alerts (email or Slack)
- [ ] Named gauges and alerts on the Grafana dashboard

---

<details>
<summary><b>📖 Glossary: tech words in simple language (click to open)</b></summary>

<br>

| Word | Meaning |
|---|---|
| **Cloud / EC2** | Renting a computer from Amazon that stays on 24/7 |
| **VPC** | Your own fenced, private plot of land inside AWS |
| **Availability Zone** | A separate data-centre building. Two zones mean one can fail safely |
| **Load balancer** | A receptionist who sends each visitor to a healthy server |
| **DNS name** | The web address of the load balancer. It never changes |
| **Auto Scaling group** | A manager who keeps the right number of servers running and replaces broken ones |
| **Launch template** | A saved blueprint of a server |
| **Repository (repo)** | A project folder stored on GitHub |
| **Commit / Push** | Saving a change / uploading it to GitHub |
| **Webhook** | A doorbell: GitHub tells Jenkins "new code arrived" |
| **Jenkins** | The robot assistant that runs a checklist |
| **Pipeline / Jenkinsfile** | The checklist, and the file that contains it |
| **CI (Continuous Integration)** | Automatically collecting and checking every code change |
| **CD (Continuous Deployment)** | Automatically putting the checked change live |
| **Docker / Container** | A sealed lunchbox that runs the app the same way everywhere |
| **Docker Compose** | One instruction sheet that starts several containers together |
| **MySQL** | The database where bookings are written down |
| **Health check** | A quick "are you alive?" test |
| **Security Group** | The cloud server's door list: which ports may be used and by whom |
| **Monitoring** | Watching a server's vital signs, like a heart-rate monitor |

</details>

---

## 🤝 Use, Fork and Improve

1. ⭐ **Star** this repo if it helped you
2. 🍴 **Fork** it and replace the trek site with your own app
3. 🐛 Found a problem or have an idea? Open an **Issue**

---

<div align="center">

### 👨‍💻 Built by Avishkar Thorave

AI & Data Science graduate · Cloud Computing and DevOps enthusiast · Pune, India

[![GitHub](https://img.shields.io/badge/GitHub-Avishkar5658-181717?style=for-the-badge&logo=github)](https://github.com/Avishkar5658)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Avishkar%20Thorave-0A66C2?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/avishkar-thorve-a77a8b2a1)

*Made with ☕, Docker and a lot of green builds.*

</div>
