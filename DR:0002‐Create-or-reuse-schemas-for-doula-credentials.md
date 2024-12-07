**Decision Record: Create or reuse schemas for doula credentials**  
**Date:** 2024-12-06  
**Status:** Accepted  
**Deciders:** DoulaID Technical Team   
**Tags:** #credentials, #schema, #vlei

**Context**  
Should the project create a completely new credential schema for doula certifications or leverage existing vLEI ECR credentials?

**Alternatives Considered**  
- **Option A: Create a New Custom Schema**  
  - Pros: Tailored exactly to doula requirements.  
  - Cons: More development time, complexity, and configuration overhead.

- **Option B: Use Existing VLEI ECR Credentials** (🚩)   
  - Pros: Faster implementation; leverages established patterns; reduces complexity.  
  - Cons: May not perfectly fit doula-specific attributes.

- **Option C: Use ECR as a Base and Extend Later**  
  - Pros: Balances speed and future flexibility.  
  - Cons: Still requires rework or extension in the future.

**Decision**  
Use existing VLEI ECR credentials for doula certifications in the MVP.  
This choice expedites initial development, aligns with known standards, and allows demonstration of verifiable credentials quickly. The team can refine or extend schemas later for more specialized needs.

**Follow-Up Actions**  
- N/A 