# WattWiseProject
School Project, for GROUP PROJECT 26/27


# Local install and setup guide
### 1. before starting make sure the following are installed:
   - python
   - Node.js
   - npm
this can be checked by using this command:
```powershell
py --version
node --version
npm --version
```

### 2. clone or download the repo
The structure should look like this:
```powershell
WattWiseProject-main/
│
├── requirements.txt
├── package.json
│
└── Wattwise/
    │
    ├── Backend/
    │   └── app/
    │       └── src/
    │
    └── Frontend/
        ├── src/
        ├── package.json
        └── vite.config.js
```
## Backend setup
### 1. change to the backend:
```powershell
cd Wattwise/Backend/app/src
```
### 2. Install backend dependencies
```powershell
py -m pip install -r ..\..\..\..\requirements.txt
```
### 3. Configure environment variables
```powershell
Copy-Item env-example .env
```
when opening .env it should look like this:
```powershell
RESEND_API_KEY=PASTEKEYHERE

RESEND_TEST_EMAIL=PASTEEMAILHERE 

SECRET_KEY=wattwise-development-secret-key
```
**Email config**
the project uses Resend to send password reset emails to do this you must set up your own Resend email and API token

https://resend.com/login

**!IMPORTANT!**

when you're using Resend's testing setup, password-reset emails can only be sent to the email address linked to your Resend account. Make sure you use that same email when creating your WattWise account, otherwise you won't receive the reset email.


### 4. start backend
```powershell
py -m uvicorn main:app --reload
```
if successful you should see this:

http://127.0.0.1:8000

## Frontend setup

### 1. open a second terminal
keep the backend running and switch to the frontend folder in your second terminal
```powershell
cd Wattwise/Frontend
```

### 2. install frontend dependencies
```powershell
npm install
```

### 3. start the frontend
```powershell
npm run dev
```
if successful you should see this:

http://localhost:5173

this will allow you to interact with the project
