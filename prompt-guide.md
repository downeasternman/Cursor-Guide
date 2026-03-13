# The Comprehensive Guide to Prompt Engineering

---

## Table of Contents

1. [What Is Prompt Engineering?](#1-what-is-prompt-engineering)
2. [Core Principles That Apply Everywhere](#2-core-principles-that-apply-everywhere)
3. [Prompt Engineering for Code](#3-prompt-engineering-for-code)
4. [Prompt Engineering for Writing](#4-prompt-engineering-for-writing)
5. [Prompt Engineering for Research and Analysis](#5-prompt-engineering-for-research-and-analysis)
6. [Prompt Engineering for Data and Spreadsheets](#6-prompt-engineering-for-data-and-spreadsheets)
7. [Prompt Engineering for Creative Work](#7-prompt-engineering-for-creative-work)
8. [Prompt Engineering for Business Tasks](#8-prompt-engineering-for-business-tasks)
9. [Prompt Engineering for Learning and Explanation](#9-prompt-engineering-for-learning-and-explanation)
10. [Advanced Techniques](#10-advanced-techniques)
11. [Common Mistakes and How to Fix Them](#11-common-mistakes-and-how-to-fix-them)
12. [Building a Personal Prompt Library](#12-building-a-personal-prompt-library)

---

## 1. What Is Prompt Engineering?

Prompt engineering is the practice of crafting inputs to an AI model in a way that reliably produces the output you actually want. It is less about "tricking" the model and more about communicating clearly with a system that is extremely sensitive to how you phrase things.

A good mental model: think of the AI as a very capable contractor who has never worked with you before. The quality of their work is almost entirely determined by the quality of your brief. Vague instructions produce vague results. Specific, well-structured instructions produce specific, useful results.

This guide covers techniques that work across most large language models (LLMs), including Claude, GPT-4, Gemini, and similar systems. Some specifics vary between models, but the underlying principles are universal.

---

## 2. Core Principles That Apply Everywhere

These principles apply regardless of what domain you are working in.

### 2.1 Be Specific About the Output Format

Do not assume the model knows what format you want. State it explicitly.

**Weak:**
```
Summarize this document.
```

**Strong:**
```
Summarize this document in 3-5 bullet points. Each bullet should be one sentence.
Do not include any preamble or closing statement.
```

The model will produce whatever format seems natural to it by default. That default is rarely exactly what you need.

### 2.2 Assign a Role or Persona

Giving the model a role frames the knowledge and tone it draws on. This is one of the highest-leverage moves in prompt engineering.

```
You are a senior backend engineer reviewing a pull request for security issues.
Review the following code and identify any vulnerabilities.
```

vs.

```
Review the following code and identify any vulnerabilities.
```

The first version consistently produces more technically precise, professionally framed output.

### 2.3 Provide Context

Models do not have access to context you have not given them. Include the relevant background.

**Weak:**
```
Write a rejection email.
```

**Strong:**
```
Write a rejection email to a job applicant who interviewed for a junior developer role.
They were technically competent but we found a stronger candidate. Keep it professional,
brief, and kind. We want to leave the door open for future roles.
```

### 2.4 Use Positive Instructions, Not Just Negative Ones

Telling the model what NOT to do is less effective than telling it what TO do.

**Weaker:**
```
Don't make it too long. Don't use jargon. Don't be overly formal.
```

**Stronger:**
```
Write in plain, conversational English. Keep the response under 150 words.
```

Negative constraints are still useful, but they work best when combined with positive instructions.

### 2.5 Separate Instructions from Content

When your prompt contains both instructions and content to process, make the boundary explicit. XML tags or clear headers work well.

```
Rewrite the following paragraph to be more concise.

<original>
The meeting that we had on Tuesday of last week was, in my opinion, quite productive
in terms of the outcomes that we were able to achieve as a group...
</original>
```

Without the separation, the model can get confused about what is an instruction and what is content to process.

### 2.6 Ask for Reasoning Before Conclusions

For complex tasks, instruct the model to think through the problem before giving you the answer. This is sometimes called "chain of thought" prompting.

```
Before giving your final answer, walk through your reasoning step by step.
Then provide your conclusion.
```

This produces significantly more accurate results on logic, math, and analysis tasks because the model is less likely to jump to a plausible-sounding but wrong answer.

### 2.7 Use Examples (Few-Shot Prompting)

One of the most reliable techniques. Show the model exactly what you want by providing examples.

```
Classify the following customer feedback as Positive, Neutral, or Negative.

Examples:
"The product arrived on time and works great." -> Positive
"It's fine, does what it says." -> Neutral
"Broke after two days, very disappointed." -> Negative

Now classify:
"Honestly didn't expect much but it's been holding up well." -> ?
```

### 2.8 Iterate

Your first prompt is a draft. Treat it like one. Most good prompts are the result of several cycles of testing and refinement. When a response is not right, diagnose why before rewriting. Did you under-specify? Did you use ambiguous language? Did you fail to provide necessary context?

---

## 3. Prompt Engineering for Code

This is where prompt engineering has the most immediate, measurable impact on productivity. The difference between a mediocre code prompt and a well-crafted one can mean the difference between code you can use directly and code that requires significant rework.

### 3.1 Always Specify the Tech Stack

Never assume the model will guess the right language, framework, or version. State it all up front.

```
Language: TypeScript
Runtime: Node.js 20
Framework: Express 4
Database: PostgreSQL (via pg library, not an ORM)
```

This should be at the top of any substantial code generation prompt.

### 3.2 Describe the Inputs, Outputs, and Constraints

The more precisely you define the contract of a function or component, the more usable the output will be.

```
Write a function called parseCSVRow that:
- Takes a raw CSV line string as input (may contain quoted fields with commas inside)
- Returns an array of strings, one per field
- Handles escaped quotes inside quoted fields ("")
- Returns an empty array for empty input
- Does NOT use any external libraries
- Must handle Windows-style line endings
```

### 3.3 Provide Surrounding Context

Paste in the relevant existing code. The model cannot infer your architecture, naming conventions, or existing utilities.

```
Here is the existing User model and the database connection setup:

<user_model>
// ... paste code
</user_model>

<db_connection>
// ... paste code
</db_connection>

Now write a function that queries users by role, following the same patterns.
```

### 3.4 State What You Do NOT Want

In code, negative constraints are particularly important. Models will often add things you do not want: logging, comments, error handling, type annotations, or external dependencies.

```
Do not add console.log statements.
Do not include JSDoc comments.
Do not use try/catch unless explicitly required.
Do not install any new dependencies.
```

### 3.5 Ask for Tests Separately

Asking for implementation and tests in the same prompt often produces weaker versions of both. Generate the implementation first, review it, then ask for tests.

```
Now write unit tests for the function above using Vitest.
Cover: happy path, empty input, malformed input, and edge cases for quoted fields.
Do not test implementation details, only the public interface.
```

### 3.6 Request Code Reviews

The model is an excellent code reviewer. Give it a specific lens.

```
Review the following code for:
1. Security vulnerabilities (especially SQL injection and input sanitization)
2. Performance issues in the database queries
3. Edge cases that are not handled

Do not comment on style, naming, or formatting.
For each issue, explain the problem and suggest a fix.
```

### 3.7 Debugging Prompts

When debugging, give the model as much context as possible: the code, the error message, what you expected, and what actually happened.

```
This function is supposed to paginate a list of results, but it returns an empty array
on page 2 and beyond.

Expected behavior: page 1 returns items 0-9, page 2 returns items 10-19, etc.
Actual behavior: page 2 and all subsequent pages return [].

Error message: none, no exceptions thrown.

<code>
// ... paste function
</code>

What is wrong and how do I fix it?
```

### 3.8 Refactoring Prompts

Be explicit about what quality attributes you are optimizing for. "Refactor this" is too vague.

```
Refactor the following function to:
1. Split it into smaller, single-responsibility functions
2. Remove the nested ternary operators in favor of early returns
3. Keep all existing behavior and edge case handling intact

Do not change the function signature or return type.
```

### 3.9 Architectural and Design Questions

For higher-level design questions, provide the constraints and ask for tradeoffs, not just an answer.

```
I need to implement a job queue for sending transactional emails in a Node.js app.
Constraints:
- Must survive server restarts (jobs cannot be in-memory only)
- We already use Redis for caching
- Expected volume: 100-500 emails/day
- We do not want to add another infrastructure dependency if possible

What are the main options? For each, describe the tradeoffs and which you would recommend
given these constraints.
```

### 3.10 Using System Prompts or .cursorrules for Persistent Context

In tools like Cursor, you can set standing instructions that apply to every code generation request. This is more efficient than repeating yourself.

Example `.cursorrules` content:
```
You are an expert TypeScript developer working on a Node.js REST API.

Always:
- Use async/await, never callbacks or raw Promises
- Use strict TypeScript (no any types without justification)
- Follow the repository's existing error handling pattern (see utils/errors.ts)
- Write functions that are easily unit-testable

Never:
- Use console.log (use the logger utility instead)
- Install new dependencies without calling it out explicitly
- Add inline comments that just describe what the code does
```

---

## 4. Prompt Engineering for Writing

### 4.1 Specify Audience and Purpose

Every piece of writing has an intended reader and a goal. State both explicitly.

```
Write an explanation of how DNS works.
Audience: non-technical business stakeholders who understand basic internet concepts.
Purpose: to help them understand why DNS propagation delays affect website launch timelines.
Tone: clear, professional, zero jargon. Analogies are welcome.
Length: 200-300 words.
```

### 4.2 Provide a Style Reference

If you want writing in a particular style, either describe it precisely or provide an example.

```
Write in a style that is direct and conversational, like a knowledgeable colleague
explaining something over coffee. Short sentences. Active voice. No hedging language.
```

Or even better:

```
Match the tone and style of the following passage:

<reference>
[paste a few paragraphs of the style you want to match]
</reference>
```

### 4.3 Editing and Revision Prompts

Be specific about what type of editing you want.

```
Edit the following paragraph for clarity only. Do not change the meaning, add new
information, or alter the overall structure. Focus on:
- Eliminating redundant phrases
- Breaking up sentences longer than 25 words
- Replacing passive voice with active voice where it improves clarity
```

### 4.4 Controlling Length

Models tend toward verbosity. If you want brevity, enforce it.

```
Rewrite the following in 50 words or fewer. Do not lose any of the key information.
```

### 4.5 Emails and Professional Communication

Effective email prompts include: relationship context, the goal of the email, the desired tone, and any specific constraints.

```
Write an email from me (a project manager) to a client who has missed two deadlines.
Goal: to get them to commit to a new concrete deadline without damaging the relationship.
Tone: firm but professional, not aggressive.
Context: we have a good working relationship and they have generally been reliable.
Length: short. This should not feel like a lecture.
Do not use phrases like "as per my last email" or "going forward."
```

---

## 5. Prompt Engineering for Research and Analysis

### 5.1 Be Explicit About Confidence and Sourcing

Models can generate plausible-sounding but incorrect facts. Build skepticism into your prompts.

```
Research the following topic and provide a summary. For any specific statistics or claims,
note how confident you are and whether I should independently verify them before using them.
Flag any areas where information may have changed since your training data.
```

### 5.2 Competitive and Market Analysis

```
Analyze the competitive landscape for project management tools targeting software teams.
Cover: the top 5-6 players, their primary differentiators, pricing models, and the main
unmet needs in the market based on user complaints and gaps. Present as a structured
summary, not a narrative.
```

### 5.3 Summarization

For summarization, specify the type of summary you need. There are several distinct types: executive summary, key points list, condensed version, thematic summary.

```
Summarize the following research paper for a non-specialist reader.
Output format:
- One paragraph (3-4 sentences) describing what the study did
- One paragraph describing the key findings
- One paragraph describing the implications
- A single sentence describing the most important limitation of the study
```

### 5.4 Comparative Analysis

```
Compare PostgreSQL and MongoDB for the following use case:
[describe your use case]

For each database, cover: strengths for this use case, weaknesses for this use case,
and any significant operational considerations (scaling, hosting, tooling).
Present as a side-by-side comparison, not alternating paragraphs.
End with a clear recommendation and the reasoning behind it.
```

---

## 6. Prompt Engineering for Data and Spreadsheets

### 6.1 SQL Queries

Provide the schema. Do not make the model guess your table structure.

```
Database: PostgreSQL 15

Tables:
- orders (id, user_id, status, created_at, total_amount)
- users (id, email, created_at, plan_type)
- order_items (id, order_id, product_id, quantity, unit_price)

Write a query that returns:
- The top 10 users by total spend in the last 90 days
- Include: user email, number of orders, total spend
- Only include users on the 'pro' plan
- Order by total spend descending
```

### 6.2 Data Transformation

```
I have a CSV with these columns: first_name, last_name, email, signup_date (YYYY-MM-DD),
plan (free/pro/enterprise).

Write a Python script using pandas that:
1. Filters to only pro and enterprise users
2. Adds a column "days_since_signup" calculated from today's date
3. Groups by plan and calculates: count, average days_since_signup, and percentage of total users
4. Outputs the grouped summary as a new CSV called summary.csv
```

### 6.3 Regex and Parsing

```
Write a Python regex pattern that matches US phone numbers in all of the following formats:
(555) 867-5309
555-867-5309
5558675309
+1 555 867 5309
555.867.5309

The pattern should:
- Capture the area code, prefix, and line number as separate groups
- Reject numbers with invalid area codes (starting with 0 or 1)
- Work with re.match, not re.search
```

---

## 7. Prompt Engineering for Creative Work

### 7.1 Fiction and Storytelling

For fiction, the most important thing to specify is what you want the story to DO, not just what it should contain.

```
Write the opening scene of a short story. The scene should:
- Establish a character who appears capable and in control, but has a secret weakness
- Set the story in a near-future city where physical and digital space are blurred
- End on an ambiguous note that creates unresolved tension
- Be approximately 400 words
- Use close third-person POV
- Show, do not tell. No exposition dumps.
```

### 7.2 Iterating on Creative Output

Creative generation often needs multiple passes. Do not try to get everything in one prompt.

Pass 1: Generate raw material.
Pass 2: Identify what is working and what is not.
Pass 3: Revise with specific instructions.

```
The opening paragraph is strong. The second paragraph loses momentum because it is
too expository. Rewrite paragraphs 2-4 to show the character's anxiety through
action and dialogue instead of internal description.
```

### 7.3 Brand Voice and Marketing Copy

```
Write three versions of a tagline for a project management tool targeting
freelancers and small agencies.

Brand personality: pragmatic, a little irreverent, genuinely useful (not "visionary" or
"revolutionary"). The target customer is tired of bloated tools and just wants something
that works.

Each version should take a different angle: one product-focused, one outcome-focused,
one personality-focused.
```

---

## 8. Prompt Engineering for Business Tasks

### 8.1 Meeting Agendas and Facilitation

```
Create a 60-minute meeting agenda for a project kickoff.

Project: [brief description]
Attendees: product manager, 2 engineers, 1 designer, client stakeholder
Goal of the meeting: align on scope, surface risks early, establish communication norms

For each agenda item, include: the purpose of the item, the time allocation, and
who leads it. End with clear owner and next steps sections.
```

### 8.2 Difficult Conversations and Negotiation

```
I need to tell a long-term vendor that we are moving to a competitor. The relationship
is good and we may want to work with them again in the future. I want to be honest
about the reason (pricing) without starting a negotiation I do not want to have.

Write 3 versions of this message:
1. Email version (professional, brief)
2. Talking points for a phone call
3. A version that leaves the door slightly open for counter-proposals, in case I change my mind
```

### 8.3 Job Descriptions and Hiring

```
Write a job description for a senior product manager role.

Company context: B2B SaaS, 80-person company, Series B, developer tooling space.
The role reports to the VP of Product and owns a core product area with one direct report.

Requirements:
- Emphasize outcomes over credentials
- Avoid boilerplate phrases like "passionate," "rockstar," "ninja"
- Be honest about the challenges: this is a role that requires managing ambiguity
- Include a section on what success looks like in 6 months
- Max length: 600 words
```

---

## 9. Prompt Engineering for Learning and Explanation

### 9.1 Calibrating Complexity

Always specify your existing knowledge level. The model's default explanation level is often wrong.

```
Explain how garbage collection works in the JVM.

My background: I write Java professionally but have never needed to tune the GC.
I understand heap vs stack memory. I do not know the difference between GC algorithms.

Focus on: what problems different GC algorithms solve, and how to decide which one
to use. Skip the low-level implementation details.
```

### 9.2 The Socratic Method

For learning, questioning is often more valuable than explanation. Ask the model to quiz you.

```
I am trying to learn SQL window functions. I have read the basics but I want to test
my understanding. Ask me 5 progressively harder questions about window functions.
After each answer, tell me what I got right, what I missed, and explain any concepts
I am unclear on. Start with the first question only.
```

### 9.3 Analogy-Driven Explanations

```
Explain database indexing using a concrete analogy that does not involve computers.
Then connect the analogy back to the technical reality. The goal is for someone
with no database experience to intuitively understand why indexes exist and
what the tradeoff is for having too many.
```

### 9.4 Debugging Your Own Understanding

```
I am going to explain how TCP/IP handshakes work in my own words. Tell me where
my understanding is correct, where it is incomplete, and where it is wrong.
Do not fill in what I am missing until I ask, just flag the gaps.

My understanding: [your explanation]
```

---

## 10. Advanced Techniques

### 10.1 Chain of Thought (CoT)

Already mentioned in the core principles, but worth expanding. There are two ways to trigger it.

**Explicit:**
```
Think through this step by step before giving your answer.
```

**Structured:**
```
To solve this problem, first:
1. Identify all the constraints
2. List possible approaches
3. Evaluate each approach against the constraints
4. Recommend the best approach with reasoning
```

The structured version gives you more control over the shape of the reasoning.

### 10.2 Self-Critique and Revision

Ask the model to critique its own output before giving you the final version.

```
Write a first draft of X.
Then critique it: what are its weaknesses?
Then rewrite it, addressing the weaknesses you identified.
Give me only the final revised version.
```

This produces notably better output on complex tasks because the model catches its own common failure modes.

### 10.3 Role Reversal: Ask the Model to Write the Prompt

If you are struggling to articulate what you want, describe it loosely and ask the model to help you refine the prompt.

```
I want to generate prompts that help me write better SQL queries for my PostgreSQL
database. I'm not sure what information I should be including. Based on what you know
about effective prompting for code generation, what should I always include in a
SQL generation prompt? Give me a template I can fill out.
```

### 10.4 Multi-Step Pipelines

For complex tasks, break the work into stages and run each as a separate prompt. Pass the output of one stage as the input to the next.

Stage 1: Research and gather raw information
Stage 2: Synthesize and structure
Stage 3: Draft
Stage 4: Edit and refine

This produces better results than trying to do all four steps in one prompt, and it lets you review and correct at each step.

### 10.5 Constraining with Output Schemas

For code that needs to parse model output, prompt for a specific JSON schema.

```
Return your response as a JSON object with the following structure:
{
  "recommendation": "string",
  "confidence": "high" | "medium" | "low",
  "reasoning": "string",
  "caveats": ["string"]
}

Return only the JSON object with no additional text, preamble, or markdown formatting.
```

### 10.6 Temperature and Model Parameters

If you have access to model parameters, understand what they do.

- **Temperature (0.0 - 1.0+):** Controls randomness. Low temperature (0.0-0.3) for factual, deterministic tasks like code generation and data extraction. Higher temperature (0.7-1.0) for creative tasks where variety is desirable.
- **Max tokens:** Set an appropriate limit. Too low cuts off responses mid-stream. Too high costs money and can invite padding.
- **System prompt:** Use it for standing instructions that apply to all messages in a session. Role, persona, output format rules, and domain constraints all belong here.

### 10.7 Prompting for Structured Evaluation

When you need to evaluate or score something, provide a rubric.

```
Score the following code on a scale of 1-5 for each dimension:
- Readability (is it easy to understand what the code does?)
- Robustness (does it handle edge cases and errors?)
- Performance (are there obvious inefficiencies?)
- Testability (is it structured in a way that makes unit testing straightforward?)

For each dimension, give the score and a one-sentence justification.
Then give an overall score (average) and one actionable improvement suggestion.
```

### 10.8 Prompt Injection Awareness

When building AI-powered applications that process user input, be aware that adversarial users can attempt to override your system prompt through the content they submit. Mitigations include: clearly demarcating user content with XML tags, instructing the model to ignore instructions found within user content, and validating outputs before acting on them.

---

## 11. Common Mistakes and How to Fix Them

### 11.1 The Blank Slate Problem

**Mistake:** Starting with no context and hoping the model infers what you need.

**Fix:** Always provide: role, context, task, format, constraints. Even a brief version of each is better than none.

### 11.2 Overly Broad Requests

**Mistake:** "Write me a web app."

**Fix:** Decompose the task. What specifically do you need first? The data model? The API routes? The frontend component? Treat each as a separate, well-defined prompt.

### 11.3 Accepting First Drafts

**Mistake:** Taking the first output and moving on.

**Fix:** Build in at least one revision cycle. Even if the output is good, asking "what did you leave out or simplify?" or "what are the weaknesses of this approach?" often surfaces important material.

### 11.4 Fighting the Model Instead of Guiding It

**Mistake:** When output is wrong, repeating the same prompt louder ("no, that's not right, do it again").

**Fix:** Diagnose the failure. Did the model misunderstand the task? Miss a constraint? Make an incorrect assumption? Address the root cause in your next prompt.

### 11.5 Ignoring Context Window Limits

**Mistake:** Pasting an enormous codebase and asking a general question, leaving the model to guess what is relevant.

**Fix:** Be selective about context. Paste only what is directly relevant to the task. For large codebases, use tools (like Cursor's @file or @codebase) that retrieve targeted context rather than including everything.

### 11.6 Not Separating Concerns

**Mistake:** Mixing instructions with content, or asking for multiple unrelated things in one prompt.

**Fix:** One prompt, one task. If you need three things, send three prompts. Clearly demarcate instructions from content using separators or XML tags.

### 11.7 Prompting for Facts Without Verification

**Mistake:** Treating all model output as accurate.

**Fix:** For anything consequential (legal, financial, medical, or cited facts), verify independently. Ask the model to flag its own uncertainty. Build checking into your workflow, not as an afterthought.

---

## 12. Building a Personal Prompt Library

The most underused practice in prompt engineering is saving what works.

### 12.1 What to Save

Save prompts that:
- Solve a problem you will face again
- Took several iterations to get right
- Produce reliably high-quality output

### 12.2 How to Structure Saved Prompts

Use a simple format:

```
## [Prompt Name]
**Use case:** [When to use this]
**Last updated:** [date]
**Notes:** [What to watch out for, what variables to change]

---
[Prompt text, with [PLACEHOLDERS] for the parts that change]
---
```

### 12.3 Parameterize Your Prompts

Write prompts with clear slots for the pieces that change:

```
You are a [ROLE] reviewing [ARTIFACT_TYPE] for [SPECIFIC_CONCERN].

Review the following and identify [WHAT_TO_FIND].
For each issue: describe the problem, explain why it matters, and suggest a fix.

<content>
[PASTE CONTENT HERE]
</content>
```

### 12.4 Maintain a "Lessons Learned" Section

Keep a short running list of prompt patterns that consistently fail for your use cases. This is as valuable as the library of what works.

### 12.5 Share Within Teams

If you work in a team, a shared prompt library in a wiki or repository is one of the highest-leverage things you can build. One person's hard-won prompt for writing incident postmortems or analyzing query plans is useful to everyone doing the same work.

---

## Quick Reference: Prompt Checklist

Before submitting any important prompt, check:

- [ ] Have I specified the format and length of the output?
- [ ] Have I given the model a role or perspective to operate from?
- [ ] Have I provided all necessary context (code, documents, background)?
- [ ] Have I separated my instructions from the content to process?
- [ ] Have I stated what I do NOT want, where that matters?
- [ ] Have I asked for reasoning before conclusions (for complex tasks)?
- [ ] Have I included examples if the task is non-obvious?
- [ ] Is this one task, or should it be broken into multiple prompts?

---

*This guide covers techniques that work as of current LLM generations. The underlying principles (clarity, specificity, context, iteration) are stable. Specific capabilities will expand over time, but a clear and well-structured prompt will always outperform a vague one.*