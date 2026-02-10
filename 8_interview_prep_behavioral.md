# Interview Prep: Behavioral Questions (STAR Method)

## STAR Format: Situation, Task, Action, Result

### Q1: Tell me about a time you had to solve a complex technical problem.

**Situation:**
"At Solugenix working on the insurance document processing system, we were getting 60% accuracy on benefit extraction. Users were spending almost as much time correcting errors as they saved from automation."

**Task:**
"I needed to figure out why the LLM was hallucinating benefit limits and either returning wrong values or making them up entirely. The business needed 85%+ accuracy to make the system viable."

**Action:**
"I did a deep dive on 50 failed extractions. Found three main issues: First, the Pydantic schema was forcing the model to return values even when data was missing. Second, we weren't giving the model enough context about which page data came from. Third, the header/footer noise was confusing the extraction.

So I made the schema fields Optional with None defaults, added page markers like `#####13#####` around each page's content, and implemented smart header/footer removal that analyzed line frequency across all pages.

I also added explicit instructions in the prompt: 'If this information is missing, return None. Do not invent values.'"

**Result:**
"Accuracy jumped from 60% to 85% within two weeks. Hallucination rate dropped from 30% to under 5%. The client was thrilled and approved moving to production. We're now processing 5,000 policies per month with minimal manual corrections."

---

### Q2: Describe a situation where you had to learn a new technology quickly.

**Situation:**
"When I joined the Marsh project, I'd never used LangChain or Azure OpenAI. The project requirements specified RAG-based extraction and I had just two weeks to deliver a proof of concept."

**Task:**
"Learn LangChain framework, understand RAG architecture, integrate with Azure OpenAI, and build a working demo that could extract policy details from sample documents."

**Action:**
"I spent the first weekend going through LangChain documentation and building small prototypes. Started with basic prompting, then added RAG with Chroma vector store, then structured output with Pydantic.

For Azure OpenAI, I worked closely with the client's Azure team to understand their deployment model and API setup. I basically learned by doing — every error taught me something new.

I also joined the LangChain Discord and Stack Overflow to get help when stuck. The community was super helpful."

**Result:**
"Delivered the POC in 10 days, not 14. It successfully extracted policy details from 10 sample documents with 80% accuracy. The client was impressed and greenlit the full project. I became the go-to person on the team for LangChain and RAG architecture."

---

### Q3: Tell me about a time you disagreed with a technical decision.

**Situation:**
"Early in the project, the tech lead wanted to use GPT-4o for all extractions because it's the most powerful model. I thought this was overkill and would blow our budget."

**Task:**
"Convince the team that GPT-4o-mini would be sufficient for our use case while being 30x cheaper."

**Action:**
"I set up a side-by-side comparison. Took 20 sample policies and extracted benefits using both GPT-4o and GPT-4o-mini with identical prompts. Tracked accuracy, token usage, and cost.

The results showed GPT-4o-mini was 83% accurate vs GPT-4o at 87% — only 4% difference. But GPT-4o cost $0.05 per document vs GPT-4o-mini at $0.002. At 5,000 docs/month, that's $250/month vs $10/month.

I presented the data to the team: 'We can get 95% of the accuracy at 4% of the cost. If we need higher accuracy later, we can always upgrade, but let's start lean.'"

**Result:**
"Team agreed to start with GPT-4o-mini. After two months in production, accuracy was 85% — good enough that we never needed to switch. Saved the client thousands of dollars in API costs. It was a good reminder that the most expensive solution isn't always the best solution."

---

### Q4: Describe a time when you had to meet a tight deadline.

**Situation:**
"Three weeks before our production launch, the client added a new requirement: the Excel output needed to match their proprietary HBB (Health Benefit Builder) format exactly, with specific column names, transformations, and styling. This wasn't in the original scope."

**Task:**
"Reverse-engineer the HBB format from sample files they provided and implement a complete transformation pipeline — in one week, because they needed to demo to stakeholders."

**Action:**
"I broke it down into phases:
- Days 1-2: Analyzed the HBB Excel samples, documented all the transformations needed (remove %, extract digits from limits, specific column naming)
- Day 3: Built the transformation service (`benefit_raw_stage_transform_srv.py`) to convert our extracted data to HBB format
- Day 4: Implemented fuzzy matching against their product catalog to add matched benefit codes
- Days 5-6: Built the Excel generation with openpyxl, matching their exact styling (blue headers, striped rows, merged cells)
- Day 7: Testing and bug fixes

I worked 12-hour days that week and coordinated closely with the client to validate each piece."

**Result:**
"Delivered on time. The demo went perfectly — stakeholders were amazed at how the exported Excel matched their existing HBB templates exactly. Feature became a key selling point. Client gave us a performance bonus for the quick turnaround. The codebase is still in production today with minimal changes to that HBB export logic."

---

### Q5: Tell me about a time you made a mistake. How did you handle it?

**Situation:**
"Two months into production, we started getting reports that some policies had 'missing benefits' — users would see 10 benefits extracted when the document clearly had 30+. The error rate was about 15% of documents."

**Task:**
"Figure out what was wrong and fix it without taking the system offline."

**Action:**
"I pulled logs and found the issue: My subsectioning logic was identifying the FIRST page with benefits correctly, but it was stopping at the first NON-benefit page instead of finding the LAST benefit page. So if a policy had a disclaimer page in the middle of the benefits section, it would cut off everything after that.

I immediately owned up to the bug in our daily standup. Then I:
1. Fixed the subsectioning algorithm to scan through ALL pages and find the true last benefit page
2. Added unit tests for edge cases (multi-section benefits, interleaved pages)
3. Created a script to identify and re-process all affected documents
4. Implemented better validation to catch this type of issue earlier

I also added logging to show exactly which pages were included in subsectioning, so we'd catch issues like this faster."

**Result:**
"Fixed the bug in 2 days. Re-processed 700 affected documents over the weekend. Accuracy went back up to 85%. More importantly, I built trust with the client by owning the mistake quickly and fixing it thoroughly. They appreciated the transparency. Lesson learned: Always validate edge cases, especially around page boundary logic."

---

### Q6: Describe a time you had to explain something technical to a non-technical person.

**Situation:**
"The client's business analysts kept asking why the AI 'sometimes gets things wrong.' They didn't understand how LLMs work and were frustrated by the 85% accuracy — they wanted 100%."

**Task:**
"Explain LLM limitations in a way non-technical stakeholders could understand, and manage their expectations realistically."

**Action:**
"I scheduled a demo session and used an analogy: 'Think of the AI like a really smart analyst who's reading the document for the first time. They're excellent at finding patterns and information, but they're not perfect — just like a human analyst.

I showed them side-by-side: a policy document with complex nested tables, and what the AI extracted. I pointed out: 'See this benefit hidden in a footnote? The AI found it. But this one where the limit is mentioned two pages earlier? The AI missed the connection. A human might too on first read.'

Then I showed them the cost tradeoff: '100% accuracy would require manual review of every document, which costs $120 per policy in analyst time. 85% accuracy with our AI costs $2 per policy. For the 15% that have errors, analysts just correct them — still way faster than starting from scratch.'"

**Result:**
"Light bulb moment. They got it. Instead of pushing for 100%, they started thinking about the economics. They set up a 'review queue' for flagged extractions instead of reviewing everything. The conversation shifted from 'Why isn't this perfect?' to 'How can we get the best ROI?' Much healthier dynamic."

---

### Q7: Tell me about a time you improved a process.

**Situation:**
"Initially, every step of our pipeline was triggered manually by users clicking through a UI. Upload document, click 'extract text,' wait, click 'extract policy details,' wait, click 'extract benefits,' etc. Users found it tedious."

**Task:**
"Automate the workflow so users could just upload a document and come back when it's done, without babysitting the process."

**Action:**
"I proposed adding a workflow orchestration layer. The plan was:
- User uploads document and selects 'auto-process'
- System automatically runs: text extraction → policy details → subsectioning → benefits → catalog matching → Excel generation
- User gets email notification when done

I didn't have time to build a full orchestration engine, so I kept it simple:
- Added a 'workflow_health' flag in MongoDB to track overall status
- Each service would trigger the next service automatically if auto-process was enabled
- Used FastAPI background tasks to avoid blocking the HTTP response
- Added SNS notifications for completion/failure

Took me 3 days to implement."

**Result:**
"User satisfaction went way up. What used to take 15 minutes of clicking now takes 30 seconds (just upload and walk away). Users can queue up 10 documents and process them overnight. The client specifically mentioned this automation as a reason they renewed the contract. Simple change, huge impact."

---

### Q8: Describe a situation where you had to debug a difficult issue.

**Situation:**
"We had a bizarre bug: about 5% of documents would process successfully through all steps, but the final Excel file would be corrupted and wouldn't open in Microsoft Excel. The error was: 'Excel found unreadable content.'"

**Task:**
"Figure out why some Excel files were corrupted while others were fine, with no obvious pattern."

**Action:**
"This was tough because openpyxl (our Excel library) wasn't throwing any errors — it said the file was created successfully. I spent two days on this:

First, I compared corrupted vs working files. Found that corrupted ones were all larger documents (30+ benefits). Suspected a memory issue or file handle problem.

Then I added debug logging to track every openpyxl operation. Found something weird: in the styling loop, we were modifying cells while iterating over rows. When the worksheet was large, this was causing some internal corruption in openpyxl's XML structure.

The fix was simple but subtle: instead of modifying cells in place during iteration, I collected all the styling operations in a list first, then applied them afterward:

```python
# Before (corrupted large files)
for row in worksheet.iter_rows():
    for cell in row:
        cell.fill = fill_gray

# After (works for all sizes)
cell_styles = []
for row in worksheet.iter_rows():
    for cell in row:
        cell_styles.append((cell, fill_gray))

for cell, fill in cell_styles:
    cell.fill = fill
```

It was a race condition that only manifested with larger worksheets."

**Result:**
"Bug fixed. All Excel files now generate perfectly regardless of size. Took 3 days total to debug, but I learned a lot about openpyxl internals. Added this to our testing checklist: always test with documents at the extremes (very small, very large, unusual structures)."

---

### Q9: Tell me about a time you collaborated with a difficult team member.

**Situation:**
"We had a senior developer on the team who had very strong opinions about code structure. He kept blocking my PRs because my code 'wasn't following patterns,' even though it worked fine and met requirements. It was slowing down the project."

**Task:**
"Find a way to work productively with this person without constant friction."

**Action:**
"Instead of arguing in PR comments, I scheduled a 1-on-1 call with him. Asked: 'Help me understand your vision for how the code should be structured. I want to learn the patterns you're advocating for.'

Turns out he had valid points about service layer separation and dependency injection that I hadn't fully appreciated. But he also had some dogmatic views that didn't make sense for our specific use case.

We agreed on a compromise: I'd follow his architecture patterns for new code (which actually did make things cleaner), and he'd be more flexible on refactoring existing working code (don't fix what isn't broken).

I also started asking for his input earlier — before writing code, I'd sketch the approach and get his feedback. That way he felt heard and we avoided rework."

**Result:**
"Relationship improved dramatically. His PR reviews became constructive instead of blocking. I actually learned a lot from him about clean architecture patterns that I still use today. The project delivered on time with much cleaner code than I would have written alone. Taught me that 'difficult' people often just want to be heard and understood."

---

### Q10: Describe a time you went above and beyond.

**Situation:**
"The project was 'done' — we'd delivered everything in the scope, client signed off. But I noticed in user feedback that analysts were still spending time manually correcting benefit limits that had % signs or brackets in weird places."

**Task:**
"These transformations weren't in the original scope, but they were low-hanging fruit that could save users time. I wanted to add them even though we wouldn't be paid extra."

**Action:**
"I spent my own time (evenings/weekends) building the transformation service (`benefit_raw_stage_transform_srv.py`). It did things like:
- Remove % from '100%' and put it in a separate unit column
- Extract digits from 'Maximum 90 days' → limit=90, type='days'
- Remove unnecessary words like 'limit' from limit types

I also added a RAW vs STAGE Excel output, so analysts could see both the original extraction and the cleaned version.

Didn't tell anyone I was working on it — just surprised the client with a demo showing how much cleaner the data now was."

**Result:**
"Client was blown away. This feature became one of the most praised parts of the system. Analysts said it saved them another 10 minutes per document. The client used this demo in their sales pitch to other insurance companies, which led to two more projects for our company. My manager gave me a spot bonus and mentioned it in my performance review. Sometimes the best work is the stuff nobody asked for but everyone needed."

---
