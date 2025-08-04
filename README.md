# AI Meeting Notes Assistant

This script automates the process of creating and distributing AI-powered meeting notes from Google Meet recordings. It fetches recent meetings, retrieves the transcript, generates a summary using the Gemini API, creates a formatted Google Doc, and shares it with attendees.

## Features

- **List Recent Meetings**: Automatically fetches your last 7 days of Google Calendar events that have a Google Meet link.
- **Transcript Fetching**: Finds the conference record for a selected meeting and waits for the transcript to be processed and available.
- **AI-Powered Summarization**: Uses Gemini 2.5 Flash to generate a structured summary, including an executive summary, key decisions, action items, and important points.
- **Formatted Google Doc**: Creates a clean, professional Google Doc with the meeting title, date, attendees, and the AI-generated notes.
- **Automatic Sharing & Notifications**: Shares the Google Doc with all meeting attendees and sends them an email notification with a link to the notes.

## How it Works

```mermaid
graph TD
    A[Start Script] --> B[List Recent Meetings]
    B --> C[User Selects Meeting]
    C --> D[Find Conference Record]
    D --> E{Transcript Ready?}
    E -->|No| F[Wait for Transcript]
    F --> E
    E -->|Yes| G[Fetch & Format Transcript]
    G --> H[Send to Gemini AI]
    H --> I[Generate Summary/Actions]
    I --> J[Create Google Doc]
    J --> K[Share with Attendees]
    K --> L[Send Email Notifications]
    L --> M[End]
```

## Setup

### 1. Prerequisites

- Python 3.8 or newer.
- A Google Cloud Platform (GCP) project.

### 2. Google Cloud Setup & Credentials

1.  **Create a GCP Project**: If you don't have one already, create a new project in the [Google Cloud Console](https://console.cloud.google.com/).

2.  **Enable APIs**: Enable the following APIs for your project. You can find them in the "APIs & Services" > "Library" section.
    - Google Calendar API
    - Google Drive API
    - Google Docs API
    - Google Meet API
    - Gmail API

3.  **Configure OAuth Consent Screen**:
    - Go to "APIs & Services" > "OAuth consent screen".
    - Choose **External** and click Create.
    - Fill in the required app information (app name, user support email, developer contact).
    - On the "Scopes" page, click "Add or Remove Scopes" and add the following scopes:
        - `https://www.googleapis.com/auth/calendar.readonly`
        - `https://www.googleapis.com/auth/meet.recordings.readonly`
        - `https://www.googleapis.com/auth/documents`
        - `https://www.googleapis.com/auth/drive`
        - `https://www.googleapis.com/auth/gmail.send`
    - On the "Test users" page, add the Google account email you will be using to run the script.

4.  **Create OAuth 2.0 Client ID**:
    - Go to "APIs & Services" > "Credentials".
    - Click "Create Credentials" > "OAuth client ID".
    - Select **Desktop app** for the Application type.
    - Give it a name and click Create.
    - A window will appear with your Client ID and Client Secret. Click **DOWNLOAD JSON**.
    - **Rename the downloaded file to `client_secret.json`** and place it in the root directory of this project.

### 3. Gemini API Key

1.  Go to [Google AI Studio](https://aistudio.google.com/).
2.  Click "Get API Key" and create a new API key in a project.
3.  Copy your API key.
4.  Create a file named `.env` in the root of the project directory and add your key like this:
    ```
    GEMINI_API_KEY=your-api-key-here
    ```

### 4. Install Dependencies

Install the required Python packages using pip:

```bash
pip install -r requirements.txt
```

## Usage

### 1. First-Time Authentication

The first time you run the script, you need to authorize it to access your Google account.

1.  Run the `auth.py` script from your terminal:
    ```bash
    python auth.py
    ```
2.  This will open a new tab in your web browser.
3.  Choose the Google account you added as a test user.
4.  You may see a "Google hasn't verified this app" warning. This is expected. Click "Advanced" and then "Go to (unsafe)".
5.  Grant the requested permissions.
6.  After you approve, a `token.json` file will be created in the project directory. This file stores your authorization tokens so you won't have to log in every time.

### 2. Running the Assistant

Once you have authenticated, you can run the main automation script:

```bash
python meeting_notes_automation.py
```

The script will guide you through the following steps:
1.  It will display a list of your recent meetings.
2.  Enter the number corresponding to the meeting you want to process.
3.  The script will then find the recording, wait for the transcript, generate notes, create a Google Doc, and send out email notifications automatically. 

# AI Email Automation Agent

An intelligent email automation agent that connects to your Gmail and Google Calendar to streamline your email workflow. It uses AI to classify emails, handle meeting requests automatically, and generate template-based responses.

## Email Agent Features

- **Intelligent Email Classification**: Uses Gemini AI to categorize emails (Meeting Requests, Invoices, FAQs, etc.)
- **Automated Meeting Scheduling**: Finds mutually available time slots and creates calendar events with Google Meet links
- **Smart Response Generation**: Creates context-aware email responses using templates and AI
- **User Approval Workflow**: All actions require user approval before execution
- **Performance Metrics**: Tracks automation performance and user acceptance rates

## How the Email Agent Works

```mermaid
graph TD
    A[Fetch Recent Emails] --> B[Classify with Gemini AI]
    B --> C{Email Category?}
    C -->|Meeting Request| D[Find Available Slots]
    C -->|Invoice/FAQ/Scheduling| E[Generate Template Response]
    C -->|Other/Spam| F[Flag for Manual Review]
    D --> G[Present 3 Time Options]
    G --> H[User Selects Slot]
    H --> I[Create Calendar Event]
    I --> J[Draft Confirmation Email]
    E --> K[Generate Draft Response]
    J --> L[User Approval]
    K --> L
    L --> M[Send Email]
    M --> N[Log Metrics]
```

## Running the Email Agent

After completing the setup above, run the email automation agent:

```bash
python email_agent.py
```

The agent will:
1. Fetch emails from the last 72 hours (configurable)
2. Classify each email using AI
3. For meeting requests:
   - Find available time slots in your calendar
   - Present top 3 options for you to choose
   - Create a calendar event with Google Meet link
   - Draft and send a confirmation email
4. For other email types:
   - Generate appropriate template-based responses
   - Show drafts for your approval
5. Track all actions for performance metrics

## Email Agent Configuration

You can customize the agent behavior by modifying these parameters when initializing:

```python
agent = EmailAgent(
    lookback_hours=72,      # How far back to check for emails
    confidence_threshold=0.7 # Minimum AI confidence for processing
)
```

## Performance Metrics

The email agent tracks:
- Total emails processed
- Meetings successfully scheduled
- Draft acceptance rate
- User edit frequency

View metrics after each session or check the `email_agent_metrics.csv` file for detailed logs.

## Security Notes

- All credentials are stored locally in `token.json`
- The agent requires explicit user approval for all actions
- No emails are sent without your confirmation
- Meeting invitations include Google Meet links automatically 