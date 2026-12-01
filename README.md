# Project Overview
Discord bot for convenient reminders. Uses OpenAI API to extract tasks, events, and important reminders from natural user conversation.  
Structured data is stored in Supabase/PostgreSQL and support retrieval through app commands.  

## Current state
Uses OpenAI API to extract reminders from natural language.  
![Extract reminders from natural language using LLM](./examples/save_reminder.png)   

Reminders are stored and processed in a fashion to support a variety of different reminders, including one-time reminders, reminders with missing information, and reminders that recur on regular intervals.  
Here are some different types of reminders that can be stored!  

Regular reminder with full information:  
![Explicit reminder with full information](./examples/explicit.png)  
Reminder without a time specified:  
![Reminder with missing time](./examples/date-only.png)  
Reminder without a date or time:  
![Task reminder with no date or time](./examples/datetimeless.png)  
Reminder that recurs on regular intervals:  
![Recurring reminder](./examples/recurring.png)  
Reminder with only a month and year specified:  
![Reminder with only month and year](./examples/month-reminder.png)  
Reminder occurring across a range of dates:  
![Event occurring on a range of dates](./examples/range-reminder.png)  

Users can use Discord commands to check and delete their reminders.  
![Fetch and display upcoming reminders in the app](./examples/showreminders.png)  

## What is considered a reminder?
When a message is sent in the channel, Reminder Bot reads it and uses regex to look for notable features like specific keywords, dates, and times. It's a simple filter but this pass is important to reduce unnecessary calls and credit usage.  
See [parse.py](./src/functions/parse.py) to see the keywords and more.  

Not all messages that pass through the first filter should be considered reminders. The system prompt instructs OpenAI to determine if a "useful" reminder can be extracted, and flags the output accordingly.  

## Context window
When reminders fire, the surrounding conversation around the original message is fed into a separate OpenAI API called to generate context for the user.  
![Context window](./examples/context_window.png)  

## Schema
A PostgreSQL database is used to store user messages and reminders.  
- 'messages': stores source messages of reminders, including content and metadata
- 'recurring_reminders: stores reminders with intervals and other metadata. Note that a recurring_reminder generates a regular reminder.
- 'reminders': stores one time reminders and metadata

recurring_reminders references messages and reminders; reminders references messages (see below)
![Reference diagram](./examples/references.png)  

## Roadmap
- Implement natural language querying for personal reminders
- Use RAG on conversation history
- Add privacy settings
- Improve how reminders are displayed
- Containerization and deployment