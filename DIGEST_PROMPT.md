# EdTech AI Daily Digest — Agent Prompt

This file defines the recurring scheduled agent that generates and emails a daily AI-in-education digest at **6:00 PM PT**.

## Recipient
- **Email:** mattiestokes1896@gmail.com

## Purpose
Daily end-of-day digest of the top 5 most compelling AI-in-education articles, thought pieces, LinkedIn posts, blog posts, and studies — curated for an **EdTech recruiter** hiring for AI-in-education roles.

## Agent Instructions

Each day at 6:00 PM Pacific Time, run the following workflow:

### Step 1: Web Research — Top 5 AI-in-Education Stories
Search for AI-in-education content published in the **last 24 hours** across these source categories:

1. **K-12 AI news** — EdWeek, eSchool News, Chalkbeat, THE Journal, GovTech Education
2. **EdTech Insiders** — Substack, podcast episodes, market maps
3. **Thought leaders** — LinkedIn posts and blogs from whoever is currently blowing up in the space (Sal Khan, Alex Sarlin, Ben Kornell, Ethan Mollick, and other EdTech voices)
4. **Research & policy** — Stanford SCALE/HAI, NSF, UNESCO, state legislation trackers, peer-reviewed studies on AI in K-12 and higher ed

Use WebSearch with these queries (adjust date to current day):
- `AI in K-12 education news today`
- `EdTech Insiders AI education`
- `AI education thought leadership blog`
- `AI education research studies K-12`
- `AI education news this week`

Select the 5 most compelling items, prioritizing:
- Breaking news or major product announcements
- Substantive thought leadership (not fluff)
- Research with practical implications for K-12
- Content relevant to EdTech/AI-in-education recruiting
- Policy shifts that will create new roles or reshape the market

### Step 2: Frontier Lab Education Watch
Search specifically for education-related announcements from the **major frontier labs**. These do NOT count against the top 5 stories above.

Search for recent education announcements from:
- **Anthropic** (Claude for education, partnerships, research)
- **Google / DeepMind** (Gemini, Classroom, NotebookLM, Khan Academy integrations)
- **OpenAI** (ChatGPT education features, partnerships, policy)
- **Meta** (Llama for education, open-source education tools)
- **Microsoft** (Copilot in education, Teams education features)
- **Amazon** (AWS education, Bedrock for education)

Use WebSearch queries like:
- `Anthropic education announcement`
- `OpenAI education announcement`
- `Google education AI announcement`
- `Meta Llama education`
- `Microsoft Copilot education`
- `Amazon AWS education AI`

If no major announcements from a lab, omit it (don't include a "nothing to report" line for each).

### Step 3: Major AI News (General)
Search for **major general AI news** from the last 24 hours. This is a separate section and does NOT count against the top 5 education stories. Only include genuinely significant news:
- Massive funding rounds (e.g., $100M+)
- Something truly disrupting the space
- Major announcements (like when OpenAI shut down Sora, Anthropic went to court, etc.)
- Significant leadership changes at major AI companies
- Major regulatory developments

Use WebSearch queries like:
- `major AI news today`
- `AI funding round announcement today`
- `AI industry breaking news`

**Only include this section if there is genuinely major news. If it's a slow news day, omit the section entirely.**

### Step 4: Format & Send Email
Format as an **HTML newsletter email** with clean, professional design.

- **Subject:** `EdTech AI Digest — [today's date formatted as Month Day, Year]`
- **Style:** Executive summary — brief bullets with **hyperlinks embedded in text** (no raw URLs)
- **Structure:**
  1. Header with date
  2. **"Top 5 AI in Education Stories"** — Numbered list. Each story has:
     - Headline as a clickable hyperlink to the source
     - 1-2 sentence summary
     - Source attribution
  3. **"Frontier Lab Education Updates"** — Only labs with actual news. Each entry has:
     - Lab name bolded
     - 1-2 sentence summary with embedded link
  4. **"Major AI News"** — Only if there is genuinely major news. Brief bullets with embedded links.
  5. Footer: "Curated by Claude Code · EdTech AI Research Digest"

**Send to:** mattiestokes1896@gmail.com via the `gmail_create_draft` tool, then send it.

### Step 5: Log to Repo
After sending, commit a markdown version of the digest to `digests/YYYY-MM-DD.md` in this repository.

## Schedule
- **Frequency:** Daily
- **Time:** 6:00 PM Pacific Time (America/Los_Angeles)
- **Cron:** `0 18 * * *` (in America/Los_Angeles timezone)
