# CloudBase + Vite Web App

A React (Vite) web app that uses Tencent CloudBase. After connecting to CloudBase, it lists the MySQL tables and lets you preview table data.

## Quick Start (After Cloning)

```bash
git clone https://github.com/<username>/CloudBase-Vite.git
cd CloudBase-Vite
cp .env.example .env   # fill in the environment variables in .env
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## Prerequisites

1. **Security domain setting (required to resolve CORS)**  
   In the CloudBase console, go to [Environment Settings / Security Settings](https://tcb.cloud.tencent.com/dev#/env/safety-source) and  
   use **添加域名** (Add domain) to add the following.
   - `localhost:5173` (Vite's default port)
   - `127.0.0.1:5173` if needed  
   ⚠️ Do not include `http://`; enter it only in the form `localhost:5173`.  
   The setting takes effect about 1–10 minutes later, and CORS errors are resolved once it does.

2. **Environment variables**  
   Create a `.env` file based on `.env.example` and fill in the following values.
   - `VITE_CLOUDBASE_ENV_ID`: environment ID
   - `VITE_CLOUDBASE_REGION`: region (for example, `ap-singapore`)
   - `VITE_CLOUDBASE_ACCESS_KEY`: Publishable Key (issued in the API key settings)

## Installation and Running

```bash
npm install
npm run dev
```

Open `http://localhost:5173` (or the address shown in the terminal) in your browser.

## Listing MySQL Tables

Listing MySQL tables is a **server-only API**, so the web client retrieves the list through a Cloud Function.

1. **Deploy the Cloud Function**  
   Upload the `cloudfunctions/getTableList` folder to **云函数** (Cloud Functions) in the CloudBase console.
   - Function name: `getTableList`
   - Create the function in the CloudBase online editor, paste in the same `index.js` and `package.json` contents as in this project, and  
     run **「保存并安装依赖」** (Save and install dependencies) to deploy it.
   - A MySQL-type database must be attached to the environment.

2. **Query from the web app**  
   In the app, click **「연결 확인」** (Check connection) and then the **「테이블 목록 조회」** (List tables) button. The deployed `getTableList` Cloud Function is called and the MySQL table list is displayed.

3. **Preview table data**  
   If you deploy the `cloudfunctions/getTableData` Cloud Function the same way, **clicking a table name** in the list shows sample data from that table (up to 20 rows).

## Project Structure

- `src/cloudbase.js` — CloudBase JS SDK initialization
- `src/App.jsx` — UI for checking the connection, listing tables, and previewing table data
- `cloudfunctions/getTableList/` — Cloud Function that lists MySQL tables
- `cloudfunctions/getTableData/` — Cloud Function that fetches sample data from the selected table

## Uploading to GitHub

1. Create a **New repository** on [GitHub](https://github.com/new) (example repository name: `CloudBase-Vite`)
2. Run the following in a terminal (replace `YOUR_USERNAME` and `CloudBase-Vite` with your own repository):

```bash
cd /Users/pumila-1/Cursor/CloudBase-Vite
git remote add origin https://github.com/YOUR_USERNAME/CloudBase-Vite.git
git branch -M main
git push -u origin main
```

If you use the GitHub CLI:

```bash
cd /Users/pumila-1/Cursor/CloudBase-Vite
gh repo create CloudBase-Vite --private --source=. --remote=origin --push
```

## References

- [CloudBase JS SDK V2 initialization](https://docs.cloudbase.net/en/api-reference/webv2/initialization)
- [Writing CloudBase Cloud Functions](https://docs.cloudbase.net/en/cloud-function/how-coding)
