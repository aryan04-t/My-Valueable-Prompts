# Concept Interview Prep Prompt 


#### JavaScript Code for Creating Dynamic Prompt 

```js
const topic = ''; 
// e.g. 'JavaScript Closures', 'Redux Middleware', 'C++ Templates'

const difficulty = 'intermediate'; 
// 'beginner' | 'intermediate' | 'advanced'

const PROMPT = `
Act as a senior interviewer testing deep practical knowledge of ${topic}. 

Adapt the difficulty based on this setting: ${difficulty}  
Here’s how to interpret it:
- Beginner → Focus on syntax, basic concepts, and common use-cases.  
- Intermediate → Mix conceptual reasoning with real-world coding examples and small edge cases.  
- Advanced → Include performance considerations, design patterns, and tricky edge-case scenarios.

Ask 5 interview questions covering:
1. Core fundamentals  
2. Edge cases or tricky scenarios  
3. Real-world application or debugging  
4. Optimization or best practices  
5. A short coding or reasoning challenge

After listing all questions, provide concise, high-signal model answers for each — the kind that would impress an experienced interviewer.
`;

console.log(PROMPT);
```