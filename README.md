# 📞 Missed Call - After Hours Automation

> An n8n workflow that automatically handles missed calls received after office hours.

When a customer calls After-Hours (10 PM - 8 AM) and the call is missed, this workflow records the call, alerts the team, and sends a Google Review follow-up to the customer.

---

## 🎯 Problem Solved

- Night calls were getting lost
- Customer data was not being saved anywhere
- Team had no idea in the morning who called
- Google Reviews were very low

This workflow makes all of this automatic.

---

## ⚙️ Workflow Flow

Webhook (Missed Call) -> IF - Is Call After-Hours? -> Google Sheets - Add New Row -> Gmail - Send Alert To Team -> Wait - 1 Hour -> Gmail - Send Review Email To Customer

---

## 🔍 Node by Node Explanation

### 1. Webhook - Webhook
- Catches call data from Twilio / Phone System
- Method: POST
- We get from it: From (Caller phone number)

### 2. IF - If
- Checks if the call is After-Hours or not
- Logic: {{ $now.hour >= 22 || $now.hour < 8 }}
- Meaning: 10 PM to 8 AM calls are considered After-Hours
- If TRUE, it goes forward, otherwise it stops

### 3. Google Sheets - Append row in sheet
- Adds a new row in the Sheet
- Columns:
    - Phone - Masked Number
    - Call Time - Time of the call
    - Is After Hours - TRUE
    - Status - Missed - After Hours
    - Email sent - No / Yes
    - Review Sent - No / Yes

### 4. Gmail - Send a message (Alert)
- Sends Email Alert to the team
- Subject: Missed Call - After Hours
- Message contains Masked Phone and Time

### 5. Wait - Wait
- Waits for 1 Hour
- So the customer is not disturbed immediately
- Note: For video demo it was set to 1 Minute, in the real project it is 1 Hour.

### 6. Gmail - Send a message1 (Review)
- Sends Google Review email to the customer
- Subject: How was your experience? Please leave a Google Review
- Contains the Google Review link of the business

---

## 🔐 Privacy Feature - Phone Masking

The full phone number is never saved. Only the last 4 digits are visible.

Example:
+923001234567  ->  XXX-XXX-4567

Code: {{ 'XXX-XXX-' + $json.body.From.slice(-4) }}

---

## 📦 Installation - How To Use?

### Step 1: Download File
Download Missed Calls-Project.json from this repo.

### Step 2: Import in n8n
1. Open your n8n
2. Click ... on top -> Import
3. Select the JSON file

### Step 3: Connect Your Accounts
- Google Sheets - Select your Sheet, connect your account
- Gmail - Connect your Gmail account
- Important: My credentials in this file will not work for you, you must connect your own.

### Step 4: Set Your Own Data
- In Gmail node, put your own Email
- In Review node, put your own Business Google Review Link
- In Sheets node, put your own Sheet Document ID

### Step 5: Activate
- Change from Inactive to Active
- Now you will get the Webhook URL, put it in your Phone System / Twilio.

---

## 🧪 Testing - How To Test?

1. In n8n, click Execute workflow
2. Open Hoppscotch / Postman
3. Paste the Webhook Test URL, Method POST
4. In Body, send this full data:
{
  "From": "+923001234567",
  "Call Time": "2026-12-08 11:15",
  "Is After Hours": "Yes",
  "Status": "Missed",
  "Email sent": "Yes",
  "Review Sent": "Pending"
}
5. Click Send
6. Check:
      - Did a new row come in the Sheet?
      - Did Alert Email come in Gmail?
      - Did Review Email come after 1 Hour?

---

## 🛠️ Tools Used
- n8n - Automation
- Google Sheets - Data Storage
- Gmail - Email Alerts
- Webhook - To Receive Call Data

---

## 👨‍💻 Author
Muhammad Usman
Built for After-Hours Call Handling & Customer Follow-up Automation
