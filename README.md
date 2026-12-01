# Ex.No.7 – Develop a Prompt-Based Application Tailored to Personal Needs

**NAME:** KAVIRAJ P

**Register No.:** 212225230135

## Aim

To develop a prompt-based application using ChatGPT to organize daily tasks, schedule reminders, suggest wellness tips, answer general queries, and adapt to changing user preferences. The experiment demonstrates the progression from basic to advanced prompt designs and their corresponding outputs using Large Language Models (LLMs).

## AI Tools Required

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Python IDLE / Google Colab
5. Visual Studio Code (Optional)

## Explanation

A prompt-based application is an AI-powered application that uses user instructions to perform specific tasks. It works with Large Language Models (LLMs) to understand natural language, process user requests, and generate meaningful responses.

In this experiment, a Personal Productivity Assistant is designed using ChatGPT. The assistant helps users manage their daily activities, organize academic tasks, schedule reminders, provide wellness suggestions, and answer general questions.

The main purpose of this application is to improve personal productivity, save time, reduce workload, and help users maintain a balance between academic and personal activities.

**Main Application Prompt:**

"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user's changing preferences over time. It should provide clear, simple, accurate, and personalized responses."

## Procedure

1. Define the core requirements and functionalities of a personal productivity assistant.
2. Select an appropriate Large Language Model such as ChatGPT.
3. Construct effective prompts for different tasks.
4. Generate responses using simple and advanced prompt techniques.
5. Simulate natural user interaction through a simple interface or command-line system.
6. Collect user feedback and modify prompts based on the responses.
7. Integrate basic memory to simulate preference adaptation.
8. Evaluate the generated outputs based on accuracy, relevance, clarity, and usefulness.
9. Analyze how prompt engineering improves the performance of the application.

## 1. Requirement Analysis

The Personal Productivity Assistant should provide the following functionalities:

### Functional Requirements

- Accept user instructions through natural language.
- Add, update, and organize daily tasks.
- Arrange tasks according to priority and deadlines.
- Generate daily and weekly schedules.
- Identify overlapping appointments.
- Provide reminders for important activities.
- Suggest daily wellness tips.
- Answer general and academic questions.
- Adapt responses based on user preferences.

### Non-Functional Requirements

- Simple and user-friendly interaction.
- Fast response generation.
- Accurate and relevant information.
- Easy modification of tasks.
- Privacy and protection of user information.
- Flexible and adaptable prompt design.

## 2. Prompt Design and Development

Prompt engineering is the process of creating effective instructions to obtain accurate and useful responses from AI tools.

Different prompting techniques are used to develop the Personal Productivity Assistant.

### A. Basic Prompting

**Prompt:**

"Act as a personal assistant and help me organize my daily activities. Suggest a simple daily schedule for a college student."

**Expected Output:**

A daily schedule is generated with time slots for attending classes, completing assignments, studying, exercising, and taking breaks.

### B. Role-Based Prompting

**Prompt:**

"Act as an experienced personal productivity coach. Help me manage my academic activities, organize assignments, prepare for examinations, and maintain a balanced daily routine. Provide practical suggestions in simple English."

**Expected Output:**

The AI assistant provides personalized productivity suggestions, including:

1. Prepare a daily study timetable.
2. Complete important assignments before deadlines.
3. Allocate separate time for examination preparation.
4. Take regular breaks during study sessions.
5. Review completed tasks at the end of the day.

### C. Context-Based Prompting

**Prompt:**

"I am a second-year engineering student. I have college classes during the daytime and limited free time in the evening. Create a realistic daily timetable that includes assignment completion, programming practice, examination preparation, exercise, and relaxation."

**Expected Output:**

| Time | Activity |
|---|---|
| 6:00 AM – 7:00 AM | Morning routine |
| 7:00 AM – 8:00 AM | Breakfast and preparation |
| 8:00 AM – 4:00 PM | College activities |
| 4:00 PM – 5:00 PM | Rest and refreshment |
| 5:00 PM – 6:00 PM | Assignment completion |
| 6:00 PM – 7:00 PM | Programming practice |
| 7:00 PM – 8:00 PM | Dinner and relaxation |
| 8:00 PM – 9:00 PM | Examination preparation |
| 9:00 PM – 9:30 PM | Review daily activities |

### D. Step-by-Step Prompting

**Prompt:**

"Help me organize my daily activities. First, identify my important tasks. Second, arrange them according to priority. Third, assign suitable time slots. Finally, generate a daily schedule with breaks."

**Expected Output:**

The AI assistant identifies important tasks, prioritizes them, assigns suitable time slots, and generates an organized daily timetable.

## 3. Daily Task Manager

The Daily Task Manager helps users add, organize, prioritize, and track their daily activities.

**Prompt:**

"Act as an intelligent task management assistant. Accept tasks through natural language, organize them based on priority and deadlines, and generate a list of pending and completed tasks. Highlight urgent tasks that need immediate attention."

**Example Input:**

"I need to complete my Python assignment by 5 PM, prepare for tomorrow's seminar by 7 PM, and revise operating system concepts by 9 PM."

**Expected Output:**

### Daily Task List

| Time | Task | Priority | Status |
|---|---|---|---|
| 5:00 PM | Complete Python Assignment | High | Pending |
| 7:00 PM | Prepare for Seminar | High | Pending |
| 9:00 PM | Revise Operating Systems | Medium | Pending |

**Additional Features:**

- Add new tasks.
- Modify existing tasks.
- Mark tasks as completed.
- Identify overdue activities.
- Generate daily task summaries.
- Highlight high-priority activities.

## 4. Smart Scheduler and Reminder System

The Smart Scheduler helps users organize their daily schedules and identify overlapping activities.

**Prompt:**

"Act as a smart scheduling assistant. Understand my daily activities and arrange them according to their time and importance. Identify overlapping schedules, suggest suitable free time slots, and recommend an improved timetable."

**Example Input:**

"Schedule project work from 2 PM to 4 PM, seminar preparation from 3 PM to 5 PM, and programming practice from 6 PM to 7 PM."

**Expected Output:**

### Schedule Analysis

| Activity | Start Time | End Time |
|---|---|---|
| Project Work | 2:00 PM | 4:00 PM |
| Seminar Preparation | 3:00 PM | 5:00 PM |
| Programming Practice | 6:00 PM | 7:00 PM |

**Conflict Detection:**

- Project work and seminar preparation overlap from 3 PM to 4 PM.
- Programming practice has no scheduling conflict.

**Suggested Schedule:**

- 2:00 PM – 3:00 PM: Project Work
- 3:00 PM – 5:00 PM: Seminar Preparation
- 5:00 PM – 6:00 PM: Break and relaxation
- 6:00 PM – 7:00 PM: Programming Practice

**Additional Features:**

1. Identify scheduling conflicts.
2. Suggest available time slots.
3. Organize academic activities.
4. Generate daily schedules.
5. Provide reminder suggestions.

*Note: The prompt generates reminder plans; actual notifications require integration with a reminder or calendar service.*

## 5. Wellness Tips Generator

The Wellness Tips Generator provides suggestions to maintain a healthy lifestyle and improve physical and mental well-being.

**Prompt:**

"Act as a personal wellness assistant. Suggest practical daily wellness tips related to hydration, physical activity, healthy food, sleep, and screen-time management. Keep the suggestions simple and suitable for college students."

**Expected Output:**

### Daily Wellness Recommendations

**1. Hydration**
- Drink sufficient water throughout the day.
- Avoid excessive consumption of sugary drinks.

**2. Physical Activity**
- Walk for at least 20–30 minutes.
- Perform simple stretching exercises.
- Avoid sitting continuously for long periods.

**3. Healthy Food**
- Eat balanced meals.
- Include fruits and vegetables.
- Avoid frequently consuming junk food.

**4. Sleep Management**
- Maintain a regular sleeping schedule.
- Avoid excessive mobile phone usage before bedtime.
- Get sufficient sleep.

**5. Screen-Time Management**
- Take short breaks during continuous computer usage.
- Follow the 20-20-20 rule to reduce eye strain.
- Maintain proper sitting posture.

## 6. General Query Assistant

The General Query Assistant answers users' everyday questions and provides useful information.

**Prompt:**

"Act as an intelligent general-purpose assistant. Answer user questions accurately and clearly. Use simple English, provide examples when necessary, and organize the information using headings and bullet points."

**Example Input:**

"What are the benefits of time management for engineering students?"

**Expected Output:**

Time management is important for engineering students because it helps them complete academic activities efficiently.

**Benefits:**

1. Improves productivity.
2. Reduces academic stress.
3. Helps complete assignments on time.
4. Improves examination preparation.
5. Creates a balance between studies and personal activities.
6. Develops discipline and responsibility.

## 7. Preference Adaptation and Memory

Preference adaptation allows the assistant to modify its responses according to the user's preferences and feedback.

**Prompt:**

"Act as an adaptive personal productivity assistant. During this interaction, use the following preferences: I prefer simple English, short explanations, evening study schedules, and practical suggestions. Adapt your future responses according to these preferences. If my preferences change, update your suggestions accordingly."

**Example Input:**

"I prefer studying programming in the evening and want short explanations instead of lengthy answers."

**Expected Output:**

**User Preference Profile:**

- Language: Simple English.
- Response Style: Short and clear.
- Study Preference: Evening.
- Learning Method: Practical examples.

**Adapted Response:**

The assistant will suggest programming practice during evening hours and provide short explanations with practical examples.

## 8. Natural Language Interaction

The assistant accepts instructions in natural language instead of requiring users to follow complicated commands.

**Example Conversation:**

**User:** I have three assignments to complete today. Help me organize them.

**AI Assistant:** Sure! I can help you organize your assignments. Please prioritize the tasks based on their deadlines and importance.

**User:** Python assignment is due tomorrow, database assignment is due next week, and my AI assignment is due today.

**AI Assistant:** Here is your priority list:

1. AI Assignment – High Priority.
2. Python Assignment – High Priority.
3. Database Assignment – Medium Priority.

**User:** Give me a timetable.

**AI Assistant:** Suggested timetable:

- 5:00 PM – 6:30 PM: Complete AI Assignment.
- 6:30 PM – 7:00 PM: Break.
- 7:00 PM – 8:00 PM: Complete Python Assignment.
- 8:00 PM – 8:30 PM: Review completed work.
- Database assignment can be scheduled for another day.

## 9. User Feedback and Adaptation

User feedback helps improve the assistant's responses and makes the application more useful.

**Prompt:**

"Ask the user whether the generated daily schedule is useful. Collect feedback and modify the schedule based on the user's suggestions."

**Example Input:**

"The schedule is too busy. I need more break time."

**Expected Output:**

The assistant modifies the timetable by adding additional break periods and reducing continuous study sessions.

**Feedback Analysis:**

- Original Schedule: Less break time.
- User Feedback: More relaxation time required.
- Modified Schedule: Additional breaks included.
- Improvement: Better balance between study and relaxation.

## 10. Testing and Validation

The application is tested using different user inputs to evaluate its performance.

| Test Case | User Input | Expected Output |
|---|---|---|
| 1 | Add a Python assignment at 5 PM | Task added to the task list |
| 2 | Create a daily timetable | Organized daily schedule |
| 3 | Schedule two overlapping activities | Conflict identification |
| 4 | Suggest healthy habits | Daily wellness tips |
| 5 | Explain time management | Clear general answer |
| 6 | Change study preference to evening | Updated schedule |
| 7 | Request pending task summary | List of pending tasks |
| 8 | Provide negative feedback about schedule | Modified timetable |

## 11. Expected Output – Personal Productivity Assistant Features

### A. Daily Task Manager

- Accepts tasks through natural language.
- Organizes tasks according to priority and deadlines.
- Provides daily summaries.
- Tracks completed and pending activities.
- Identifies urgent tasks.

### B. Smart Scheduler

- Creates daily and weekly schedules.
- Organizes appointments and activities.
- Identifies overlapping schedules.
- Suggests available time slots.
- Provides reminder suggestions.

### C. Wellness Tips Generator

- Suggests daily hydration habits.
- Recommends physical activities.
- Provides healthy eating suggestions.
- Encourages proper sleep schedules.
- Recommends screen-time breaks.

### D. General Query Assistant

- Answers general questions.
- Provides academic explanations.
- Gives practical suggestions.
- Supports everyday problem-solving.

### E. Preference Adaptation

- Understands user preferences.
- Adapts response style.
- Suggests personalized schedules.
- Improves recommendations using feedback.
- Simulates memory-based interaction.

## 12. Advantages of the Application

1. **Time Management:** Helps users organize their daily activities efficiently.
2. **Improved Productivity:** Prioritizes important tasks and reduces unnecessary delays.
3. **Personalization:** Adapts suggestions according to individual preferences.
4. **Easy Interaction:** Uses natural language instead of complex commands.
5. **Academic Support:** Helps students organize assignments, projects, and examination preparation.
6. **Wellness Management:** Encourages healthy habits and work-life balance.
7. **Flexible Usage:** Can be adapted for different personal and academic requirements.
8. **Reduced Workload:** Automates task organization and schedule generation.

## 13. Limitations

1. AI-generated responses may sometimes contain inaccurate information.
2. Actual notifications require external service integration.
3. The assistant may misunderstand unclear user instructions.
4. Persistent memory requires an appropriate storage mechanism.
5. Internet connectivity may be required for cloud-based LLM services.
6. User information should be handled securely.

## 14. Applications

The Personal Productivity Assistant can be used in various areas:

- **Education:** Managing assignments, examination schedules, and study plans.
- **Personal Life:** Organizing daily activities and personal goals.
- **Workplace:** Managing meetings, deadlines, and professional tasks.
- **Health and Wellness:** Providing general wellness suggestions.
- **Project Management:** Tracking project activities and deadlines.
- **Time Management:** Improving daily planning and productivity.

## Conclusion

The experiment demonstrates the development of a prompt-based Personal Productivity Assistant using ChatGPT and Large Language Models. Different prompting techniques, including basic prompting, role-based prompting, context-based prompting, step-by-step prompting, and preference adaptation, were applied to develop the application.

The assistant successfully demonstrates how AI can be used to organize daily tasks, generate schedules, identify time conflicts, provide wellness recommendations, answer general queries, and adapt responses based on user feedback.

This experiment improves practical knowledge of prompt engineering and demonstrates how generative AI can be applied to solve real-world personal and academic problems.

## Result

The lab exercise resulted in the successful creation of a prototype concept for a Personal Productivity Assistant powered by Large Language Models. The experiment helped students understand how to design effective prompts, develop personalized AI applications, simulate natural language interactions, and use prompt engineering techniques to improve productivity and solve everyday problems.
