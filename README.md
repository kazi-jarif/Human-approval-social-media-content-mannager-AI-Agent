# 🤖 Human Approval Social Media Content Manager

This is a professional AI-powered Social Media Automation Workflow built with n8n[cite: 1]. It streamlines the process of content creation by generating high-quality captions using Google Gemini AI and ensuring a Human-in-the-Loop approval system before posting[cite: 1].

## 🚀 Key Features
- Form-Based Input: Easily trigger the workflow by entering a topic through an n8n Form[cite: 1].
- Advanced AI Captioning: Uses Google Gemini to generate detailed, 500-word captions tailored for social media[cite: 1].
- Human-in-the-Loop: Sends an email to the user via Gmail for review before any post goes live[cite: 1].
- Smart Feedback Loop: If rejected, the AI generates a new version based on feedback without repeating previous mistakes[cite: 1].
- Multi-Platform Publishing: Automatically posts to Facebook and LinkedIn once approved[cite: 1].
- Logical Routing: Uses Switch and Set nodes to manage complex approval cycles[cite: 1].

## 🛠 Tech Stack
- n8n: Workflow automation[cite: 1].
- Google Gemini API: AI content generation[cite: 1].
- Gmail API: For the human approval system[cite: 1].
- Facebook Graph & LinkedIn API: Automated distribution[cite: 1].

## 📦 Setup Instructions
1. Import Workflow: Download the "Human approval social media content mannager.json" file and import it into n8n[cite: 1].
2. Configure Credentials: Add your API keys for Google Gemini, Gmail OAuth2, Facebook, and LinkedIn[cite: 1].
3. Activate: Set the workflow to "Active"[cite: 1].
4. Usage: Open the form, type your topic, and check your email for the draft[cite: 1].

## 📊 Workflow Structure
- Trigger: Form submission with a specific topic[cite: 1].
- Generation: AI Agent drafts the initial post[cite: 1].
- Human Check: Workflow pauses for user approval or feedback[cite: 1].
- Execution: Approved posts go live; rejected ones are sent back for re-drafting[cite: 1].

## ⚠️ Disclaimer
This tool is for content assistance. Always review AI-generated output for accuracy before final approval.
