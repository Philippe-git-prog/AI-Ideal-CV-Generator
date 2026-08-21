# AI-Ideal-CV-Generator

Final project for the Building AI course

## Summary

An AI system that takes a job offer and a candidate's existing profile, then automatically generates a tailored, optimized CV that maximizes interview chances. The system uses NLP to extract key requirements from job postings and restructures the candidate's experience accordingly.

## Background

The problems this project addresses are real and widespread:

* Job seekers spend hours manually adapting their CV for every application, often with poor results
* * Most CVs are rejected by ATS (Applicant Tracking Systems) before a human ever reads them, due to keyword mismatch
  * * Recruiters in the data sector receive hundreds of CVs, most poorly structured or generic
    * * Consulting firms struggle to quickly format consultant profiles to match specific client missions
     
      * This is a daily problem for anyone in talent acquisition or job hunting. My personal motivation comes from running a data consulting agency: we constantly need to present consultant profiles to clients in the most relevant and persuasive way possible, adapting the same profile for very different missions.
     
      * ## How is it used?
     
      * The user provides two inputs: a job offer (URL or text) and their raw CV or LinkedIn profile. The system analyzes both and produces a formatted, tailored CV in PDF format, highlighting the most relevant skills and experiences for that specific role.
     
      * Users include job seekers optimizing their applications, HR departments screening candidates, and consulting firms that need to pitch consultant profiles to clients quickly and effectively.
     
      * ## Data sources and AI methods
     
      * The system relies on job offer databases (LinkedIn, Indeed, APEC) for training and benchmarking. Anonymized CV datasets provide examples of effective structuring. The core AI techniques are NLP for information extraction and semantic matching, and a large language model (LLM) to rewrite and optimize content.
     
      * | Component | Method |
      * |-----------|--------|
      * | Job offer parsing | NLP / Named Entity Recognition |
      * | Skill matching | Semantic similarity (embeddings) |
      * | CV rewriting | LLM (e.g. GPT / Claude API) |
      * | ATS scoring | Classification model |
     
      * ## Challenges
     
      * The system does not solve the underlying skill gap — it only improves presentation. Over-optimization risks creating misleading CVs that do not reflect actual abilities, which is an ethical concern. Data privacy for CVs is critical and must be handled with strict anonymization. The system also cannot account for cultural fit or soft skills.
     
      * ## What next?
     
      * The next steps would be real-time ATS score prediction, direct integration with LinkedIn and HR platforms, and multilingual support. To move forward, the project would need backend development skills, access to large anonymized CV datasets, and partnerships with job platforms for API access.
     
      * ## Acknowledgments
     
      * * Inspired by the daily challenges of talent matching in data consulting
        * * Building AI course by Reaktor Innovations and University of Helsinki
          * * Concept builds on existing ATS optimization tools and LLM document generation research
