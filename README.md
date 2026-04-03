🗳️ Secure Online Election System
A Serverless Voting Platform for Professional Organizations
Built by Shambudu Rajesh | Founder of Dream Ladders
📌 Project Overview
This project is a lightweight, secure, and serverless online voting application designed to facilitate elections for professional bodies (such as the Licensed Surveyors of Telangana). It eliminates the need for expensive database hosting by leveraging Google Apps Script (GAS) as a backend and Google Sheets as a live database.
🚀 Key Features
Token-Based Authentication: Each voter receives a unique, single-use 6-character token via email.
Anti-Fraud Logic: The system checks the Voters ledger in real-time to prevent double-voting.
Automated Distribution: A built-in script generates tokens and emails them to a bulk list of voters with one click.
Live Results Dashboard: Results are aggregated and updated dynamically using asynchronous API calls.
Serverless Architecture: Hosted entirely on GitHub Pages and Google Cloud Infrastructure.
🛠️ Technical Stack
Frontend: HTML5, CSS3, JavaScript (ES6 Fetch API)
Backend: Google Apps Script (Serverless Functions)
Database: Google Sheets API
Communication: Gmail App Service (SMTP Integration)

📂 System Architecture
Admin Layer: The admin manages the Candidates and Voters sheets.
Automation Layer: generateAndSendTokens() creates unique IDs and sends invitations.
Client Layer: The voter enters their token on the GitHub-hosted web app.
Validation Layer: The doPost function verifies the token's existence and "Voted" status.
Persistence Layer: Once validated, the vote is recorded, and the voter is marked "YES" in the ledger.

⚙️ Setup & Deployment
1. Google Sheet Configuration
Create a spreadsheet with two tabs:
Voters: Columns: Name, Email, Token, Voted, CandidateID.
Candidates: Columns: ID, Candidate Name.
2. Backend Deployment
Open Extensions > Apps Script in your sheet.
Paste the Code.gs provided in this repository.
Click Deploy > New Deployment.
Select Web App, set access to Anyone, and copy the provided URL.
3. Frontend Setup
Update the const API variable in index.html with your Google Web App URL.
Host the index.html on GitHub Pages.
🛡️ Security Considerations
Privacy: Voter identity is decoupled from the vote choice in the results view to ensure ballot secrecy.
Integrity: Tokens are generated using a random alphanumeric generator to prevent "guessing" attacks.
Scalability: Optimized to handle up to the Google Daily Quota (100–1500 emails depending on account type).

👨‍💻 About the Author
I am a Licensed Land Surveyor and DevOps Engineer based in Telangana. I specialize in bridging the gap between traditional engineering sectors and modern cloud automation.
Connect with me:
Website: Dream Ladders
LinkedIn: [Search: Shambudu Rajesh]
