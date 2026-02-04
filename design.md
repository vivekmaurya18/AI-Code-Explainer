# Design Document  
## Project: AI Code Explainer  
### Team Name: AI² (AI Square)  
### Hackathon: AWS AI for Bharat  
### Theme: AI for Learning & Developer Productivity  

---

## 1. Overview

The **AI Code Explainer** is designed as a **serverless, scalable, and modular system** that converts user-written code into **Hinglish explanations with Indian cultural analogies**.

The design prioritizes:
- Beginner-friendly explanations
- Low latency responses
- Modular AI components
- AWS-native scalability

---

## 2. Architecture Style

- Serverless Microservices Architecture  
- Event-driven processing  
- Stateless backend services  

---

## 3. High-Level System Architecture

```mermaid
graph TB
    %% Styling
    classDef clientLayer fill:#e1f5fe,stroke:#01579b,stroke-width:2px,color:#000
    classDef awsEdge fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef apiLayer fill:#f3e5f5,stroke:#4a148c,stroke-width:2px,color:#000
    classDef computeLayer fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px,color:#000
    classDef aiLayer fill:#fff8e1,stroke:#ff6f00,stroke-width:3px,color:#000
    classDef storageLayer fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
    
    %% Client Layer
    subgraph CLIENT["🖥️ Client Layer"]
        direction TB
        WEB["🌐 React.js Web App<br/>• Code Input Interface<br/>• Theme Selector<br/>• Explanation Display"]
        MOBILE["📱 Mobile/Tablet<br/>• Responsive Design<br/>• Touch Optimized<br/>• Offline Support"]
    end
    
    %% AWS Edge Layer
    subgraph EDGE["☁️ AWS Edge & CDN"]
        direction TB
        CF["🚀 CloudFront CDN<br/>• Global Edge Locations<br/>• Low Latency Delivery<br/>• Bandwidth Optimization"]
        S3WEB["📦 S3 Static Hosting<br/>• React Build Assets<br/>• Images & Resources<br/>• Version Management"]
    end
    
    %% API Layer
    subgraph API["🔌 AWS API Layer"]
        direction TB
        APIGW["🚪 API Gateway<br/>• RESTful Endpoints<br/>• Request Routing<br/>• Rate Limiting"]
        AUTH["🔐 Lambda Authorizer<br/>• Session Validation<br/>• Security Checks<br/>• User Context"]
    end
    
    %% Compute Layer
    subgraph COMPUTE["⚡ AWS Serverless Compute"]
        direction TB
        PARSER["🔍 Code Parser Lambda<br/>• Syntax Validation<br/>• Language Detection<br/>• Structure Analysis"]
        ENGINE["🧠 Explanation Engine<br/>• Core Logic Processing<br/>• Context Generation<br/>• Response Formatting"]
        CULTURE["🎭 Cultural Analogy Engine<br/>• Cricket Analogies<br/>• Bollywood References<br/>• Recipe Comparisons"]
        THEME["🎨 Theme Engine Lambda<br/>• User Preferences<br/>• Context Switching<br/>• Personalization"]
    end
    
    %% AI Layer
    subgraph AI["🤖 AWS AI Services"]
        direction TB
        BEDROCK["✨ Amazon Bedrock<br/>• Model Management<br/>• Prompt Engineering<br/>• Response Processing"]
        CLAUDE["🧠 Claude 3.5 Sonnet<br/>• Advanced Reasoning<br/>• Hinglish Generation<br/>• Cultural Context"]
    end
    
    %% Storage Layer
    subgraph STORAGE["💾 AWS Storage & Database"]
        direction TB
        DYNAMO["⚡ DynamoDB<br/>• User Sessions<br/>• Explanation Cache<br/>• Analytics Data"]
        S3CACHE["📁 S3 Code Cache<br/>• Processed Explanations<br/>• Cultural Analogies<br/>• Performance Optimization"]
    end
    
    %% Connections with labels
    WEB -.->|"HTTPS Requests"| CF
    MOBILE -.->|"Mobile Optimized"| CF
    CF -->|"Static Assets"| S3WEB
    CF -->|"API Calls"| APIGW
    APIGW -->|"Authentication"| AUTH
    APIGW -->|"Code Processing"| PARSER
    APIGW -->|"Explanation Request"| ENGINE
    APIGW -->|"Cultural Enhancement"| CULTURE
    APIGW -->|"Theme Management"| THEME
    
    PARSER -->|"AI Prompts"| BEDROCK
    ENGINE -->|"Explanation Generation"| BEDROCK
    CULTURE -->|"Analogy Creation"| BEDROCK
    BEDROCK <-->|"Model Inference"| CLAUDE
    
    PARSER -->|"Session Data"| DYNAMO
    ENGINE -->|"Cache Results"| DYNAMO
    CULTURE -->|"Store Analogies"| S3CACHE
    THEME -->|"User Preferences"| DYNAMO
    
    %% Apply styles
    class WEB,MOBILE clientLayer
    class CF,S3WEB awsEdge
    class APIGW,AUTH apiLayer
    class PARSER,ENGINE,CULTURE,THEME computeLayer
    class BEDROCK,CLAUDE aiLayer
    class DYNAMO,S3CACHE storageLayer
```

### System Flow

1. **Code Input**: User submits code through React frontend
2. **Edge Delivery**: **CloudFront** serves static assets with edge caching
3. **API Gateway**: Routes requests to appropriate **Lambda functions**
4. **Code Processing**: **Lambda functions** parse and validate code
5. **AI Processing**: **Amazon Bedrock** generates explanations using **Claude 3.5**
6. **Cultural Enhancement**: Specialized Lambda adds cultural analogies
7. **Response Delivery**: Processed explanations returned via **API Gateway**
8. **Caching**: **DynamoDB** and **S3** cache results for performance

---
## 4. Component Design

### 4.1 Frontend Layer

**Responsibilities**
- Code input with syntax highlighting
- Theme selection (Cricket / Bollywood / Recipe)
- Display line-by-line explanations
- Expandable explanation sections

**Technology Stack**
- React / Next.js
- Tailwind CSS
- Monaco Editor

---

### 4.2 API Gateway Layer

**Responsibilities**
- Secure request handling
- Request routing
- Rate limiting

**Design Choices**
- REST-based APIs
- JSON request/response
- HTTPS enforced

---

### 4.3 Lambda Orchestrator

**Responsibilities**
- Input validation
- Language detection
- Coordination of AI modules
- Aggregation of responses

**Benefits**
- Loose coupling of AI modules
- Easy scalability
- Fault isolation

---

## 5. AI Intelligence Layer

### 5.1 Code Parser Module

**Purpose**
- Parse code line-by-line
- Detect variables, loops, functions, and conditions

**Design**
- AST-based parsing
- Supports Python, JavaScript, and Java
- Generates structured code metadata

---

### 5.2 Hinglish Translator Engine

**Purpose**
- Translate technical explanations into Hinglish
- Reduce cognitive load for learners

**Design**
- Controlled prompt templates
- Beginner-friendly vocabulary
- Consistent explanation tone

**Example**
> Variable matlab ek dabba hota hai jisme value store hoti hai.

---

### 5.3 Cultural Analogy Engine

**Purpose**
- Convert programming logic into Indian cultural analogies

**Supported Themes**
- Cricket Mode
- Bollywood Mode
- Recipe Mode

**Concept Mapping Examples**
| Programming Concept | Cultural Analogy |
|--------------------|------------------|
| Loop | Cricket overs |
| Function | Cooking recipe |
| Array | Team lineup |
| Condition | Movie plot twist |

---

### 5.4 Galti Se Mistake Debugger

**Purpose**
- Detect syntax and logical errors
- Explain mistakes in encouraging Hinglish tone

**Design Rules**
- No intimidating error language
- Friendly phrases like:
  - "Koi baat nahi"
  - "Galti se mistake ho gaya"
- Simple fix suggestions with examples

---

## 6. Theme Engine Design

**Responsibilities**
- Store user-selected theme
- Apply selected theme consistently
- Allow runtime theme switching

**Implementation**
- Theme passed in request context
- Theme-specific prompt templates
- Graceful fallback to neutral explanations

---

## 7. Session Management & Data Design

### 7.1 Stored Data

- User theme preference
- Explanation history
- Common mistake patterns

**Storage**
- Amazon DynamoDB
- Key-value structure
- TTL-based cleanup

---

### 7.2 Privacy & Data Safety

- No permanent code storage without consent
- Encrypted data at rest and in transit
- HTTPS-only communication

---

## 8. Non-Functional Design

### Performance
- Target response time < 2 seconds
- Parallel execution of AI modules

### Scalability
- AWS Lambda auto-scaling
- Stateless services
- API throttling

### Availability
- Multi-AZ deployment
- Graceful degradation on AI failure

---

## 9. Security Design

- HTTPS enforced
- IAM-based access control
- Input sanitization
- Rate limiting and abuse prevention

---

## 10. Failure Handling Strategy

| Failure Scenario | Handling Strategy |
|------------------|------------------|
| AI timeout | Fallback explanation |
| Invalid code | Friendly Hinglish message |
| High traffic | Throttling & queuing |
| Partial failure | Module isolation |

---

## 11. Future Design Extensions

- Regional language support
- VS Code extension
- Offline explanation caching
- Learning analytics dashboard

---

## 12. Design–Requirement Alignment

✔ Hinglish-first explanations  
✔ Cultural relatability  
✔ Beginner-friendly debugging  
✔ AWS-native scalability  
✔ AI for Bharat vision aligned  

---

## 13. Conclusion

This design ensures the **AI Code Explainer** is:
- Inclusive for Indian learners
- Technically scalable
- Friendly for beginners
- Suitable for real-world deployment

> *“Logic wahi, samjhane ka andaaz apna.”*
