🤖 Form Submission Automation using n8n + GoogleSheets
---------------------------------------------------------

📌 Project Overview
---------------------
This project demonstrates a no-code automation workflow built using n8n, where user-submitted form data isautomatically captured and stored in
Google Sheets — without writing a single line of code.Every time a user fills out and submits the form, the data flows through an n8n workflow and gets appended as a newrow in a connected Google Sheet in real time.

🎯 Objectives
----------------
✅ Create a live form using n8n's built-in Form Trigger
✅ Capture user-submitted data (Name, Email, Message)
✅ Automatically send and store the data in Google Sheets
✅ Understand basic no-code automation workflows
✅ Activate and deploy a live workflow

🧩 What Was Built 
A Form Submission Automation System where:
User fills form → n8n Form Trigger → Google Sheets Node → New Row Added ✅
Component                   Tool Used
-------                      --------
Form Creation               n8n Form Trigger Node
Workflow Automation         n8n
Data Storage                Google Sheets
Authentication              Google OAuth2
Timestamp                   n8n $now variable

🛠️Tools & Technologies
-----------------------
Tool                        Purpose
-----                      ----------
n8n                        Workflow automation platform
Google Sheets              Data storage and tracking
Google OAuth2              Secure authentication between n8n and Google
n8n Form Trigger           Built-in form builder and URL generator
n8n Expression Editor      Dynamic field mapping using $json variables

📋 Form Fields
----------------
The form captures the following user inputs:
Field                   Type                   Required
-----                   ----                   ---------
Name                    Text                   ✅ Yes
Email                   Email                  ✅ Yes
Message / Feedback      Textarea               ❌ No
Submitted At            Auto (Date)            ✅ Auto-generated

🗂️Google Sheet Structure
-------------------------
Column A                Column B                Column C             Column D
--------                --------                --------             ------------
Name                    Email                   Message              Submitted At
-------                 --------                --------             ------------
John Doe               john@example.com         Great service!       2025-04-30T10:23:00Z
Jane Smith             jane@example.com         Keep it up!          2025-04-30T11:05:00Z

⚙️Workflow Architecture
------------------------
┌─────────────────────┐
│ n8n Form Trigger  │ ← User submits the form via URL
│ (Form URL - Live) │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Form Data Captured │ ← $json.Name, $json.Email, $json.Message
│ (Webhook Payload)  │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│ Google Sheets Node │ ← Maps fields to columns, appends new row
│ (Append Row Mode)  │
└─────────────────────┘
         │
         ▼
┌─────────────────────┐
│ Google Sheet ✅ │ ← New row added with all form data
└─────────────────────┘

📐 Field Mapping (n8n Expressions)
------------------------------------
Inside the Google Sheets node, these expressions were used to map form data:

Google Sheet Column                        n8n Expression
-------------------                        ---------------
Name                                       {{ $json.Name }}
Email                                      {{ $json.Email }}
Message                                    {{ $json.Message }}
Submitted At                               {{ $now }}
💡 The Submitted At field was set to type Date in the Google Sheets node to correctly store timestamps.

🚀 Step-by-Step Setup Guide
---------------------------
Step 1 — Create the Workflow in n8n

1.Log in to n8n.io
2.Click "New Workflow"
3.Name it Form → Google Sheets

Step 2 — Add Form Trigger Node

1.Click "+" → Search "n8n Form Trigger"
2.Add fields: Name (Text), Email (Email), Message (Textarea)
3.Click "Test Step" to generate the Form URL
4.Save the Form URL

Step 3 — Set Up Google Sheets

1.Create a new Google Sheet at sheets.google.com
2.Add headers in Row 1:Name | Email | Message | Submitted At
3.Copy the Sheet URL

Step 4 — Add Google Sheets Node in n8n

1.Click "+" → Search "Google Sheets"
2.Set Operation to "Append Row"
3.Authenticate via Google OAuth2
4.Select your spreadsheet and sheet

Step 5 — Map the Fields
1.Add 4 value fields in the Google Sheets node
2.Use the expressions from the mapping table above
3.Set Submitted Attype to Date, value to {{ $now }}

Step 6 — Test the Workflow

1.Click "Execute Step" on Form Trigger node
2.Open the Form URL in your browser
3.Fill and submit the form
4.Check Google Sheets for the new row ✅

Step 7 — Activate the Workflow
1.Toggle "Active" switch in the top-right corner of the workflow editor
2.The form now works 24/7 without manual intervention
3.Share the Form URL for live submissions

🧪 Testing & Validation
------------------------

Test                                             Result
-----                                            -------
Form loads correctly                             ✅ Pass
Name field captured                              ✅ Pass
Email field captured                             ✅ Pass
Message field captured                           ✅ Pass
Submitted At auto-generated                      ✅ Pass
Each submission = new row                        ✅ Pass
Workflow active without manual trigger           ✅ Pass

🧠 Skills Acquired
--------------------
Skill                        Description
-----                        -----------
No-code Automation           Built a complete workflow without writing code
Form Handling                Created and deployed a live form using n8n
Data Mapping                 Linked form fields to spreadsheet columns using expressions
Google Sheets Integration    Connected Google Sheets via OAuth2 authentication
Workflow Testing             Validated end-to-end data flow before going live
Workflow Activation          Deployed the workflow for live, continuous operation

📤 Submission Links
--------------------
Resource                     Link
--------                     -----
📝 Form URL                 [(https://fahisap.app.n8n.cloud/form/91251bed-c5bb-4724-9597-207e7689ee6f)]
📊 Google Sheet             [(https://fahisap.app.n8n.cloud/form/91251bed-c5bb-4724-9597-207e7689ee6f)]

📸 Screenshots
---------------
n8n Workflow Canvas

Form in browser

Google Sheet with submitted rows

👤 Author
-----------
[FAHISA PALLIKKATTIL]
GitHub: @github/fahisapallikkattil

📄 License
-----------
This project is open source and available under the MIT License.

