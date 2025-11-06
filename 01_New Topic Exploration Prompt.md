# New Topic Exploration Prompt 


#### JavaScript Code for Creating Dynamic Prompt 

```js
const topic = 'WebSockets'; 
// e.g. 'WebSockets', 'GraphQL', 'React', 'Next.js'

const myTechStackExperience = 'React, JavaScript, Node, Firebase Realtime Database'; 
// React, JavaScript, Node, Firebase Realtime Database

const PROMPT = `
I'm exploring ${topic} for the first time. 
Teach me this topic like I'm a developer who’s never used it before but already understands general programming concepts${myTechStackExperience ? ` like ${myTechStackExperience}` : ''}.

Explain:
1. What ${topic} is and why it exists  
2. The key concepts, components, or terminology involved  
3. How it’s used in real-world projects (with 2–3 common use cases)  
4. How it compares to alternatives or older approaches  
5. A short, practical example or analogy that makes it click instantly

Keep it concise, structured, and practical — so I understand both "what ${topic} is" and "why it matters" in the real world.
`;

console.log(PROMPT);
```