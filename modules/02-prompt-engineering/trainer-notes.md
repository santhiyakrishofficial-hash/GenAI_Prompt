# Module 2: Trainer Notes - Basic Prompt Engineering

## 🎯 Teaching Philosophy for This Module

**Goal**: Transform students from AI users to AI prompt engineers.

By the end of this module, students should feel confident writing effective prompts and understand that **iteration is normal and expected**.

---

## 📝 Common Student Questions & Answers

### About Prompts

#### Q1: "How do I know if my prompt is good?"

**Answer**:
> "A good prompt gets you the result you want. If the AI's response is helpful and accurate, your prompt worked. If not, refine it. There's no single 'perfect' prompt—what matters is whether it achieves your goal."

**Follow-up**: Show before/after examples

---

#### Q2: "Do I need to use special words or commands?"

**Answer**:
> "No magic words needed! Write prompts like you're talking to a knowledgeable assistant. Be clear, specific, and polite. Natural language works best."

**Avoid**: Technical jargon about "tokens" or "parameters"

---

#### Q3: "Why does the same prompt give different answers?"

**Answer**:
> "AI is probabilistic, not deterministic. It's like asking three different experts the same question—you might get slightly different but valid answers. This is normal, not a bug."

**Teaching moment**: This is why iteration and refinement matter

---

#### Q4: "How long should my prompt be?"

**Answer**:
> "As long as needed to be clear, but no longer. Sometimes one sentence works. Sometimes you need a paragraph with context. Quality over quantity—be specific, not just lengthy."

**Rule of thumb**: If you can remove words without losing clarity, do it

---

#### Q5: "Can I just tell AI 'make it better'?"

**Answer**:
> "You can, but you'll get better results if you're specific about what 'better' means. Better how? More formal? Shorter? More detailed? More creative? Tell AI exactly what you want."

---

### About Image Prompting

#### Q6: "Why doesn't my image look like I imagined?"

**Answer**:
> "AI interprets your words literally. If you say 'a dog,' it picks a random dog. If you say 'a golden retriever puppy sitting in grass, sunny day, photorealistic,' you get much closer to your vision. Details matter."

**Activity**: Show progression from vague to detailed prompt

---

#### Q7: "What's the difference between 'photorealistic' and 'artistic'?"

**Answer**:
> "Photorealistic means it should look like a real photograph. Artistic means it can look like a painting, drawing, or stylized art. Think of it as telling AI whether you want a photo or a painting."

---

### About Iteration

#### Q8: "I tried once and it didn't work. Is AI bad at this task?"

**Answer**:
> "Probably not! Prompt engineering is iterative. Even experts rarely get perfect results on the first try. Look at what didn't work, adjust your prompt, and try again. Each attempt teaches you something."

**Critical mindset shift**: Iteration is the process, not failure

---

#### Q9: "How many times should I try before giving up?"

**Answer**:
> "If you've tried 3-4 different approaches and it's still not working, either:
> 1. The task might not be suitable for AI
> 2. You might need a different tool
> 3. You might need to break it into smaller steps
> 
> But don't give up after one attempt!"

---

## 🎓 Teaching Tips by Topic

### Topic 1: What is a Prompt?

**Opening hook**:
> "Imagine you have an incredibly knowledgeable assistant who knows millions of facts but has never met you. How would you ask them for help? That's prompting."

**Do**:
- Start with simple examples
- Show bad → good transformations
- Let students try immediately
- Celebrate improvements

**Don't**:
- Overwhelm with theory
- Use technical terms
- Make it seem complicated
- Skip hands-on practice

**Live Demo** (Essential):
```
Bad: "Write about dogs"
[Show generic, unfocused result]

Good: "Write a 200-word article about why golden retrievers make great family pets, using a friendly tone"
[Show focused, useful result]
```

**Discussion**: What made the difference?

---

### Topic 2: Elements of Effective Prompts

**Key Framework** (Teach this explicitly):
```
[Task] + [Context] + [Format] + [Tone] + [Constraints]
```

**Teaching approach**:
1. Introduce one element at a time
2. Show example with just that element
3. Build up to complete prompt
4. Students practice each element

**Activity**: "Prompt Building Blocks"
- Give students a vague prompt
- Add one element at a time
- See how output improves
- Discuss which elements matter most

**Common mistake**: Students add too much unnecessary detail
**Fix**: "More specific, not necessarily longer"

---

### Topic 3: Types of Prompts

**Don't**: Lecture about all types at once
**Do**: Introduce through use cases

**Sequence**:
1. **Day 1**: Content creation (most common)
2. **Day 2**: Transformation (rewriting, summarizing)
3. **Day 3**: Ideation and Q&A
4. **Day 4**: Image prompts
5. **Day 5**: Practice and integration

**For each type**:
- Show 2-3 examples
- Students try immediately
- Share results
- Discuss what worked

---

### Topic 4: Image Prompting

**Critical teaching point**:
> "Image AI is literal. It doesn't guess what you mean—it creates exactly what you describe."

**Progression** (teach in this order):
1. **Subject**: What is in the image?
2. **Style**: How should it look?
3. **Details**: Specific characteristics
4. **Composition**: How is it arranged?
5. **Lighting/Mood**: Atmosphere

**Activity**: "Build an Image Prompt"
- Start: "A cat"
- Add style: "A cat, watercolor painting"
- Add details: "An orange tabby cat, watercolor painting"
- Add composition: "An orange tabby cat sitting on a windowsill, watercolor painting"
- Add mood: "An orange tabby cat sitting on a windowsill, watercolor painting, soft morning light, peaceful atmosphere"

**Show results at each stage**

---

### Topic 5: Common Mistakes

**Teaching approach**: Show mistakes, not just successes

**Live "Failure" Demos** (Very effective):
1. Too vague: "Tell me about technology"
2. Too complex: [Show overly complicated prompt]
3. No context: "Write an email to John"
4. Wrong tool: Asking ChatGPT for real-time stock prices

**After each**: 
- Why didn't this work?
- How would you fix it?
- Students suggest improvements

**Key message**: "Mistakes are data. They tell you what to adjust."

---

## 🎯 Session Structure Recommendations

### Day 6: Introduction to Prompting

**Morning (9:00-12:00)**:
- What is a prompt? (30 min)
- Elements of effective prompts (60 min)
- Live demos and practice (90 min)

**Afternoon (1:00-4:30)**:
- Content creation prompts (60 min)
- Hands-on practice (90 min)
- Share and discuss (60 min)

**Key activity**: Everyone writes 3 prompts, shares best one

---

### Day 7: Transformation Prompts

**Morning**: 
- Rewriting and tone adjustment
- Summarization techniques
- Translation and simplification

**Afternoon**:
- Practice with real content
- Before/after comparisons
- Peer feedback

**Key activity**: Transform the same text 3 different ways

---

### Day 8: Ideation & Q&A Prompts

**Morning**:
- Brainstorming with AI
- Question formulation
- Getting explanations

**Afternoon**:
- Creative ideation session
- Learning new topics with AI
- Building personal prompt library

**Key activity**: Use AI to learn something new

---

### Day 9: Image Prompting

**Morning**:
- Image prompt elements
- Style and composition
- Iterating on images

**Afternoon**:
- Hands-on image creation
- Prompt refinement
- Creative projects

**Key activity**: Create 3 images, show progression

---

### Day 10: Integration & Practice

**Morning**:
- Review all prompt types
- Common mistakes workshop
- Troubleshooting session

**Afternoon**:
- Mini-project work
- Prompt library building
- Module assessment

**Key activity**: Create personal prompt collection

---

## 🚨 Common Teaching Challenges

### Challenge 1: Students expect perfection on first try

**Solution**:
- Normalize iteration from Day 1
- Show your own iterations
- Celebrate improvements, not just final results
- Use phrase: "Prompting is a conversation, not a command"

---

### Challenge 2: Wide variation in results

**Solution**:
- Explain probabilistic nature
- Show that variation can be good (creativity)
- Teach when consistency matters vs. when it doesn't
- Demonstrate temperature/settings if appropriate

---

### Challenge 3: Students frustrated with image generation

**Solution**:
- Start with very simple images
- Build complexity gradually
- Show that even "bad" results teach you something
- Emphasize: image AI is hardest to control

---

### Challenge 4: "Why isn't there a formula?"

**Solution**:
> "There are patterns and best practices, but no single formula because every task is different. That's why we learn principles, not recipes. You're developing a skill, not following instructions."

---

### Challenge 5: Students copy-paste without understanding

**Solution**:
- Require students to explain their prompts
- Ask: "Why did you include that detail?"
- Have students modify prompts, not just use them
- Build from scratch before using templates

---

## 💡 Engagement Strategies

### Make it Competitive (Fun way)
- "Prompt Olympics": Who can get best result for same task?
- Vote on best outputs
- Discuss winning strategies

### Make it Personal
- Use prompts relevant to students' fields
- Let them choose their own topics
- Build prompts for real needs

### Make it Collaborative
- Pair programming for prompts
- Share prompt libraries
- Peer review of prompts

### Make it Visual
- Show outputs on screen
- Create before/after galleries
- Display progression of iterations

---

## 📊 Assessment Indicators

### Students are doing well if they:
- ✅ Write specific, clear prompts
- ✅ Iterate without frustration
- ✅ Explain their prompt choices
- ✅ Identify what's missing in vague prompts
- ✅ Use appropriate prompt types for tasks
- ✅ Build personal prompt library

### Warning signs:
- ❌ Give up after one attempt
- ❌ Write vague prompts repeatedly
- ❌ Don't understand why prompts fail
- ❌ Copy without adapting
- ❌ Frustrated by iteration

---

## 🎬 Essential Demonstrations

### Demo 1: Prompt Evolution
Show same task with 5 iterations:
1. Vague prompt → poor result
2. Add task clarity → better
3. Add context → better still
4. Add format → much better
5. Add tone → perfect

**Point**: Each addition improves output

---

### Demo 2: The Power of Examples
```
Without example:
"Write in a professional tone"
[Show result]

With example:
"Write in a professional tone. Example of the tone I want: 'We appreciate your inquiry and will respond within 24 hours.'"
[Show improved result]
```

---

### Demo 3: Image Prompt Specificity
Create 4 images:
1. "A house"
2. "A modern house"
3. "A modern house with large windows"
4. "A modern house with large windows, surrounded by trees, sunset lighting, architectural photography style"

**Show progression visually**

---

## 🔧 Troubleshooting Guide

### Problem: AI gives wrong information
**Diagnosis**: Hallucination or outdated knowledge
**Solution**: Teach verification, use AI for format/style not facts

### Problem: Output too generic
**Diagnosis**: Prompt too vague
**Solution**: Add specific details, examples, constraints

### Problem: Output too long/short
**Diagnosis**: No length specified
**Solution**: Add word count or length constraint

### Problem: Wrong tone
**Diagnosis**: Tone not specified or unclear
**Solution**: Be explicit, provide examples

### Problem: Inconsistent results
**Diagnosis**: Normal AI behavior
**Solution**: Explain probabilistic nature, use more specific prompts

---

## 📚 Recommended Resources for Students

**During Module 2**:
- Prompt library (already created)
- Examples from class
- Their own successful prompts

**For practice**:
- Daily prompt challenge
- Prompt journal
- Peer prompt exchange

---

## ✅ Module Success Criteria

Module 2 is successful if students:
1. ✅ Understand prompt structure
2. ✅ Can write effective prompts for common tasks
3. ✅ Iterate comfortably without frustration
4. ✅ Recognize and fix common mistakes
5. ✅ Have built personal prompt library
6. ✅ Feel confident experimenting

---

## 🎯 Transition to Module 3

**Bridge to advanced techniques**:
> "You now know how to write good prompts. In Module 3, we'll learn advanced techniques like few-shot prompting, chain-of-thought, and prompt chaining. These are power tools for complex tasks."

**Preview**:
- Zero-shot vs. few-shot
- Breaking complex tasks into steps
- Verification methods

---

**Remember**: Prompting is a skill, not knowledge. Students need practice, not just information.

**Your role**: Coach, not lecturer. Guide their experimentation.

**Next**: [Module 3 Trainer Notes](../03-advanced-prompting/trainer-notes.md)
