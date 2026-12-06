# Ai-socialmedia-agent


An AI-powered social media automation agent that transforms a single idea or URL into platform-specific content for LinkedIn, X , and Instagram. It generates a matching visual, maintains the brand voice of Creators Pakistan, and uses human approval before saving content for scheduling.

---

## Project Overview

The AI Social Media Agent is designed to simplify and automate the social media content creation process.

Instead of manually writing separate posts for different platforms, users can submit one idea or a URL. The AI agent processes the input, generates customized social media drafts, creates a relevant image, and sends everything for human review through email.

The content is only saved to the Google Sheet after approval.

##  Project Objectives

- Automate social media content creation.
- Generate platform-specific posts from one input.
- Maintain consistent brand voice and identity.
- Generate relevant AI-powered images.
- Implement human-in-the-loop approval.
- Validate content before approval.
- Reduce manual content creation efforts.

##  Key Features

### 1. Idea and URL Input
- Accepts a content idea or a webpage URL.
- Identifies whether the input is an idea or a link.
- Extracts webpage content when a URL is submitted.

### 2. AI-Powered Content Generation

Generates three different social media drafts:

| Platform | Content Style |
|---|---|
| LinkedIn | Professional and informative |
| X  | Concise and engaging |
| Instagram | Creative and audience-friendly |

### 3. Brand Voice Integration

The agent follows the Creators Pakistan brand guidelines.

**Target Audience:**
Content creators, freelancers, digital marketers, entrepreneurs, and young professionals.

**Brand Voice:**
Professional, creative, informative, and approachable.

**Tone:**
Educational, engaging, and conversational.

**Content Goals:**
- Educate the audience.
- Build a community.
- Encourage engagement.

**Banned Words:**
- Guaranteed success
- Get rich quick
- Fake promises
- Misleading claims

### 4. AI Image Generation

Generates a visual related to the submitted content idea.

The generated image is intended to support the social media posts and improve visual engagement.

### 5. Content Validation

The workflow includes content checks for:
- Brand tone and voice.
- Platform-specific formatting.
- X character limit (strictly under 280 characters).
- Banned words.
- Natural calls to action.

### 6. Human Approval Through Email

The agent sends generated content for human review through email.

The reviewer can approve or reject the drafts.

- **Approved:** Content proceeds to the Google Sheet.
- **Rejected:** Feedback is collected for content revision.

### 7. Feedback and Revision Loop

If content is rejected, the workflow uses reviewer feedback to support revisions instead of treating the first generated draft as final.

### 8. Google Sheets Integration

Approved content is stored in Google Sheets for future scheduling and content management.

---

##  Workflow Architecture

The overall workflow follows this process:

1. User submits an idea or URL.
2. The workflow identifies the input type.
3. If the input is a URL, webpage content is retrieved.
4. The AI agent processes the content.
5. Three platform-specific drafts are generated.
6. A matching image is generated.
7. Content validation checks are performed.
8. An approval email is sent.
9. The human reviewer approves or rejects the content.
10. Approved content is saved in Google Sheets.
11. Rejected content enters the feedback and revision process.

**Workflow Summary:**

User Input → Input Detection → Content Extraction → AI Content Generation → Image Generation → Content Validation → Email Approval → Approval Decision → Google Sheets / Feedback Loop

---

##  Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and agent orchestration |
| AI Language Model | Social media content generation |
| AI Image Generation | Visual content creation |
| Gmail / Email | Human approval notifications |
| Google Sheets | Approved content storage |
| Webpage Extraction | URL-based content processing |

---

##  Installation and Setup

### Prerequisites

Before running the workflow, make sure you have:

- An n8n account or self-hosted n8n installation.
- Access to the configured AI model and API credentials.
- Email credentials for approval notifications.
- A Google account for Google Sheets integration.
- An exported n8n workflow JSON file.


### Step 1: Import the Workflow

1. Open your n8n dashboard.
2. Navigate to Workflows.
3. Select Import from File.
4. Select the exported workflow JSON file.
5. Open the imported workflow.

### Step 2: Configure Credentials

Configure the required credentials inside n8n:

- AI model API credentials.
- Email/Gmail credentials.
- Google Sheets credentials.


### Step 3: Configure Google Sheets

Connect your Google account and select the spreadsheet used for storing approved content.

Ensure the spreadsheet contains the required sheet and columns.

### Step 5: Activate and Test

1. Save the workflow.
2. Configure the webhook or trigger.
3. Execute the workflow.
4. Submit a test idea.
5. Check the generated drafts and image.
6. Test the email approval process.

---

##  Testing and Evaluation

The agent was evaluated using 10 different test ideas covering educational content, freelancing, personal branding, digital marketing, AI, and business growth.

### Evaluation Criteria

| Criteria | Weight |
|---|---:|
| Brand voice and tone | 2 |
| Platform-specific content | 2 |
| X character limit | 1 |
| Banned words validation | 1 |
| CTA quality | 1 |
| Content quality | 2 |
| Image relevance | 1 |
| **Total** | **10** |

**Passing Score:** 8/10

### Evaluation Results

- Total test cases: 10
- Passing test cases: 10
- Reported pass rate: 100%
- Main improvement area: Image relevance.

### Image Generation Observation

During testing, approximately 5–6 generated images were not sufficiently relevant to their respective content ideas.

The image generation component therefore requires further improvement in contextual understanding and visual relevance.

**Overall Result:** PASSED – Image Generation need Improvement 

 These results are based on the reported workflow testing and evaluation.*


## Future Improvements

Potential future enhancements include:

1. Improve image relevance and contextual understanding.
2. Add consistent Creators Pakistan logo branding to generated images.
3. Integrate direct social media scheduling.
4. Add analytics and engagement tracking.
5. Support additional social media platforms.
6. Improve automated content quality scoring.
7. Add more advanced brand customization options.

---

##  Project Benefits

- Saves time in social media content creation.
- Reduces repetitive manual work.
- Maintains consistent brand communication.
- Supports multiple social media platforms.
- Keeps humans involved in the publishing decision.
- Provides a structured content approval process.



##  Conclusion

The Creators Pakistan AI Social Media Agent demonstrates how AI and workflow automation can simplify social media content creation.

By combining AI-powered writing, image generation, content validation, email-based human approval, and Google Sheets integration, the project provides a structured approach to managing social media content.

## Author
Ezza Saeed

The project successfully completed its 10 reported evaluation test cases, with image relevance identified as the primary area for future improvement.

**Built as an AI automation project to make social media content creation smarter, faster, and more efficient.**
