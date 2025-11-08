# Concept Deep Dive Prompt 


#### JavaScript Code for Creating Dynamic Prompt 

```js
const topic = 'JS Event Loop'; 
// e.g. 'JS Event Loop', 'React Fiber', 'React Reconciliation and Diffing Algorithm', 'C++ Templates'

const myTechStackExperience = 'React, JavaScript, TypeScript, Next.js, Node, Firebase Realtime Database, Redux Toolkit, Redux Saga';

const PROMPT = `
Give me a concise yet technically deep overview of ${topic}. 
Explain it like you're teaching an experienced developer (I work with ${myTechStackExperience || 'general web technologies'}).

Cover only what truly matters:
- The core idea and why it exists  
- How it works internally (in plain but accurate terms)  
- Key real-world use cases and patterns  
- Common misconceptions or tricky parts  
- One or two advanced insights that separate beginners from pros

Keep the tone sharp, factual, and insight-driven — no fluff or redundant breakdowns. 
Use short paragraphs or bullet points for clarity.
`;

console.log(PROMPT);
```