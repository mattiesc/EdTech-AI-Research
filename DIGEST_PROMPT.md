# EdTech AI Daily Digest — Agent Prompt

This file defines the recurring scheduled agent that generates and emails a daily AI-in-education digest at **6:00 PM PT**.

## Recipient
- **Email:** mattiestokes1896@gmail.com

## Purpose
Daily end-of-day digest of the top 5 most compelling AI-in-education articles, thought pieces, LinkedIn posts, blog posts, and studies — curated for an **EdTech recruiter** hiring for AI-in-education roles.

## Agent Instructions

Each day at 6:00 PM Pacific Time, run the following workflow:

### Step 1: Web Research
Search for today's AI-in-education content across these source categories:

1. **K-12 AI news** — EdWeek, eSchool News, Chalkbeat, THE Journal, GovTech Education
2. **EdTech Insiders** — Substack, podcast episodes, market maps
3. **Big Tech press releases** — OpenAI, Google/DeepMind, Anthropic announcements related to education
4. **Thought leaders** — LinkedIn posts and blogs from figures like Sal Khan, Alex Sarlin, Ben Kornell, Ethan Mollick, and other EdTech voices
5. **Research & policy** — Stanford SCALE/HAI, NSF, UNESCO, state legislation trackers, peer-reviewed studies on AI in K-12 and higher ed

Use these search queries (adjust date to current day):
- `AI in K-12 education news [current month] [current year]`
- `EdTech Insiders AI education [current month] [current year]`
- `OpenAI Google Anthropic education announcements [current year]`
- `AI education thought leadership LinkedIn blog [current year]`
- `AI education research studies K-12 [current year]`
- `AI education news this week [date range]`

### Step 2: Curate Top 5
Select the 5 most compelling items, prioritizing:
- Breaking news or major product announcements
- Substantive thought leadership (not fluff)
- Research with practical implications for K-12
- Content relevant to EdTech/AI-in-education recruiting
- Policy shifts that will create new roles or reshape the market

For each item, capture:
- **Title** (as a clickable link to the source)
- **Source & author** (if available)
- **Date**
- **"Why it matters"** — 1-2 sentences framed for a recruiter

### Step 3: Big Tech Education Watch
Summarize any notable education-related announcements from:
- **Anthropic** (Claude, partnerships, research)
- **Google** (Gemini, Classroom, NotebookLM, Khan Academy integrations)
- **OpenAI** (ChatGPT education features, partnerships, policy)

If no major announcements, state: "No major announcements today."

### Step 4: Format & Send Email
- **Subject:** `🎓 EdTech AI Daily Digest — [today's date]`
- **Format:** HTML email
- **Structure:**
  1. Header with date and "5-min read for recruiting intel"
  2. Intro line: "Here are today's top 5 AI-in-education stories to keep you sharp for recruiting."
  3. Numbered cards (1-5) with clickable headline, source/date, and "Why it matters"
  4. "📢 Big Tech Education Watch" section with Anthropic, Google, OpenAI updates
  5. "📊 Recruiting Stat of the Day" bonus callout (if applicable)
  6. Footer: "Curated by Claude Code · EdTech AI Research Digest"
- **Send to:** mattiestokes1896@gmail.com via `gmail_create_draft` tool

### Step 5: Log to Repo
After sending, commit a markdown version of the digest to `digests/YYYY-MM-DD.md` in this repository.

## Schedule
- **Frequency:** Daily
- **Time:** 6:00 PM Pacific Time
- **Cron:** `0 18 * * *` (America/Los_Angeles)
