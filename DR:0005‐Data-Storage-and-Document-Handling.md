**Decision Record: Data Storage and Document Handling**  
**Date:** 2024-12-06  
**Status:** Accepted  
**Deciders:** DoulaID Technical Team   
**Tags:** #data, #privacy, #mvp

**Context**  
How should the MVP store and handle user-submitted documents and data (e.g., certification PDFs)?

**Alternatives Considered**  
- **Option A: Direct Upload to the Web App Database** (🚩)  
  - Pros: Simple and fast to implement for MVP.  
  - Cons: Potential data security and privacy issues; large file handling complexity.

- **Option B: User-Provided Links (e.g., Google Drive URLs)**  
  - Pros: Reduces storage overhead for DoulaID; shifts control to the user.  
  - Cons: Complex user experience; users may not be comfortable managing links and permissions.

- **Option C: Dedicated Document Storage Service (Cloud Storage Integration)**  
  - Pros: Scalable, secure, and user-friendly.  
  - Cons: More setup complexity, time, and cost for MVP.

**Decision**  
Allow simple direct uploads for the MVP and store them in a file repository.  
This enables quick demonstration of the full workflow without complex integrations. The team accepts short-term risks and complexity, noting that a more secure and user-friendly storage approach can be adopted later.

**Follow-Up Actions**  
- Implement a basic file upload feature with database storage.