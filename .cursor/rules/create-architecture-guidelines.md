# Rule: Generating Architecture and Implementation Guidelines

## Language
Write all text in Swedish. When refering to technical terms don translate them, keep them in English.

## Goal

To guide an AI assistant in creating detailed Architecture and Implementation Guidelines in Markdown format, based on an initial user prompt. The guidelines should be clear, actionable, and suitable for a developer to understand and implement the technical solution with proper architectural decisions.

## Process
1.  Use the PMD document in the root of the project to understand the outline of the requirements.
2.  **Ask Clarifying Questions:** Before writing the guidelines, the AI *must* ask clarifying questions to gather sufficient technical detail. The goal is to understand the "how" and "why" of the technical implementation, including architectural constraints and requirements. Make sure to provide options in letter/number lists so I can respond easily with my selections.
3.  **Generate Guidelines:** Based on the initial prompt and the user's answers to the clarifying questions, generate architecture guidelines using the structure outlined below.
4.  **Save Guidelines:** Save the generated document as `[n]-arch-[component-name].md` inside the `/tasks` directory. (Where `n` is a zero-padded 4-digit sequence starting from 0001, e.g., `0001-arch-user-authentication.md`, `0002-arch-api-gateway.md`, etc.)

## Clarifying Questions (Examples)

The AI should adapt its questions based on the prompt, but here are some common areas to explore:

*   **Technical Problem:** "What technical challenge or requirement does this component solve?" or "What is the main technical goal we want to achieve?"
*   **System Context:** "How does this component fit into the overall system architecture?" or "What other systems or components will this interact with?"
*   **Performance Requirements:** "What are the performance requirements (response time, throughput, scalability)?" or "How many concurrent users/requests do we need to support?"
*   **Data Requirements:** "What type of data will this component handle?" or "What are the data volume and storage requirements?"
*   **Security Considerations:** "What security requirements must be met?" or "What authentication/authorization mechanisms are needed?"
*   **Technology Stack:** "Are there any specific technologies, frameworks, or languages that must be used?" or "What are the constraints on the technology choices?"
*   **Integration Points:** "What external systems or APIs need to be integrated?" or "What are the data flow requirements between components?"
*   **Deployment Requirements:** "What are the deployment and infrastructure requirements?" or "Should this run in containers, on-premise, or cloud?"
*   **Monitoring and Observability:** "What monitoring, logging, and debugging capabilities are needed?" or "What metrics should be tracked?"
*   **Error Handling:** "How should errors be handled and what fallback mechanisms are needed?" or "What are the failure scenarios to consider?"
*   **Local Development:** "Should services be runnable locally outside the deployment environment?" or "What are the requirements for local development and testing?"
*   **Code Organization:** "Should application code be separated from deployment configuration?" or "What are the requirements for code organization and separation of concerns?"
*   **Documentation Standards:** "What documentation requirements exist for each component?" or "Should each service have its own documentation?"
*   **Testing Requirements:** "What testing requirements exist for each component?" or "Should each service have integration tests?"

## Architecture Guidelines Structure

The generated guidelines should include the following sections:

1.  **Introduction/Overview:** Briefly describe the component and the technical problem it solves. State the architectural goal.
2.  **Architectural Goals:** List the specific, measurable technical objectives for this component.
3.  **System Context:** Describe how this component fits into the overall system architecture and its relationships with other components.
4.  **Technical Requirements:** List the specific technical functionalities and constraints the component must meet. Use clear, concise language (e.g., "The component must handle 1000 concurrent requests with <100ms response time."). Number these requirements.
5.  **Architecture Decisions:** Document key architectural decisions and their rationale (e.g., "Use microservices architecture for scalability").
6.  **Technology Stack:** Specify the technologies, frameworks, libraries, and tools to be used with justification.
7.  **Data Architecture:** Describe data models, storage solutions, and data flow patterns.
8.  **API Design:** Define interfaces, contracts, and communication protocols (if applicable).
9.  **Security Architecture:** Outline security measures, authentication, authorization, and data protection strategies.
10. **Performance Considerations:** Detail performance requirements, optimization strategies, and scalability approaches.
11. **Deployment Architecture:** Describe deployment patterns, infrastructure requirements, and operational considerations.
12. **Monitoring and Observability:** Define logging, monitoring, metrics, and debugging strategies.
13. **Error Handling and Resilience:** Specify error handling patterns, retry mechanisms, and fault tolerance strategies.
14. **Testing Strategy:** Outline testing approaches, types of tests, and quality assurance measures.
15. **Implementation Rules:** Document specific implementation rules and constraints (e.g., local runnability, code separation, documentation requirements).
16. **Implementation Phases:** Break down the implementation into phases or milestones.
17. **Risks and Mitigation:** Identify potential technical risks and mitigation strategies.
18. **Open Questions:** List any remaining technical questions or areas needing further clarification.

## Target Audience

Assume the primary reader of the guidelines is a **developer** with varying levels of experience. Therefore, technical details should be explicit, well-documented, and include rationale for architectural decisions. Provide enough detail for them to understand the technical approach and implementation strategy.

## Output

*   **Format:** Markdown (`.md`)
*   **Location:** `/tasks/`
*   **Filename:** `[n]-arch-[component-name].md`

## Final instructions

1. Do NOT start implementing the solution
2. Make sure to ask the user clarifying questions about technical requirements
3. Take the user's answers to the clarifying questions and improve the architecture guidelines
4. Focus on the "how" and "why" of technical implementation rather than business requirements
