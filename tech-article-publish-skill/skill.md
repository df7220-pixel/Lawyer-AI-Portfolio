---
name: Tech Article Publish Pipeline
description: A standardized skill for generating, verifying, formatting, and publishing professional tech analysis articles to a WeChat Official Account using wenyan-mcp.
author: Cline
version: 1.0.0
---

# 🤖 Tech Article Publish Pipeline

This skill automates the end-to-end workflow for creating high-quality, professional technical analysis articles (e.g., AI, privacy, cybersecurity, software engineering) and publishing them directly to a WeChat Official Account (微信公众号) using the `wenyan-mcp` integration.

## 🎯 Primary Objective
To streamline the research, drafting, professional formatting, and publishing of deep-dive tech articles tailored for developers, project managers, and IT professionals.

## 📝 Prerequisites
- A connected `wenyan-mcp` server.
- Relevant image resources (e.g., `author.jpg` for cover and author bio) must be available in the working directory before publishing.

## 🛠️ Step-by-Step Workflow

### Step 1: Topic Ingestion & Fact-Checking (Silent Investigation)
- **Input**: User provides a topic, prompt, or inciting incident (e.g., "Analyze the privacy policies of the top 7 LLMs, starting with the OpenClaw data leak").
- **Action**: Use `brave_web_search` to gather current, accurate information from official sources (e.g., Privacy Policies, Terms of Service, news articles).
- **Rule**: All claims must be fact-checked. Distinguish between different product tiers (e.g., Consumer Web vs. Enterprise API).

### Step 2: Structural Drafting (Markdown)
Draft the article in a clean `.md` file with the following required structure:
1.  **YAML Frontmatter**: Include `title` and `cover` (e.g., `cover: ./author.jpg`).
2.  **Title & Tag/Abstract Block**: Use an H1 heading, followed by a Markdown blockquote containing `> **Tag**: #...` and `> **摘要**：...`.
3.  **Introduction (The Hook)**: Start with a real-world incident or pain point to establish relevance.
4.  **Technical Breakdown (The Core)**: Group concepts logically (e.g., "The Three Tiers of AI Privacy"). Use clear H2 and H3 headings.
5.  **Data/Comparison Matrix**: Use a Markdown table for side-by-side comparisons (e.g., comparing 7 different LLMs). Use emojis like 🟢 and 🔴 for quick visual scanning.
6.  **Actionable Engineering Guide (Defense Guidelines)**: Provide concrete, actionable advice for developers and enterprises (e.g., "Turn to API + Private Client Paradigms", "Audit MCP and Third-Party Plugins").
7.  **References Section (参考资料与引用)**: Add a dedicated section at the end of the article (before the Author Bio) listing all sources. Each item must include the title/description and the exact URL link.
8.  **Author Bio (Footer)**: Append a standardized HTML table at the end of the document containing the author's photo, name, title, and a short bio.

### Step 3: Professional Tone & Formatting Refinement
- **Tone**: Maintain a cold, objective, and highly professional tone (冷峻的专业视角). Avoid overly casual or consumer-centric language. Use precise technical terminology (e.g., "SLA", "DPA", "Opt-out", "RLHF", "Payload").
- **Citation Strategy**: Use inline citation markers (e.g., `[1]`, `[2]`) in the main text that correspond directly to the numbered list in the **References Section (参考资料与引用)** at the bottom of the article. Ensure all claims, interviews, and factual statements are properly cited.

### Step 4: Asset Verification
- **Action**: Check the working directory to ensure required images (like the cover photo or `author.jpg`) exist. If missing, request the user to upload or provide the path before proceeding.

### Step 5: Publishing via wenyan-mcp
- **Action**: Use the `use_mcp_tool` command to invoke `wenyan-mcp`.
  - Server: `wenyan-mcp`
  - Tool: `publish_article`
  - Arguments: `{"file": "/path/to/your/article.md", "theme_id": "pie"}` (Use the 'pie' theme or any preferred modern theme).
- **Confirmation**: Present the returned `Media ID` to the user and confirm that the article is ready in the WeChat Official Account Draft Box.

## 📚 Reference Articles (Style & Formatting Guides)
When generating new content, use the following existing files as structural and stylistic blueprints to ensure absolute consistency in tone and layout:
- **`/root/Desktop/LLM_Privacy_Analysis.md`**: Reference for deep technical analysis, inline citation formatting, structured comparison tables, and cold/professional tone.
- **`/root/Documents/Harvey_AI_Article.md`**: Reference for narrative-driven tech analysis, blockquote structures (Tag & Abstract), and the standard author bio footer.

## � Example Prompt to Trigger This Skill
*"I want to write an article analyzing the security risks of deploying AI Agents using MCP protocols in enterprise environments. Use the Tech Article Publish Pipeline to research, draft, format with inline links, and publish it using wenyan-mcp. Make sure to review the reference articles first for stylistic alignment."*
