# Hardware Checkout (Team 6)

A hardware-as-a-service web app. Users create an account, create or join a project, and check hardware sets in and out of a shared pool.

**Live app:** [hardwarecheckout-team-6.onrender.com](https://hardwarecheckout-team-6.onrender.com/)

## Tech stack

- **Frontend:** React + Vite 
- **Backend:** Flask + PyMongo, served with Gunicorn 
- **Database:** MongoDB Atlas
- **Hosting:** Render

## Features

- Sign up and log in (user IDs are encrypted and passwords are hashed before storage)
- Create a project or join an existing one by its ID
- Check hardware sets (HWSet1, HWSet2) in and out for a project
- See each set's capacity, availability, and how much your project holds

## Using the app

1. **Create an account.** Go to **Login**, click **Create an account**, enter a user ID and password, and submit. The pop-up closes and the page says "Account created. Log in to continue."
2. **Log in.** Enter the same user ID and password. The nav bar now shows **Log out (your ID)**. Every page except Home and Login needs you to be logged in.
3. **Create a project.** Go to **Projects**. Under **Create a project**, fill in a Project ID, Name and Description and click **Create**. You become its first member, and it appears under **Your projects**.
4. **Or join an existing project.** Under **Use an existing project**, type a Project ID someone else created and click **Join**.
5. **Check hardware out and in.** Go to **Hardware**. Pick a project in the dropdown. For HWSet1 or HWSet2, type a quantity and click **Check out** or **Check in**. The table shows Capacity, Available, and how many your project currently holds. A message appears under the row, for example "checked out 5 of HWSet1".
6. **Log out** with the button in the nav bar.

Things that will trip you up:

- User IDs cannot contain spaces or `!`. The backend cipher only handles printable characters from `"` to `~`. Passwords have no such limit.
- A page refresh logs you out. Login state lives in React memory only.
- Checking out more than is available, or checking in more than your project holds, is rejected with a message and changes nothing.
- Hardware is shared by all projects: if project A holds 60 of HWSet1, project B can only see 40 available.

## Running locally

You need Python 3, Node, and a MongoDB connection string.

Backend:

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env        # then set MONGODB_URI
python seed.py              # first time only, creates the hardware sets
flask --app app run --port 5001
```

Frontend (in a second terminal):

```bash
cd frontend
npm install
cp .env.example .env.local  
npm run dev
```

Open the URL Vite prints (usually http://localhost:5173).

## Deployment

The app is deployed on Render: the backend as a Web Service (`backend/`, started with `gunicorn app:app`) and the frontend as a Static Site (`frontend/`, built with `npm run build`). Both redeploy automatically on every push to `main`.

In Atlas, allow `0.0.0.0/0` under **Network Access**, since Render's IPs change. On Render's free tier the backend sleeps when idle, so the first request after a while can take up to a minute.

## Environment variables

| Variable | Where | Purpose |
|---|---|---|
| `MONGODB_URI` | backend | MongoDB connection string |
| `CORS_ORIGINS` | backend | Optional. Comma-separated frontend URLs allowed to call the API |
| `VITE_API_URL` | frontend | URL of the backend API |

