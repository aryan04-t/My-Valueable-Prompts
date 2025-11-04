# Concept Revision Prompt 


#### JavaScript Code for Creating Dynamic Prompt 

```js
// Concept Revision Dynamic Prompt Generator

const topic = ''; 
// e.g. 'React', 'C++ STL', 'Node.js', 'JavaScript', 'Redux-Saga', etc.

const difficulty = 'intermediate'; 
// 'beginner' | 'intermediate' | 'advanced'

const PROMPT = `
I have strong knowledge of ${topic}, but I haven't worked on it recently. 
I want to stay sharp and interview-ready by revising its core concepts, practical implementations, and real-world use cases.

Please generate one of the following (choose whichever is most valuable for this topic and difficulty level):
- 2 short, practical coding exercises, OR 
- 3 high-quality interview-style Q&A questions, OR 
- 1 small hands-on coding task that requires logical thinking and implementation.

Adapt the difficulty based on this setting: ${difficulty}  
Here’s how to interpret it:
- Beginner → Focus on syntax, basic concepts, and common use-cases.  
- Intermediate → Mix conceptual reasoning with real-world coding examples and small edge cases.  
- Advanced → Include performance considerations, design patterns, and tricky edge-case scenarios.

Focus on ${topic}'s core principles, common pitfalls, inbuilt functions, and practical applications.  
Ensure the questions or tasks are:
- concise yet thought-provoking,  
- self-contained (no prior context required), and  
- balanced between conceptual depth and coding practice.

Format your response clearly with numbered sections and short explanations after each answer or solution.
`;

console.log(PROMPT);
```