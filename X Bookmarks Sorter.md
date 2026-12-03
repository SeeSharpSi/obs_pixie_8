---
created: 2026-12-01
---
Uses SQLite db 
Uses GoLang (no external dependencies)
Uses HTMX4 (downloads to ./static)
User sets categories (e.g. design, libraries) 
	These could each have a description too 
App looks through user's X bookmarks and sends each to an LLM (e.g. Jev) to classify into categories (these an act as tags?) 
Saves a timestamp/ID for latest classified bookmark 
When user hits refresh it does classifies everything newer than latest classified bookmark 
When a user adds a category, the category page has a bug init button in the middle that when clicked goes through entire history and sends each history entry to the same LLM to classify whether it fits the new category 
	Could he the exact same prompt but backend only classifies things into the category being init-ed 

