<!-- 
  =======================================================================
  PREMIUM GITHUB PROFILE README
  Author: Amr Mohamad Ibrahim
  Role: Backend Engineer
  Theme: Deep Indigo & Purple
  =======================================================================
-->

<div align="center">

<!-- Hero Section with Animated Gradient -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,50:7C3AED,100:8B5CF6&height=250&section=header&text=Amr%20Mohamad&fontSize=70&fontAlignY=35&desc=Backend%20Engineer%20%7C%20Node.js%20%7C%20TypeScript&descAlignY=55&descAlign=50&animation=fadeIn" width="100%" alt="Amr Mohamad Hero Banner" />

<br/>

<!-- Typing Animation -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=7C3AED&center=true&vCenter=true&width=600&lines=Building+Scalable+Backend+Systems;Designing+Secure+RESTful+APIs;Deploying+with+Docker+%26+AWS;Optimizing+Database+Architectures" alt="Typing SVG" />
</a>

<br/>
<br/>

<!-- Social & Contact Badges -->
<a href="mailto:amrmohamaf3@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://www.linkedin.com/in/amr-mohamad-808134254/">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://github.com/Amrmoo2004">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</a>
<a href="#">
  <img src="https://img.shields.io/badge/Location-Giza%2C%20Egypt-4F46E5?style=for-the-badge&logo=google-maps&logoColor=white" alt="Location" />
</a>

<br/>
<br/>

<!-- Brief Introduction -->
### 🚀 Results-driven Backend Developer passionate about designing secure, scalable, and high-performance server-side architectures.

</div>

---

## 🎯 Recruiter Highlights (Why Me?)

If you're a recruiter or Tech Lead, here is a quick overview of what I bring to your engineering team:

- 🏗️ **Enterprise Backend Architecture:** Proven experience building modular, scalable RESTful APIs using **Node.js, Express, and TypeScript** following clean code and MVC principles.
- ☁️ **Cloud & DevOps Ready:** I don't just write code; I deploy it. Hands-on experience containerizing applications with **Docker**, deploying to **AWS (EC2, S3)**, and managing VPS servers with **Nginx and PM2**.
- 🗄️ **Advanced Database Design:** Expertise in modeling complex relationships in **MongoDB (Mongoose)** and optimizing queries, alongside caching concepts.
- 🔐 **Security First:** Strict implementation of **JWT authentication, RBAC (Role-Based Access Control)**, and robust data validation/sanitization across all endpoints.

---

<div align="center">

## 🛠️ Technology Stack Dashboard

<br/>

<table>
  <tr>
    <td align="center" width="25%">
      <h3>💻 Languages</h3>
      <br/>
      <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JS" /><br/><br/>
      <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TS" /><br/><br/>
      <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" />
    </td>
    <td align="center" width="25%">
      <h3>⚙️ Backend</h3>
      <br/>
      <img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node" /><br/><br/>
      <img src="https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express" /><br/><br/>
      <img src="https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white" alt="Socket" />
    </td>
    <td align="center" width="25%">
      <h3>🗄️ Database</h3>
      <br/>
      <img src="https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" /><br/><br/>
      <img src="https://img.shields.io/badge/Mongoose-880000?style=for-the-badge&logo=mongoose&logoColor=white" alt="Mongoose" /><br/><br/>
      <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white" alt="Redis" />
    </td>
    <td align="center" width="25%">
      <h3>☁️ Infrastructure</h3>
      <br/>
      <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white" alt="AWS" /><br/><br/>
      <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" /><br/><br/>
      <img src="https://img.shields.io/badge/Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white" alt="Actions" />
    </td>
  </tr>
</table>

</div>

---

## 🧠 Backend Architecture Workflow

> *A high-level view of how I structure, secure, and deploy enterprise backend systems.*

```mermaid
graph TD
    Client([Client Request]) -->|HTTPS| Nginx[Nginx Reverse Proxy]
    
    subgraph Cloud Infrastructure AWS EC2 / VPS
        Nginx -->|Port Forwarding| Node[Node.js + Express Cluster]
        
        subgraph Application Layer
            Node --> Auth{JWT / RBAC}
            Auth -->|Unauthorized| 401[401 Response]
            Auth -->|Authorized| Router[Route Handlers]
            Router --> Valid[Input Validation]
            Valid --> Controllers[Controllers]
            Controllers --> Services[Business Logic]
        end
        
        subgraph Data Layer
            Services -->|Query| DB[(MongoDB)]
            Services -->|Media| S3[(AWS S3)]
        end
    end
    
    style Nginx fill:#8B5CF6,stroke:#fff,stroke-width:2px,color:#fff
    style Node fill:#4F46E5,stroke:#fff,stroke-width:2px,color:#fff
    style DB fill:#10B981,stroke:#fff,stroke-width:2px,color:#fff
    style S3 fill:#F59E0B,stroke:#fff,stroke-width:2px,color:#fff
