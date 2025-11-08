# Prompt for Listing All Major Subtopics of a Topic 


#### JavaScript Code for Creating Dynamic Prompt 

```js
const topic = 'JavaScript'; 
// e.g. 'JavaScript', 'React', 'Node.js', 'C++', 'Databases'

const listingType = 'interview'
// 'interview' or 'learning' or 'learning as a beginner'

const LISTING_TYPE = listingType ? ` ${listingType}` : ''

const PROMPT = `
List all the important${LISTING_TYPE} relevant subtopics within ${topic}. 
Group them logically (e.g., fundamentals, advanced concepts, performance, debugging, ecosystem tools, etc.).

For each subtopic, include:
- A short one-line description of what it covers  
- The type of questions interviewers typically ask (conceptual, coding, design, optimization, etc.)  
- Optional: one key example or question to illustrate it

Keep it concise, well-structured, and practical — like a roadmap for someone preparing ${topic}${LISTING_TYPE} seriously.
`;

console.log(PROMPT);
```