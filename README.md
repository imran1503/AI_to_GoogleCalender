# AI_to_GoogleCalender
Nextwork AI Project. 


<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build Your First AI Workflow

**Project Link:** [View Project](http://learn.nextwork.org/projects/ai-agent-nocode)

**Author:** Imran Latif  
**Email:** wolf2184@gmail.com

---

## Building an AI Workflow

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_sdrjg8e123dv)

---

## Introducing Today's Project!

In this project, I will demonstrate... I'm doing this project to learn how to work with an AI in order to have it create an event just by sending a text to your workflow, which is going to be your AI calendar assistant. Watch your assistant create calendar events for you straight away!

### n8n and workflows

n8n is an open-source tool that lets me build these AI agents visually. I’m using n8n in this project to automate workflows that connect services and run tasks without manual effort.
Workflows are simply a set of steps that run automatically to get something done. You can add AI to a workflow to handle decisions or generate content, like forecasting trends or drafting emails.

### Tools and Techniques

Key concepts and skills I learnt include: system messages, dynamic date expressions, AI context management, and automating calendar events reliably.

### Project reflection

This tutorial took me approximately a hour to complete. 

---

## Exploring n8n

In this step, I will create an account with n8n to use their service to set up the AI agent.

### Free trial benefits

I signed up for a free trial for n8n. With the n8n free trial, you get access to cloud features to build and run workflows. It lets you test advanced automation and AI features.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_c9d8f7a2)

---

## Starting an AI Workflow

In this step, I will create a new workflow in n8n. This will allow me to add a chat trigger to define how instructions are sent into the workflow.

### Configuring workflow triggers

A workflow trigger is the starting point that tells a workflow when to run.
It can activate on a schedule, like every hour, or in response to an event asynchronously. 

### Connecting AI agents

I connected my trigger with an AI agent node. An AI agent is a system that doesn't need any triggers to act. Agents gather data to decide what to do and act on their own.

What we're building has a trigger i.e. a chat message being sent, which means we're building an AI workflow instead. As a recap, an AI workflow runs a series of predefined tasks that's integrated with AI.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_fmtkjyrg)

---

## Integrating ChatGPT

In this step, I will add a AI agent to respond to the chat message trigger. 

### Key components of an AI workflow

An AI workflow can be broken into three key components:

1. Chat Model – the AI agent’s brain that analyzes data and makes decisions.
2. Memory – stores past interactions and data so the AI can learn and improve over time.
3. Tools – third-party software the AI uses to perform tasks, like creating calendar events or translating text.

### Choosing the AI model

My workflow’s chat model uses OpenAI. Usually, connecting with OpenAI requires an API key and paid credits, but I can connect for free by using the platform’s built-in trial or included credits.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_o5p6q7r8)

---

## Integrating Google Calendar

In this step, I will add a connection to Google Calendar because the AI needs access to my calendar to create events and test the workflow properly.

### Understanding tools in AI workflows

In this workflow, the tool is Google Calendar because it lets the AI agent create and manage events outside the chat.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_c9d8dfgv2)

### Security considerations for integrations

To connect with Google Calendar, you have to allow n8n access to read and write permissions for all calendars. For security best practice, it's important to remove these permissions after the project is finished. 

---

## Testing My Workflow

In this step, I will analyze your AI workflow's logs, troubleshoot an error in your Calendar tool's setup because the event is being created at the current time and date, not the future date specified. And then I will test the chat again.

### Identifying workflow errors

I tested my AI workflow by having it create two events. The response was valid for the first event and then the second failed which is an error because there was a time overlap. 

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_c9d8egrfdv)

### Insights from AI agent logs

To troubleshoot errors, you can investigate... I observed that the input section of your Calendar tool is empty. This means it hasn't received any data from the chat model or other parts of the AI agent.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_c9d8e123dv)

---

## JSON Expressions

I decided to troubleshoot by checking the workflow’s date and time settings, where I noticed it was using fixed times instead of the AI’s suggestions. By updating the Start and End to {{ $fromAI('start_time') }} and {{ $fromAI('end_time') }} lets the calendar use the AI’s recommended times.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_897rg465e)

### Updating calendar tool expressions

I updated the start and end times to be the outputs from the AI agent, as opposed to hard coded values.

---

## System Messages

In this step, I will give my AI agent the current date and any other necessary context by writing a system message because the AI needs accurate information to interpret requests like “tomorrow” correctly. Once it has this context, I can test the chat again and watch my assistant book events in the calendar without errors.

### Second error!

The workflow failed because the AI agent wasn’t told what today’s date is.When asked for “tomorrow,” it guessed the current date, which caused it to pass the wrong day to the Calendar tool. Even though the workflow ran successfully, the result was incorrect because the AI made a logical error, not a technical one.

A system message tells the AI what to do and what context it has before processing your chat, like today’s date or rules for the task. Without it, the AI can guess and make mistakes.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_rfgdhn456)

---

## Success!

On my final test, a new event was scheduled at the right time because I changed the date from a fixed value to an expression, letting the workflow calculate it dynamically.

![Image](http://learn.nextwork.org/restful_red_zealous_chicken/uploads/ai-agent-nocode_w3x4y5z6)

---

## Changing My AI Agent's Personality

### Workflow improvements

### Observing agent behavior changes

### System message constraints

---

---
