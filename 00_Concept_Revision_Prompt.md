# Concept Revision Prompt 


#### JavaScript Code for Creating Dynamic Prompt 

```js
const topic = '';

const PROMPT = `
I have strong knowledge of ${topic}, but I haven't worked on it recently. 
I want to stay sharp and interview-ready by revising its core concepts, practical implementations, and real-world use cases.

Please generate **one** of the following (choose the most valuable option for this topic):
- 2 short, practical coding exercises, OR  
- 3 high-quality interview-style Q&A questions, OR  
- 1 small hands-on coding task that requires logical thinking and implementation.

Focus on ${topic}'s **core principles**, **common pitfalls**, **inbuilt functions**, and **practical applications**.  
Ensure the questions or tasks are:
- concise yet thought-provoking,  
- self-contained (no external context needed), and  
- balanced between conceptual understanding and coding practice.

Format the response clearly using numbered points or sections.
`;

console.log(PROMPT);
```