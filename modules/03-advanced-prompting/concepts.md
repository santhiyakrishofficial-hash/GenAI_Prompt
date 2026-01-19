# Module 3: Concepts - Advanced Prompting Techniques

## 1. Improving Prompt Quality

### 1.1 The Five Elements of Quality Prompts

**Clarity** → Be specific about what you want  
**Specificity** → Provide detailed requirements  
**Context** → Give relevant background  
**Structure** → Define format and organization  
**Constraints** → Set boundaries and limits

### 1.2 Role Prompting

**What it is**: Asking AI to act as a specific role or expert

**Why it works**: Focuses AI's responses through a particular lens

**Examples**:
```
Act as a professional editor. Review this article for clarity and grammar.
```

```
Act as a career counselor. Provide advice for someone changing careers at 40.
```

```
Act as a patient teacher. Explain quantum physics to a curious 12-year-old.
```

**Best practices**:
- Choose roles relevant to the task
- Be specific about the role (not just "expert")
- Combine with other prompt elements

---

## 2. Zero-Shot Prompting

### 2.1 What is Zero-Shot?

**Definition**: Asking AI to perform a task without providing any examples

**When to use**:
- Simple, common tasks
- When you don't have examples
- For creative, open-ended tasks

### 2.2 Zero-Shot Examples

**Translation**:
```
Translate this English text to Spanish: "Hello, how are you today?"
```

**Summarization**:
```
Summarize this article in 3 sentences: [article text]
```

**Classification**:
```
Classify this customer review as positive, negative, or neutral: "The product works okay but shipping was slow."
```

### 2.3 Limitations

- May not match your exact style
- Less control over format
- Can be inconsistent
- Might miss nuances

---

## 3. Few-Shot Prompting

### 3.1 What is Few-Shot?

**Definition**: Providing 2-5 examples before asking AI to perform the task

**Why it works**: AI learns the pattern from your examples

**When to use**:
- Specific format needed
- Particular style required
- Consistency matters
- Zero-shot results aren't good enough

### 3.2 Few-Shot Structure

```
[Example 1]
[Example 2]
[Example 3]

Now do the same for:
[Your actual task]
```

### 3.3 Few-Shot Examples

**Tone Transformation**:
```
Transform casual language to professional:

Casual: "Hey, can you send that over?"
Professional: "Could you please forward that document?"

Casual: "The meeting was kinda boring"
Professional: "The meeting could have been more engaging"

Casual: "I'll get back to you soon"
Professional: [AI completes]
```

**Data Formatting**:
```
Convert names to email format:

John Smith → john.smith@company.com
Mary Johnson → mary.johnson@company.com
Robert Williams → robert.williams@company.com

Now convert:
Sarah Davis → [AI completes]
```

**Creative Writing Style**:
```
Write product descriptions in this style:

Product: Coffee Mug
Description: "Start your mornings right with this ceramic companion. Holds 12oz of your favorite brew and keeps it warm while you conquer the day."

Product: Desk Lamp
Description: "Illuminate your workspace with focused brilliance. Adjustable arm brings light exactly where you need it, turning late nights into productive sessions."

Product: Notebook
Description: [AI completes in same style]
```

### 3.4 Best Practices

- Use 2-5 examples (more isn't always better)
- Examples should be diverse but consistent in pattern
- Make the pattern clear
- Show the exact format you want

---

## 4. Chain-of-Thought Prompting

### 4.1 What is Chain-of-Thought?

**Definition**: Asking AI to show its reasoning step-by-step

**Why it works**: 
- Improves accuracy for complex tasks
- Makes reasoning transparent
- Helps catch errors
- Better for multi-step problems

### 4.2 How to Use It

**Simple approach**: Add "Let's think step by step"

**Explicit approach**: Ask for reasoning before answer

### 4.3 Examples

**Problem Solving**:
```
Question: If a store has a 20% off sale, and then offers an additional 10% off the sale price, what's the total discount?

Let's think step by step:
```

**Decision Making**:
```
Should I accept this job offer? Here are the details: [details]

Let's analyze this step by step:
1. Pros
2. Cons
3. Comparison to current situation
4. Long-term implications
5. Recommendation
```

**Analysis**:
```
Analyze why this marketing campaign failed. Think through:
1. Target audience alignment
2. Message clarity
3. Timing
4. Channel selection
5. Conclusion
```

### 4.4 When to Use

- Complex calculations
- Multi-step reasoning
- Decision analysis
- Debugging logic
- Explaining concepts

---

## 5. Prompt Chaining

### 5.1 What is Prompt Chaining?

**Definition**: Breaking complex tasks into multiple prompts, using output from one as input to the next

**Why it works**:
- Handles complex tasks better
- Allows refinement at each step
- More control over process
- Easier to debug

### 5.2 Simple Chain Example

**Task**: Write and refine a blog post

**Prompt 1**: Generate outline
```
Create a detailed outline for a blog post about time management for remote workers. Include 5 main sections.
```

**Prompt 2**: Expand first section
```
Using this outline: [paste outline]

Write a detailed introduction section (200 words) that hooks the reader and explains why time management matters for remote workers.
```

**Prompt 3**: Refine tone
```
Rewrite this introduction in a more conversational, friendly tone: [paste intro]
```

### 5.3 Complex Chain Example

**Task**: Create a marketing campaign

**Chain**:
1. Brainstorm campaign ideas
2. Select best idea and expand
3. Create target audience profile
4. Write campaign messaging
5. Generate social media posts
6. Create email template
7. Review and refine all elements

### 5.4 Best Practices

- Plan the chain before starting
- Save outputs from each step
- Review before moving to next step
- Be willing to go back and revise
- Document your chain for reuse

---

## 6. Reverse Prompting

### 6.1 What is Reverse Prompting?

**Definition**: Using AI's output to improve your original prompt

**Process**:
1. Try initial prompt
2. Get output
3. Ask AI how to improve the prompt
4. Use improved prompt

### 6.2 Example

**Your prompt**:
```
Write about productivity
```

**AI output**: [Generic, unfocused content]

**Reverse prompt**:
```
I asked you to "write about productivity" and got a generic response. What would be a better prompt to get a focused, actionable article about productivity for remote workers?
```

**AI suggests**:
```
Better prompt: "Write a 500-word article about 5 specific productivity techniques for remote workers who struggle with distractions at home. Use a practical, encouraging tone and include one example for each technique."
```

**You use the improved prompt** → Better results!

### 6.3 When to Use

- First attempt didn't work well
- Learning to write better prompts
- Stuck on how to phrase something
- Want to understand what went wrong

---

## 7. Adding Context Effectively

### 7.1 Types of Context

**Background context**:
```
Context: I'm a small business owner with 5 employees, launching our first product next month.

Task: Write a product launch email to our existing customers.
```

**Audience context**:
```
Audience: Non-technical business executives who need to understand AI basics without jargon.

Task: Explain machine learning in simple terms.
```

**Situational context**:
```
Situation: Our team missed a deadline due to unexpected technical issues. The client is frustrated but we've resolved the problem.

Task: Write an apology email that rebuilds trust.
```

### 7.2 How Much Context?

**Too little**: AI makes wrong assumptions  
**Just right**: AI understands your needs  
**Too much**: AI gets confused or ignores details

**Rule of thumb**: Include context that changes the output

---

## 8. Verification Techniques

### 8.1 Why Verify?

AI can:
- Hallucinate facts
- Make logical errors
- Provide outdated information
- Miss important nuances

**Always verify** important information!

### 8.2 Verification Methods

**Cross-check facts**:
- Look up statistics in reliable sources
- Verify citations actually exist
- Check dates and numbers

**Logical consistency**:
- Does the reasoning make sense?
- Are there contradictions?
- Do conclusions follow from premises?

**Multiple sources**:
- Ask different AI tools
- Compare answers
- Research independently

**Expert review**:
- Have knowledgeable person review
- Check against authoritative sources
- Consult documentation

### 8.3 Verification Prompts

**Ask for sources**:
```
Provide sources for each statistic you mentioned in your previous response.
```

**Request fact-checking**:
```
Review your previous answer and identify any claims that should be verified. For each, explain how someone could verify it.
```

**Challenge the output**:
```
What are potential flaws or limitations in the analysis you just provided?
```

---

## 9. Iterative Refinement

### 9.1 The Refinement Process

1. **Initial prompt** → Get first output
2. **Analyze** → What's good? What's missing?
3. **Refine prompt** → Add specifics, adjust constraints
4. **Test again** → Get improved output
5. **Repeat** → Until satisfied

### 9.2 Refinement Strategies

**Add specificity**:
```
Original: "Write about leadership"
Refined: "Write a 300-word article about servant leadership in tech startups, with 3 practical examples"
```

**Adjust tone**:
```
Follow-up: "Rewrite this in a more conversational, less formal tone"
```

**Change format**:
```
Follow-up: "Convert this into a bullet-point list with brief explanations"
```

**Add constraints**:
```
Follow-up: "Shorten this to exactly 150 words while keeping the main points"
```

### 9.3 When to Stop Iterating

- Output meets your needs
- Further changes make it worse
- You've tried 4-5 different approaches
- Time to try a different tool or method

---

## 10. Advanced Prompt Patterns

### 10.1 The Template Pattern

Create reusable templates with placeholders:

```
Act as a [ROLE]. Create a [OUTPUT TYPE] about [TOPIC] for [AUDIENCE].

Requirements:
- Tone: [TONE]
- Length: [LENGTH]
- Include: [SPECIFIC ELEMENTS]
- Format: [FORMAT]
```

### 10.2 The Constraint Pattern

Use constraints to guide output:

```
Write a product description with these constraints:
- Exactly 100 words
- Must mention "eco-friendly" and "durable"
- Target audience: outdoor enthusiasts
- Avoid: technical jargon
- Include: one specific benefit
```

### 10.3 The Perspective Pattern

Request multiple viewpoints:

```
Analyze this business decision from three perspectives:
1. Financial impact
2. Employee morale
3. Customer experience

For each, provide pros and cons.
```

### 10.4 The Socratic Pattern

Use questions to guide AI:

```
I want to understand climate change better. Instead of explaining it to me, ask me 5 questions that will help me think through the key concepts. After I answer each, provide feedback and the next question.
```

---

## 11. Combining Techniques

### 11.1 Powerful Combinations

**Role + Few-Shot**:
```
Act as a professional copywriter.

Here are examples of our brand voice:
[Example 1]
[Example 2]

Now write: [task]
```

**Chain-of-Thought + Verification**:
```
Solve this problem step by step, then verify your answer by solving it a different way.
```

**Context + Constraints + Few-Shot**:
```
Context: [background]

Examples of desired style:
[Example 1]
[Example 2]

Constraints:
- Length: 200 words
- Tone: Professional
- Must include: [elements]

Task: [what to create]
```

---

## 12. Troubleshooting Advanced Prompts

### Problem: Too complex, AI gets confused

**Solution**: Break into smaller prompts (use chaining)

### Problem: Inconsistent results

**Solution**: Add more constraints and examples (few-shot)

### Problem: Missing key information

**Solution**: Add explicit context and requirements

### Problem: Wrong reasoning

**Solution**: Use chain-of-thought to see where it goes wrong

### Problem: Not matching style

**Solution**: Use few-shot with clear style examples

---

## Key Takeaways

1. ✅ **Zero-shot**: Quick tasks, no examples needed
2. ✅ **Few-shot**: Specific format/style, provide 2-5 examples
3. ✅ **Chain-of-thought**: Complex reasoning, ask for step-by-step
4. ✅ **Prompt chaining**: Break complex tasks into steps
5. ✅ **Reverse prompting**: Use AI to improve your prompts
6. ✅ **Always verify**: Especially facts, statistics, citations
7. ✅ **Iterate**: First prompt rarely perfect
8. ✅ **Combine techniques**: More powerful together

---

## Practice Recommendations

- Try each technique separately first
- Compare zero-shot vs. few-shot for same task
- Build a library of successful prompt patterns
- Document what works for different tasks
- Share and learn from others' techniques

---

**Next**: [Module 4: Ethics, Law & Societal Impact](../04-ethics-and-society/concepts.md)
