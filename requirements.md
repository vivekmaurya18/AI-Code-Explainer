# Requirements Document  
## Project: AI Code Explainer  
### Team Name: AI² (AI Square)
### Hackathon: AWS AI for Bharat  
### Theme: AI for Learning & Developer Productivity  

---

## 1. Problem Statement

India has millions of aspiring developers from Tier 2 and Tier 3 cities who struggle not because of logic, but because **programming education is delivered almost entirely in English**.

### Key Challenges
- **Language Barrier**: Most documentation and tutorials are English-heavy.
- **High Cognitive Load**: Students mentally translate concepts before understanding logic.
- **Low Retention**: Fear of errors and confusing explanations cause early dropouts.
- **Lack of Cultural Context**: Existing AI tools explain code technically but not *relatably*.

---

## 2. Proposed Solution

**AI Code Explainer** is a Hinglish-first AI-powered code explainer that explains programming logic using **Indian cultural analogies** such as:
- Cricket
- Bollywood
- Daily life examples (recipes, traffic rules)

> “Logic wahi, andaaz apna.”

The system converts user-submitted code into **friendly, line-by-line Hinglish explanations**, reducing fear, increasing clarity, and improving learning retention.

---

## 3. Target Users

- Engineering students (1st–3rd year)
- Beginners learning JavaScript, Python, Java
- Students from Tier 2 / Tier 3 colleges
- First-generation programmers

---

## 4. Functional Requirements

### 4.1 Code Explanation
- Accept source code as text input
- Support JavaScript, Python, and Java
- Provide line-by-line explanations in Hinglish
- Explain variables, loops, functions, and logic flow

>**User Story:** As a Hindi-speaking programming student, I want code explanations in Hinglish with cultural context, so that I can understand technical concepts better.

#### Acceptance Criteria

1. WHEN code is submitted, THE Code_Explainer SHALL generate line-by-line explanations in Hinglish
2. THE Hinglish_Translator SHALL convert technical jargon to culturally appropriate terms
3. WHEN explaining programming concepts, THE Cultural_Analogy_Engine SHALL generate relevant cricket, Bollywood, or recipe analogies
4. THE System SHALL provide expandable sections for detailed explanations
5. WHEN users request clarification, THE System SHALL provide additional context in simple Hinglish

---

### 4.2 Cultural Analogy Engine
- Map programming concepts to Indian analogies
- Support multiple themes:
  - Cricket Mode
  - Bollywood Mode
  - Recipe Mode
- Maintain consistency when theme is selected

>**User Story:** As a student familiar with Indian culture, I want programming concepts explained through familiar analogies, so that I can relate to and remember the concepts better.

#### Acceptance Criteria

1. WHEN explaining loops, THE Cultural_Analogy_Engine SHALL generate cricket over or Bollywood dance sequence analogies
2. WHEN explaining functions, THE Cultural_Analogy_Engine SHALL use recipe ingredient or cooking step analogies
3. WHEN explaining data structures, THE Cultural_Analogy_Engine SHALL use familiar Indian contexts like family relationships or cricket team formations
4. THE System SHALL ensure analogies are culturally appropriate and respectful
5. WHEN users select a theme preference, THE Theme_Engine SHALL prioritize analogies from that domain

---

### 4.3 Galti Se Mistake Debugger
- Detect syntax and logical errors
- Explain mistakes in encouraging Hinglish tone
- Avoid intimidating error messages
- Suggest fixes with simple examples

>**User Story:** As a beginner programmer, I want friendly debugging help when my code has errors, so that I can learn from mistakes without feeling discouraged.

#### Acceptance Criteria

1. WHEN code contains syntax errors, THE Galti_Debugger SHALL identify and explain errors in encouraging Hinglish
2. WHEN logic errors are detected, THE Galti_Debugger SHALL suggest fixes with cultural analogies
3. THE Galti_Debugger SHALL use phrases like "Koi baat nahi" and "Galti se mistake ho gaya" to maintain friendly tone
4. WHEN providing error corrections, THE System SHALL explain why the error occurred using simple examples
5. THE Galti_Debugger SHALL track common mistakes and provide proactive tips

---

### 4.4 Theme-Based Learning
- Allow users to switch explanation themes
- Update explanations dynamically
- Persist user’s preferred theme

>**User Story:** As a learner with specific interests, I want to choose learning themes that resonate with me, so that I can stay engaged while learning programming.

#### Acceptance Criteria

1. THE Theme_Engine SHALL provide Cricket, Bollywood, and Recipe learning themes
2. WHEN a user selects Cricket theme, THE System SHALL use cricket terminology and scenarios in explanations
3. WHEN a user selects Bollywood theme, THE System SHALL use movie and entertainment industry analogies
4. WHEN a user selects Recipe theme, THE System SHALL use cooking and food preparation analogies
5. THE System SHALL allow users to switch themes during their learning session

---

### 4.5 Session Management
- Maintain explanation history
- Restore previous explanations
- Store user preferences securely

>**User Story:** As a regular learner, I want the system to remember my preferences and progress, so that I can have a personalized learning experience.

#### Acceptance Criteria

1. THE System SHALL track user theme preferences across sessions
2. WHEN a user returns, THE System SHALL restore their previous learning context
3. THE System SHALL maintain a history of explained code snippets for each user
4. THE System SHALL provide analytics on user learning progress and engagement
5. WHEN users complete explanations, THE System SHALL track comprehension metrics

---

## 5. Non-Functional Requirements

### 5.1 Performance
- Response time under **2 seconds**
- Support up to **10,000 concurrent users**

### 5.2 Scalability
- Serverless architecture
- Auto-scale with demand
- No manual infrastructure management

### 5.3 Availability
- 99.9% uptime
- Graceful fallback during AI service failures

### 5.4 Security
- HTTPS for all traffic
- Encryption at rest and in transit
- No permanent storage of user code without consent

### 5.5 Accessibility
- Optimized for low-bandwidth networks
- Mobile-friendly UI
- Simple, distraction-free interface

---

## 6. Constraints

- Initial language support limited to Hindi (Hinglish)
- Code length limited to 500 lines
- Internet connection required for AI generation
- Pilot-scale usage assumptions

---

## 7. Success Metrics

- Reduced explanation time for beginners
- Improved code comprehension
- Higher session engagement
- Lower dropout rate in learning sessions

---

## 8. Future Enhancements

- Regional language support (Tamil, Marathi, Bengali)
- VS Code plugin for real-time explanations
- Offline explanation caching
- AI-driven learning progress tracking

---

## 9. Stakeholders

- Students & Learners
- Hackathon Judges
- AWS AI for Bharat Program
- Educational Institutions

---
