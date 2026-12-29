# 📋 BriefBot — AI-Powered Candidate Summary Bot

BriefBot is a small Python script for recruiters and hiring teams. It reads candidate records from Airtable, summarizes them with OpenAI, and posts the summary to a Slack channel.

```
Airtable  →  OpenAI (gpt-3.5-turbo)  →  Slack
```

## 🚀 Features

* 🧠 Groups candidates into new applicants, missed interviews, follow-ups needed, and top fits
* 💬 Posts one dated summary message to Slack
* 🌱 A single script with four dependencies

## 🧰 Requirements

* Python 3.8 or newer
* An Airtable base with your candidates
* An OpenAI API key (usage is billed by OpenAI)
* A Slack workspace where you can install an app

## ⚙️ Setup

### 1. Clone the repo

```bash
git clone https://github.com/megasxgigavolt/BriefBot-AI-Agent.git
cd BriefBot-AI-Agent
```

### 2. Install dependencies

```bash
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Set up Airtable

Create a table (for example `Candidates`) with these fields. Names must match exactly:

| Field             | Used for                        |
| ----------------- | ------------------------------- |
| `Name`            | Candidate name                  |
| `Job Applied For` | Role                            |
| `Status`          | Where they are in your pipeline |
| `Interview Date`  | Spotting missed interviews      |
| `Fit Score`       | Picking top candidates          |

The script reads the view named `Grid view`. To use a different view, change `view` in `breifbot.py`.

<img width="1308" height="545" alt="Example Airtable candidates table" src="https://github.com/user-attachments/assets/5ce77035-92ed-4830-b45d-88e09d6cb50c" />

Then collect:

* **Personal access token:** create one at [airtable.com/create/tokens](https://airtable.com/create/tokens) with the `data.records:read` scope and access to your base. (Airtable's old API keys no longer work.)
* **Base ID:** the part of your base's URL that starts with `app`
* **Table name:** for example `Candidates`

### 4. Get an OpenAI API key

Create a key at [platform.openai.com/api-keys](https://platform.openai.com/api-keys). Project keys (`sk-proj-...`) work.

### 5. Create a Slack app

1. Go to [api.slack.com/apps](https://api.slack.com/apps) and choose **Create New App → From scratch**.
2. Name it `BriefBot` and pick your workspace.
3. Under **OAuth & Permissions**, add the `chat:write` bot token scope.
4. Click **Install to Workspace** and copy the **Bot User OAuth Token** (`xoxb-...`).
5. In the target channel, invite the bot:

   ```
   /invite @BriefBot
   ```

### 6. Create a `.env` file

In the project root:

```env
AIRTABLE_API_KEY=your_airtable_personal_access_token
AIRTABLE_BASE_ID=appXXXXXXXXXXXX
AIRTABLE_TABLE_NAME=Candidates
OPENAI_API_KEY=your_openai_api_key
SLACK_BOT_TOKEN=xoxb-your-slack-bot-token
SLACK_CHANNEL=#briefbot-updates
```

Never commit this file. It contains your secrets.

### 7. Run BriefBot

```bash
python breifbot.py
```

> The script file is currently spelled `breifbot.py`.

On success you'll see `✅ Sent to Slack!` in the terminal and the summary in your channel.

## ⏰ Running it daily

On Linux or macOS, add a `cron` entry (`crontab -e`). This runs every day at 9:00 and uses your own paths:

```cron
0 9 * * * cd /path/to/BriefBot-AI-Agent && .venv/bin/python breifbot.py >> briefbot.log 2>&1
```

On Windows, use Task Scheduler to run the same script.

## 🔧 Customizing

* **Model and tone:** edit `model` or `temperature` in `generate_summary()`
* **Summary categories:** edit the prompt in `generate_summary()`
* **Which records are included:** filter the Airtable view

## ⚠️ Known limitations

* Only the first 100 records are read (no pagination).
* Today's date isn't sent to the model, so the "Missed Interviews" section may be wrong. Check it before acting on it.
* If the Airtable request fails (bad token, base ID, or table name), the script prints `No records found.` instead of the error.
* The summary is capped at 500 tokens and can be cut off for large tables.

## 🔒 Privacy

Candidate names, roles, statuses, interview dates, and fit scores are sent to OpenAI and posted to Slack. Make sure this fits your organization's data policy, and check AI-generated summaries before making hiring decisions.

## 🙌 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to improve.

## 📄 License

[MIT](LICENSE)
