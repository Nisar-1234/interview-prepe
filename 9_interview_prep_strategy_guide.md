# Interview Prep: Strategy Guide & Questions to Ask

## Your Questions for the Interviewer

### About the Role & Team

**Q1: "Can you walk me through what a typical day looks like for this Senior Python Developer role?"**

*Why ask: Understand if it's hands-on coding vs mostly meetings/architecture*

---

**Q2: "What does the team structure look like? Who would I be working with directly?"**

*Why ask: Gauge team size, seniority mix, collaboration style*

---

**Q3: "What are the biggest technical challenges the team is facing right now?"**

*Why ask: Shows you're thinking about impact. Also reveals if challenges align with your skills*

---

**Q4: "How does the data ingestion team interact with other teams at Marsh McLennan?"**

*Why ask: Understand dependencies, stakeholders, cross-team dynamics*

---

**Q5: "What tech stack is currently in use, and are there any planned migrations or upgrades?"**

*Why ask: Check if you'll be maintaining legacy code or building greenfield*

---

### About the Project & Work

**Q6: "Can you tell me more about the data sources you're ingesting? What formats, volumes, and frequency?"**

*Why ask: Shows you're thinking about scale and complexity. Helps you understand the real problem.*

---

**Q7: "What does the current data ingestion pipeline look like? What works well, and what needs improvement?"**

*Why ask: Reveals pain points you'd be solving. Shows you're solution-oriented.*

---

**Q8: "How do you currently handle data quality issues or failed ingestions?"**

*Why ask: Understand maturity of error handling and monitoring*

---

**Q9: "What's the biggest data quality challenge you're facing?"**

*Why ask: Great opportunity to mention your validation/quality check experience*

---

**Q10: "How do you balance speed of delivery with code quality and technical debt?"**

*Why ask: Understand team's engineering culture*

---

### About Growth & Learning

**Q11: "What opportunities are there for growth and learning in this role?"**

*Why ask: Shows you're thinking long-term. Check for career progression.*

---

**Q12: "Does the team do knowledge sharing sessions or tech talks?"**

*Why ask: Gauge learning culture. Mention you'd love to share your LangChain/RAG learnings*

---

**Q13: "What would success look like for this role in the first 6 months?"**

*Why ask: Clear expectations. Shows you plan to deliver results quickly.*

---

### About the Company & Culture

**Q14: "How does Marsh McLennan approach innovation and trying new technologies?"**

*Why ask: Check if they're open to modern approaches (like LLMs for document processing)*

---

**Q15: "What's the on-call rotation like? How do you handle production issues?"**

*Why ask: Understand work-life balance and incident response maturity*

---

## Interview Pacing Guide

### Phone Screen (30-45 min)

**0-5 min:** Introductions
- Use concise self-intro (Version A from intro doc)
- High-level project overview

**5-25 min:** Technical discussion
- Focus on data ingestion experience
- Mention Python, async, FastAPI
- Highlight scale: 5,000 docs/month, 85% accuracy

**25-35 min:** Your questions
- Ask 3-4 questions from above
- Focus on role clarity and team structure

**35-45 min:** Next steps
- Express enthusiasm
- Confirm timeline

---

### Technical Interview (60-90 min)

**0-10 min:** Deep-dive self-intro
- Use detailed intro (Version B or C)
- Walkthrough policy processing project architecture

**10-50 min:** Technical deep-dive
- Expect questions on:
  - Python async/await patterns
  - Database design (MongoDB)
  - API design (REST, FastAPI)
  - Error handling in pipelines
  - Data validation strategies
- Use specific code examples from your project
- Draw diagrams if virtual whiteboard available

**50-70 min:** System design or coding exercise
- If system design: Use the data ingestion architecture you know
- If coding: Focus on clean, working code over perfection
- Think out loud, ask clarifying questions

**70-85 min:** Your questions
- Ask 4-5 technical questions from above
- Focus on tech stack, challenges, team collaboration

**85-90 min:** Wrap-up
- Reiterate interest
- Ask about timeline

---

### Behavioral Interview (45-60 min)

**0-5 min:** Brief intro

**5-50 min:** STAR questions
- Prepare 5-6 strong STAR stories (from behavioral doc)
- Key stories to have ready:
  1. Complex technical problem (LLM hallucination fix)
  2. Tight deadline (HBB feature)
  3. Learning new tech (LangChain)
  4. Disagreement (GPT-4o vs mini)
  5. Mistake & recovery (subsectioning bug)

**50-60 min:** Your questions
- Ask about team culture, growth opportunities

---

## Key Talking Points to Weave In

**Always mention these metrics:**
- 5,000 policies per month processed
- 85% accuracy achieved
- 70% reduction in processing time (4 hours → 15 minutes)
- 200+ analyst hours saved per month
- Reduced from 60% to 85% accuracy through prompt engineering

**Technical keywords to include:**
- Async/await, FastAPI, Motor (async MongoDB)
- LangChain, RAG, Azure OpenAI
- Pydantic, structured output
- Error handling, retry logic, idempotency
- Data validation, quality gates
- ETL, data pipelines

**Soft skills to highlight:**
- Ownership (delivered features beyond scope)
- Problem-solving (debugging complex issues)
- Communication (explaining AI to non-technical users)
- Learning agility (picked up LangChain quickly)
- Collaboration (working through disagreements)

---

## Tips for Success

### Before the Interview

**1. Review your code:**
- Re-read `policy.py` file
- Understand every service and its purpose
- Be ready to explain any function on the spot

**2. Practice drawing architecture:**
- Data flow diagram
- Database schema
- Deployment architecture
- Error handling flow

**3. Prepare your setup:**
- Quiet space, good internet
- Have code open for reference
- Notebook for taking notes
- Water nearby

---

### During the Interview

**Do:**
- Think out loud (shows problem-solving process)
- Ask clarifying questions before diving in
- Use specific examples from your project
- Admit when you don't know something
- Connect answers back to business value

**Don't:**
- Ramble (keep answers 2-3 minutes max)
- Be negative about current/past employers
- Oversell ("I'm an expert in everything")
- Interrupt the interviewer
- Skip the "Result" in STAR stories

---

### Technical Communication Tips

**When explaining code:**
"Let me walk you through this. At a high level, this service does X. The key function is called Y, and here's how it works... [explain logic]. The tricky part was Z, which I solved by..."

**When you don't know:**
"I haven't worked with that specific technology, but here's how I'd approach learning it based on how I picked up LangChain..."

**When asked about trade-offs:**
"There are pros and cons. Approach A gives us X benefit but costs Y. Approach B is simpler but has Z limitation. In my project, I chose A because... but for your use case, I'd consider..."

---

## Connecting Your Experience to Marsh McLennan

**When they mention:**

"Data ingestion at scale"
→ "In my project, I handled 5,000 documents per month. For Marsh's scale, I'd implement [queue-based processing, auto-scaling, etc.]"

"Data quality issues"
→ "I built a multi-stage validation pipeline: input validation, extraction quality checks, cross-validation, business rules. Here's how..."

"Python ETL pipelines"
→ "I've built end-to-end pipelines with text extraction, transformation, fuzzy matching, and export. Used async patterns throughout for performance."

"AWS experience"
→ "While my current project runs locally, I've architected the deployment strategy: ECS Fargate, S3 for storage, CloudWatch for monitoring..."

"Working with APIs"
→ "I designed 10+ FastAPI endpoints, all async, with proper error handling, dependency injection, and OpenAPI docs."

**Key message:**
"I've solved similar problems at smaller scale. I understand the patterns and I'm ready to apply them at Marsh McLennan's scale."

---

## Post-Interview Follow-up

**Within 24 hours, send email:**

*Subject: Thank you - Senior Python Developer Interview*

"Hi [Interviewer Name],

Thank you for taking the time to speak with me today about the Senior Python Developer role. I really enjoyed learning about [specific detail they mentioned] and discussing how my experience with data ingestion pipelines could contribute to the team.

Our conversation about [technical challenge they mentioned] particularly resonated with me. In my current project, I faced a similar challenge with [your relevant experience], and I'm excited about the opportunity to apply those learnings at Marsh McLennan's scale.

I'm very interested in this role and believe my experience with Python, async pipelines, and data quality would be a strong fit. Please let me know if you need any additional information from me.

Looking forward to the next steps.

Best regards,
Nisaruddin Mohammed"

---

## If You Get an Offer

**Negotiation points:**
- Base salary (research market rate for Senior Python Developer in Hyderabad)
- Signing bonus (especially if you have other offers)
- Stock/equity if available
- Learning budget for courses/conferences
- Remote work flexibility
- Start date (if you need time)

**Don't:**
- Accept on the spot (take 24-48 hours to think)
- Lie about other offers
- Negotiate via email (do it over phone/call)

**Do:**
- Express excitement first
- Ask about the full compensation package
- Negotiate professionally ("Based on my research and experience, I was hoping for X")
- Get offer in writing before resigning current job

---

## Final Confidence Boosters

**Remember:**
1. You've built a production system processing real insurance data
2. You've achieved measurable results (85% accuracy, 200 hours saved)
3. You've learned new technologies independently (LangChain)
4. You've debugged complex issues and delivered under pressure
5. You understand both the technical and business sides

**You're not just a developer — you're someone who delivers business value.**

**You've got this. Good luck!**

---
