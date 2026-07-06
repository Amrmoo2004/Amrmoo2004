🚀 Results-driven Backend Developer passionate about designing secure, scalable, and high-performance server-side architectures.🎯 Recruiter Highlights (Why Me?)If you're a recruiter or Tech Lead, here is a quick overview of what I bring to your engineering team:🏗️ Enterprise Backend Architecture: Proven experience building modular, scalable RESTful APIs using Node.js, Express, and TypeScript following clean code and MVC principles.☁️ Cloud & DevOps Ready: I don't just write code; I deploy it. Hands-on experience containerizing applications with Docker, deploying to AWS (EC2, S3), and managing VPS servers with Nginx and PM2.🗄️ Advanced Database Design: Expertise in modeling complex relationships in MongoDB (Mongoose) and optimizing queries, alongside caching concepts.🔐 Security First: Strict implementation of JWT authentication, RBAC (Role-Based Access Control), and robust data validation/sanitization across all endpoints.🛠️ Technology Stack Dashboard🧠 Backend Architecture WorkflowA high-level view of how I structure, secure, and deploy enterprise backend systems.graph TD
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
📦 Featured Project Showcase🛒 E-Commerce API📊 Project Management System (zscmo)Status: 🟢 Production ReadyA fully functional e-commerce backend system built from scratch with scalable architecture.• Tech: Node.js, Express, MongoDB, JWT.• Highlights: Secure shopping cart logic, order pipelines, and optimized MongoDB schemas for high-volume transactions.Status: 🟢 Production ReadyA robust RESTful API designed to manage complex user workspaces, tasks, and project timelines.• Tech: Node.js, Express, MongoDB, RBAC.• Highlights: Advanced Role-Based Access Control (RBAC) securely separating Admins, Managers, and Employees.🏥 Dental Clinic Management API💬 Social Networking APIStatus: 🟢 CompletedA specialized health-tech backend to securely manage patient records, and doctor schedules.• Tech: Node.js, RBAC, Data Encryption.• Highlights: Strict data privacy implementations for sensitive medical data and automated appointment booking logic.Status: 🟢 CompletedBackend services engineered to handle high-engagement features like user profiles and dynamic feeds.• Tech: Node.js, NoSQL, Socket.io.• Highlights: Engineered complex relational data models in a NoSQL environment to handle nested comments and real-time data.📈 GitHub Analytics & Activity🎓 Education & Professional TrainingBackend Development Trainee | Route Academy (Apr 2025 - Nov 2025)Completed an intensive, hands-on backend development bootcamp.Mentored by industry experts on software engineering best practices, clean code principles, and advanced database querying.Bachelor of Computer Science (CS) | Ahram Canadian University (ACU)Expected Graduation: 2026Focus: Data Structures, Algorithms, Software Engineering.🤝 Let's build something scalable together!Whether you're looking for a dedicated Backend Engineer or want to collaborate on a project, feel free to reach out.
