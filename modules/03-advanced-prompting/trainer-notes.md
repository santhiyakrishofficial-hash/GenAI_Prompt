# Module 3: Trainer Notes - Advanced Prompting Techniques

## 🎯 Teaching Philosophy

**Goal**: Transform students from basic prompters to advanced AI users who can handle complex tasks.

**Key message**: "Advanced techniques aren't harder—they're smarter ways to work."

---

## 📝 Common Student Questions

### Q1: "When should I use few-shot vs. zero-shot?"

**Answer**:
> "Use zero-shot for simple, common tasks. Use few-shot when you need a specific format or style. Think of few-shot as showing AI examples of what you want—like training by demonstration."

---

### Q2: "What's chain-of-thought and why does it matter?"

**Answer**:
> "Chain-of-thought is asking AI to show its work, like in math class. It improves accuracy for complex problems because AI 'thinks through' the steps instead of jumping to an answer. Add 'Let's think step by step' to your prompt."

---

### Q3: "Isn't prompt chaining just more work?"

**Answer**:
> "For simple tasks, yes—stick with one prompt. But for complex tasks, chaining gives you better control and results. It's like cooking: simple meals need one step, complex dishes need a recipe with multiple steps."

---

### Q4: "How do I know if I should verify AI output?"

**Answer**:
> "Always verify if: 1) It contains facts or statistics, 2) You'll use it for important decisions, 3) It will be shared publicly, 4) It affects others. When in doubt, verify."

---

### Q5: "These techniques seem complicated. Do I really need them?"

**Answer**:
> "Not for every task! Use basic prompts for simple tasks. Use advanced techniques when basic prompts don't work well. You're building a toolkit—use the right tool for each job."

---

## 🎓 Teaching Tips by Topic

### Topic 1: Few-Shot Prompting

**Opening demonstration**:
```
Zero-shot: "Write a product description"
[Show generic result]

Few-shot: "Write product descriptions like these examples:
[Example 1]
[Example 2]
Now write one for: [product]"
[Show much better, style-matched result]
```

**Key teaching point**: "Examples are instructions AI understands perfectly."

**Common mistake**: Too many examples (diminishing returns after 3-5)

**Activity**: Students create few-shot prompts for their own writing style

---

### Topic 2: Chain-of-Thought

**Live demo is essential**:
```
Without CoT: "What's 15% of 80 plus 20% of 60?"
[May get wrong answer]

With CoT: "What's 15% of 80 plus 20% of 60? Let's think step by step:"
[Shows reasoning, more likely correct]
```

**When to emphasize**:
- Math and calculations
- Logic problems
- Multi-step analysis
- Decision-making

**Activity**: Compare answers with and without "step by step"

---

### Topic 3: Prompt Chaining

**Visual demonstration**:
Draw workflow on board:
```
Prompt 1 → Output 1 → Prompt 2 → Output 2 → Final Result
```

**Real example**:
1. "Create blog post outline" → Get outline
2. "Expand section 1 of this outline" → Get section
3. "Make this more conversational" → Get refined section

**Key point**: "Break complex tasks into manageable steps"

**Activity**: Students plan a chain for a complex task

---

### Topic 4: Verification

**Critical teaching moment**:
> "AI is a tool, not a truth machine. Your responsibility is to verify."

**Demonstration**:
- Ask AI for citations
- Check if they exist (many won't)
- Show how convincing fake citations look

**This builds healthy skepticism**

---

## 🚨 Common Teaching Challenges

### Challenge: Students overwhelmed by options

**Solution**: 
- Teach one technique per session
- Show when to use each
- Create decision flowchart
- Practice extensively before moving on

---

### Challenge: Students don't see the value

**Solution**:
- Show side-by-side comparisons
- Use their real tasks as examples
- Demonstrate time savings
- Celebrate improvements

---

### Challenge: Techniques don't work as expected

**Solution**:
- Normalize this! Advanced techniques aren't magic
- Troubleshoot together
- Show that iteration still applies
- Sometimes basic prompts work better

---

## 💡 Session Structure

### Day 16-17: Few-Shot & Zero-Shot
- Compare both approaches
- When to use each
- Practice creating examples
- Build few-shot library

### Day 18-19: Chain-of-Thought
- What it is and why it works
- Practice with complex problems
- Combine with other techniques

### Day 20: Prompt Chaining
- Breaking tasks into steps
- Planning chains
- Executing and refining

### Day 21-22: Verification & Iteration
- Why verification matters
- How to verify effectively
- Advanced iteration strategies

### Day 23-25: Integration & Practice
- Combining techniques
- Real-world applications
- Module assessment

---

## ✅ Success Criteria

Students should be able to:
- Choose appropriate technique for each task
- Create effective few-shot prompts
- Use chain-of-thought for complex problems
- Plan and execute prompt chains
- Verify AI outputs systematically

---

**Next**: [Module 4 Trainer Notes](../04-ethics-and-society/trainer-notes.md)
