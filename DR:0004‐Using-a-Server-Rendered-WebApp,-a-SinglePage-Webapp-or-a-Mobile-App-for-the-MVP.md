**Decision Record: Using a Web App or a Mobile App for the MVP**  
**Date:** 2024-12-06  
**Status:** Accepted  
**Deciders:** AS, EG, HS, LB, TB   
**Tags:** #mvp, #frontend

**Context**  
For the MVP, should the team build a web-based interface or invest in a mobile application? If web-based, should it be a SSR or SPA?

**Alternatives Considered**  
- **Option A: Web App First**
  - **Option A.1: Server Render Webapp SSR**
    - Pros: Handles large web apps quite efficiently, decreases initial load time, helps with SEO.  
    - Cons: Complex implementation for frontend state management and authentication between pages.
  - **Option A.2: Single Page Webapp (SPA) ** (🚩)
    - Pros: Faster to implement; easier to iterate and demonstrate; no app-store overhead.  
    - Cons: JS bundle gets bigger at scale, and requires chunking to be introduced.

- **Option B: Mobile App First**  
  - Pros: Meets long-term usability goals on mobile devices.  
  - Cons: Longer development cycle; complex submission and testing processes.

- **Option C: Parallel Web and Mobile Effort**  
  - Pros: Comprehensive coverage of all platforms.  
  - Cons: Doubles initial workload; risk of delays and complexity.

**Decision**  
Develop a single-page web app MVP first.  
This decision enables quick development, more straightforward testing, and timely demonstrations. It aligns with MVP goals and can be extended or adapted to mobile platforms later.

**Follow-Up Actions**  
- Begin implementing the MVP frontend as a responsive single page web application. 