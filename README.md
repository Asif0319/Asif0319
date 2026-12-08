<!-- Profile README for github.com/Asif0319 -->
<div align="center">
  <img src="assets/profile-banner.svg" alt="Shahrier Islam Asif — Networking, Cybersecurity and Machine Learning Security" width="100%" />
  <br />
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&pause=1200&color=67E8F9&center=true&vCenter=true&width=760&lines=CSE+Undergraduate+at+United+International+University;Exploring+Computer+Networking+%26+Cybersecurity;Researching+Machine+Unlearning+and+AI+Security;Learning+by+building%2C+testing%2C+and+sharing" alt="Typing introduction" />
  <br />
  <a href="https://github.com/Asif0319"><img src="https://img.shields.io/badge/GitHub-Asif0319-111827?style=for-the-badge&logo=github" alt="GitHub" /></a>
  <a href="https://asif0319.github.io/Asif0319/#home"><img src="https://img.shields.io/badge/Portfolio-Visit-0891B2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://github.com/Asif0319?tab=repositories"><img src="https://img.shields.io/badge/Repositories-Explore-0F766E?style=for-the-badge&logo=github" alt="Repositories" /></a>
</div>

---

## About Me

Hi, I'm **Md. Shahrier Islam Asif**, a Computer Science and Engineering undergraduate at **United International University (UIU), Bangladesh**.

I'm especially interested in **computer networking, cybersecurity, and machine learning security**. I enjoy understanding how systems communicate, how networks are managed and protected, and how machine learning models can be made more reliable.

I use this GitHub profile to document my learning, academic work, research, and practical projects.

- 🌐 **Networking:** OSI model, routing, ACL, NAT, and DHCP
- 🔐 **Security interests:** network security and trustworthy machine learning
- 🤖 **Research:** XGBoost-based machine unlearning and backdoor removal
- 🛠️ **Building:** web applications, databases, and an ESP32-CAM rover

## Networking & Computer Networks Lab

I have studied the **seven layers of the OSI model** and learned/practiced core networking concepts through my Computer Networks coursework and lab.

| Topic | What I learned |
|---|---|
| OSI Model | The responsibilities of the seven layers and how data moves through a network |
| Static Routing | Manually configuring routes between networks |
| Dynamic Routing | How routers learn and exchange route information |
| ACL (Access Control List) | Controlling traffic with permit and deny rules |
| NAT (Network Address Translation) | Translating private and public IP addresses |
| DHCP (Dynamic Host Configuration Protocol) | Automatically assigning IP configuration to devices |

<p align="center">
  <img src="assets/network-lab.svg" alt="Conceptual networking lab diagram showing OSI layers, clients, switch, router, server, ACL, NAT, DHCP and routing" width="100%" />
</p>

*These are academic and lab learning areas, not claims of professional network-administration experience.*

## Research | XGBoost Machine Unlearning

### Shard-Based Backdoor Removal on the UNSW-NB15 Dataset

As part of my Final Year Design Project, I studied whether selected poisoned training records could be removed from an XGBoost-based network intrusion detection model without retraining the entire ensemble.

**Research workflow**
1. Prepared the UNSW-NB15 dataset for binary Normal/Attack classification.
2. Created a synthetic backdoor trigger and measured its Attack Success Rate (ASR).
3. Explored a SISA-inspired approach using data shards and slices.
4. Removed poisoned records and selectively retrained the affected shard.
5. Compared model utility, ASR, and training time against full retraining.

**Selected 1-slice shard-based validation results**

| Metric | Result |
|---|---:|
| Affected shard ASR before unlearning | 100.00% |
| Affected shard ASR after unlearning | 0.09% |
| Unlearned ensemble accuracy | 93.25% |
| Unlearned ensemble F1 score | 93.21% |
| Unlearned ensemble ASR | 0.11% |

**Test-set and timing observations**
- Test ASR after unlearning: 0.03% for the affected shard; clean ensemble test ASR: 0.02%.
- Repeated selective-unlearning runs took 2.19–4.43 seconds, compared with 13.19–27.84 seconds for full retraining (approximately 3–6× faster in those recorded runs).

> These figures describe the recorded 1-slice shard-based experiment. A separate whole-model follow-up remains under investigation, so the results should not be interpreted as proof that every form of model-wide backdoor can be removed.

## Featured Projects

### 🛒 Kacher Dokan — Hyperlocal Grocery Platform

A multi-role web and mobile platform designed to connect customers with nearby grocery shops and support shop owners and delivery workflows.

- Nearby shop discovery and product browsing
- Customer, seller, and rider workflows
- Cart, checkout, inventory, and order management
- REST API and geospatial search with MongoDB
- Spring Boot backend, web technologies, and Expo mobile app

[**View Kacher Dokan repository →**](https://github.com/Asif0319/Kacher-Dokan)

### 🥗 BitBite — Health & Nutrition Tracker

A health and nutrition web application for organizing everyday wellness activities.

- Meal, water, weight, sleep, and workout tracking
- Meal planning, shopping lists, and health goals
- Health profile management and AI health-coach features
- PHP, MySQL, HTML, CSS, and JavaScript

[**View BitBite repository →**](https://github.com/Asif0319/Bitbite-Software)

### 🤖 Smart Surveillance Rover (ESP32-CAM)

<p align="center">
  <img src="assets/smart-surveillance-rover.jpg" alt="Smart Surveillance Rover built with ESP32-CAM, ultrasonic and environmental sensors" width="320" />
</p>

A browser-controlled, battery-operated rover with a live camera stream and sensor-based environment monitoring.

- ESP32-CAM live video streaming
- Browser-based rover control
- Obstacle and environment monitoring using ultrasonic, light, and gas/smoke sensors

[**View ESP32-CAM Rover repository →**](https://github.com/Asif0319/ESP32-CAM-Surveillance-Rover)

## Technologies & Tools

**Programming languages**

<p>
  <img src="https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP" />
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL" />
</p>

**Frameworks, databases & platforms**

<p>
  <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
</p>

*The technologies above reflect tools used across my coursework and projects; proficiency varies by technology.*

## Currently Learning

- Deepening my understanding of routing, network services, and network security.
- Strengthening practical cybersecurity foundations.
- Exploring machine learning security, backdoor attacks, and machine unlearning.
- Improving software engineering, testing, and technical documentation.

## GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Asif0319&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Asif0319&layout=compact&theme=tokyonight&hide_border=true" alt="Most used languages" />
  <br />
  <img src="https://streak-stats.demolab.com?user=Asif0319&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />
</div>

---

<div align="center">
  <b>Learn continuously · Build practically · Share knowledge</b>
  <br />
  <sub>Thanks for visiting my profile!</sub>
</div>
