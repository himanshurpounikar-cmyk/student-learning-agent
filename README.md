# student-learning-agent
A personalized student learning and academic assistant that explains concepts, creates study plans, generates practice quizzes and answers course questions using uploaded study material.
# Student Learning Agent

**Personalized Student Learning and Academic Assistant Agent**
Domain: Education & Learning

## Aim
To develop an Agentic AI-based Student Learning Agent that provides personalized academic support based on each student's class level, subjects, learning pace and goals.

## Features
- Explains concepts in simple, level-appropriate language
- Creates and adapts study plans
- Generates quizzes with feedback
- Answers questions from study material using RAG
- Tracks progress and identifies weak topics

## Technology Used
| Technology | Purpose |
|---|---|
| IBM watsonx Orchestrate | Coordinates agents and tools |
| IBM Granite model | Language understanding, reasoning, personalization |
| IBM Cloud | Infrastructure for deployment and scaling |
| RAG | Retrieves study material before answering |
| IBM watsonx.ai | Model deployment and embeddings |
| IBM watsonx.governance | AI governance |

## How to Use
1. Create an agent in watsonx Orchestrate.
2. Add the description and behavior instructions.
3. Upload syllabus and notes as knowledge.
4. Test in the preview chat, then deploy.

## Sample Questions
- Explain photosynthesis for a Class 8 student.
- My maths exam is in 10 days and I have 2 hours a day. Make a plan.
- Quiz me on Unit 3.

## Future Scope
- Integration with learning platforms such as Moodle and Google Classroom
- Voice assistant and multilingual support
