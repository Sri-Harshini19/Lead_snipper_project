# 🚀 Lead Sniper – High-Value GitHub Lead Tracker

## 📌 Project Overview

The **Lead Sniper** workflow is an automated system built using **n8n** that tracks high-value GitHub users who star a repository. It enriches their profile data, filters them based on influence, and sends a notification to Slack with a generated sales pitch.

---

## 🎯 Objective

To identify and track **high-value GitHub users** based on:

* Number of followers
* Number of public repositories

And notify a team via Slack for potential outreach.

---

## ⚙️ Tools & Technologies Used

* **n8n** – Workflow automation
* **GitHub API** – Fetch user profile data
* **Slack API** – Send notifications
* **Set Node (Simulated AI)** – Generate sales pitch

---

## 🔄 Workflow Explanation

### 1. Trigger (HTTP Request)

* Fetches user data from GitHub API:

```
https://api.github.com/users/{username}
```

---

### 2. Filter (IF Node)

Checks if the user is a **high-value lead**:

* Followers > 100
  **OR**
* Public Repositories > 50

Only users satisfying this condition proceed.

---

### 3. Data Enrichment (Set Node)

* Adds a field called `sales_pitch`
* Simulates AI-generated outreach message:

> "This user is a highly active developer and a strong potential collaborator for our product."

---

### 4. Output (Slack Node)

* Sends a formatted message to a Slack channel (`#high-value-leads`)
* Includes:

  * Username
  * Bio
  * Company
  * Followers
  * Public repositories
  * Sales pitch

---

## 📢 Sample Output

```
🚀 New High-Value Lead Detected!

👤 Username: octocat
👤 Name: Monalisa Octocat
🧠 Bio: Design and build all the things
🏢 Company: GitHub
⭐ Followers: 120
📦 Public Repos: 52

💡 Sales Pitch:
This user is a highly active developer and a strong potential collaborator for our product.
```

---

## ⚠️ Challenges Faced

### 1. GitHub API Rate Limits

* Faced API rate limit errors
* Solution:

  * Used authenticated requests (optional)
  * Minimized unnecessary API calls

---

### 2. Slack Integration Issues

* Faced `channel_not_found` error
* Solution:

  * Added required scopes:

    * `chat:write`
    * `channels:read`
  * Reinstalled Slack app
  * Invited bot to channel

---

### 3. OpenAI Quota Limit

* Could not use AI node due to quota limits
* Solution:

  * Used **Set Node** to simulate AI-generated sales pitch

---

## 🧠 Logic Summary

```
HTTP Request → IF → Set → Slack
```

* Fetch user data
* Filter high-value users
* Add sales pitch
* Send Slack notification

---

## 📁 Submission Includes

* Workflow JSON file
* Slack output screenshot
* Demo recording
* README file

---

## 🚀 Future Improvements

* Integrate real AI (OpenAI) for dynamic sales pitch
* Store leads in Google Sheets or database
* Automate GitHub Stargazer tracking
* Add email/CRM integration

---

## 👨‍💻 Author

Developed as part of an automation assignment using n8n.

---
