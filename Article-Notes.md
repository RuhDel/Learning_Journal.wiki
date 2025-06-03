# [AI Agents by Sloth Bytes](https://hollow-somersault-6ae.notion.site/Ai-Agent-Notes-Work-in-Progress-1eaedc94de5b804bbcace0f2491f9201)
## 🤖 What are AI Agents?
### 🦥 Sloth's definition
Agents are AI that reason, plan and act in a **continuous loop on it's own** until the agent either completes its task or encounters an error.

### OpenAI's Definition
Agents are systems that independently accomplish tasks on your behalf.

### Nvidia's Definition 
AI agents are advanced AI systems designed to autonomously reason, plan, and execute complex tasks based on high-level goals. 

### Anthropic's Definition
LLMS that dynamically direct their own processes and tool usage, maintaining control over how they accomplish tasks. 

### So Basically...
Agents are models using tools in a fancy for loop with multiple conditions. 

## 🤖 When is Something an AI Agent?
AI Agents depend on how **independent they are**. There's 3 main levels to this:

### Non-agentic LLMs (The Basics)
* These are basically your normal LLMs/AIs. ChatGPT, Gemini, Claude, Llama, etc.
* **What they are:** AI systems that can only respond with text based on their training data.
* **How they work:** They analyze questions you provide and generate a response using patterns from their training. 
   * Obviously it's more detailed, but this isn't about LLMs..
* **Real-world example:** Using basic ChatGPT to answer a question.
* **Limitations:** 
   * Can't look up new information online
   * Doesn't remember conversations after you close the chat
   * Can't use tools or take actions in the real world
   * It's like talking to someone who's knowledgeable but cut off from the outside world
### AI Workflows (The Middle Ground)
These are like LLMs with special abilities. They have access to specific tools and information. 
* **What are they:** LLMs connected to specific tools and data sources.
* **How they work:** They can use predetermined tools when instructed, but follow fixed patters.
* **Real-world example: 
   * ChatGPT with browsing capability looking up today's weather
   * Claude accessing your Google Drive to find a specific document when you ask
* **Key features:** 
   * Can access external information when specifically asked. 
   * May remember previous conversations 
   * Use tools, but usually need direct instructions for which tool to use: "Search the internet to find ___" 
   * AI workflows are like a helpful assistant who can look things up and basic tools, but needs step-by-step guidance 

### AI Agents (The Advanced Systems)
These are like digital assistants with initiative. They can decide what to do and how to do it. 

* **What they are:** Systems that can observe, plan, decide, and act toward goals with minimal supervision
* **How they work:** They break down complex tasks, decide which tools to use, and learn from results
* **Real-world example:** 
   * An AI system that, when asked to "research vacation options for my family," automatically searches travel sites, checks your calendar for available dates, compares prices, and presents options. 
   * Claude code, which can plan and execute complex coding tasks from a simple request. 
* **Key features:** 
   * Can create and follow multi-step plans without guidance at each step
   * Chooses appropriate tools autonomously
   * Adapts when the initial approach doesn't work
   * Maintains memory of what it has learned and accomplished
   * Like having a proactive assistant who understands your goals and figures out how to achieve them on their own 