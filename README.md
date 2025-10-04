# AI Employee Showcase - Streamlit Application

This Streamlit application showcases AI-powered workflow automation with a multi-page interface featuring a home page and multiple workflow showcase pages.

## Features

- **Home Page**: Welcome page introducing AI Employee automation capabilities
- **AI Workflow Showcase Pages**: Each page features:
  - A product image related to the workflow
  - Two comprehensive descriptions:
    1. Workflow Overview - General description of the automation workflow
    2. Key Features - Detailed features of the workflow
  - Downloadable workflow JSON file (blank for new pages)
  - Workflow statistics and metrics

## Application Structure

```
streamlit_app/
├── Home.py                           # Main home page
├── pages/
│   ├── 1_AI_Workflow_Showcase.py    # Original workflow showcase page
│   ├── 2_AI_Email_Assistant.py      # AI Email Assistant workflow page
│   ├── 3_Government_Grants.py       # Government Grants workflow page
│   ├── 4_AI_Phone_Call.py           # AI Phone Call workflow page
│   ├── 5_AI_Social_Content.py       # AI Social Content Creation workflow page
│   └── 6_Google_Maps_Leads.py       # Google Maps Local Leads workflow page
├── workflow.json                     # Original n8n workflow JSON file
├── workflow_ai_email_assistant.json  # Blank JSON for AI Email Assistant
├── workflow_government_grants.json   # Blank JSON for Government Grants
├── workflow_ai_phone_call.json       # Blank JSON for AI Phone Call
├── workflow_ai_social_content.json   # Blank JSON for AI Social Content
├── workflow_google_maps_leads.json   # Blank JSON for Google Maps Local Leads
├── product_image.webp               # AI employee product image (original)
├── ai_email_assistant.png           # Image for AI Email Assistant
├── government_grants.png            # Image for Government Grants
├── ai_phone_call.png                # Image for AI Phone Call
├── ai_social_content.png            # Image for AI Social Content
├── google_maps_leads.png            # Image for Google Maps Local Leads
├── requirements.txt                  # Python dependencies
└── README.md                        # This file
```

## Installation

1. Install the required dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

Run the Streamlit app with:
```bash
streamlit run Home.py
```

The application will open in your default web browser at `http://localhost:8501`

## Navigation

The application features a multi-page structure. Use the sidebar to navigate between pages:
- **Home**: Main landing page with overview of AI Employee capabilities
- **AI Workflow Showcase**: Detailed view of the original featured automation workflow
- **AI Email Assistant**: Showcase for AI Email Assistant workflow
- **Government Grants**: Showcase for Government Grants workflow
- **AI Phone Call**: Showcase for AI Phone Call workflow
- **AI Social Content**: Showcase for AI Social Content Creation workflow
- **Google Maps Leads**: Showcase for Google Maps Local Leads workflow

## Workflow Details

The application displays the following workflows:

### AI-Powered Automated Outreach Scheduling Using Gemini, Gmail & Spreadsheets
- **Name**: AI-Powered Automated Outreach Scheduling Using Gemini, Gmail & Spreadsheets
- **Features**: 
  - Schedule-based automation
  - Google Sheets integration for lead management
  - Gmail integration for automated outreach
  - AI-powered content generation using Google Gemini
  - Email validation and data cleaning
  - Rate limiting for compliance

### AI Email Assistant - Gmail Auto-Response System 24/7
- **Name**: AI Email Assistant - Gmail Auto-Response System 24/7
- **Features**: Automated email responses, intelligent classification, Gmail integration, 24/7 availability, customizable templates, multi-channel support, real-time notifications, analytics.

### Government Grants - Grant Finder 24/7
- **Name**: Government Grants - Grant Finder 24/7
- **Features**: Automated grant discovery, real-time monitoring, intelligent matching, instant notifications, deadline tracking, application status monitoring, comprehensive database, customizable filters.

### AI Phone Call - Google Calendar Booking Assistant 24/7
- **Name**: AI Phone Call - Google Calendar Booking Assistant 24/7
- **Features**: AI-powered call handling, Google Calendar integration, intelligent scheduling, conflict detection, automated confirmations, SMS/email reminders, multi-timezone support, real-time availability.

### AI Social Content Creation - Automate Prospects 24/7
- **Name**: AI Social Content Creation - Automate Prospects 24/7
- **Features**: AI-powered content generation, multi-platform posting, intelligent scheduling, hashtag/keyword optimization, image/video creation, engagement tracking, audience targeting, content calendar.

### Google Maps Local Leads - Uncover Prospects 24/7
- **Name**: Google Maps Local Leads - Uncover Prospects 24/7
- **Features**: Automated Google Maps scraping, location-based discovery, contact info extraction, industry filtering, lead qualification, CRM integration, duplicate detection, real-time data enrichment.

## Customization

You can customize the application by:
- Replacing any `workflow_*.json` file with your own n8n workflow JSON.
- Updating any `*.png` or `*.webp` image file with your custom product image.
- Modifying the CSS styles in the page files for different color schemes.
- Adding additional pages to the `pages/` directory following the existing structure.

## Technologies Used

- **Streamlit**: Web application framework with multi-page support
- **Python**: Backend logic and data processing
- **n8n**: Workflow automation platform
- **AI Integration**: Google Gemini for intelligent content generation (in original workflow)

## Notes

- The application uses a responsive layout that adapts to different screen sizes.
- Custom CSS styling provides a modern, professional appearance.
- The multi-page structure allows for easy expansion with additional workflows or features.
