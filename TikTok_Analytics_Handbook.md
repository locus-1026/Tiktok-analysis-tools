# TikTok Analytics Report Generator: User Handbook

This tool generates a visual analytics dashboard from your TikTok CSV data. It runs 100% offline in your browser.

## ⚡ Quick Start

1. Go to your folder: `C:\Users\Tan\.gemini\antigravity\scratch`
2. Double-click the `tiktok_analytics.html` file to open it in your web browser.

## 📥 Step 1: Get Your Data

You need your TikTok performance data as a `.csv` file.

1. Log in to **TikTok.com** on your computer.
2. Open **TikTok Studio** and go to the **Analytics / Data** page.
3. Choose your date range (e.g., *Last 30 Days*).
4. Click the **Export Data** button to download the `.csv` file to your computer.

## 📊 Step 2: Generate the Report

1. Open `tiktok_analytics.html` in your browser.
2. You will see an upload box in the center of the screen.
3. **Drag and drop** your downloaded `.csv` file into this box, OR **click** the box to select the file manually.
4. Your dashboard will instantly generate.

## 🖨️ Step 3: Export to PDF

To save or share your report:
1. Click the red and blue **Download PDF** button at the top right of the dashboard.
2. Wait a few seconds for the file to process.
3. The file `TikTok_Analytics_Report.pdf` will save to your Downloads folder.

## 💡 What's Inside the Report?

- **AI Summary:** A quick summary of your overall performance and biggest win.
- **Key Metrics:** Fast totals for Views, Followers Gained/Lost, Engagement Rate, Likes, Comments, and Shares.
- **Top Videos Table:** Your best videos ranked by views so you know what content performed the best.

---

## 🌐 Step 4: Publish Online with Vercel (Share via Link)

Vercel does **not** support direct file uploads. You must first put your file in a **GitHub repository**, then connect it to Vercel. Follow these steps:

### Part A — Upload to GitHub

1. Go to [github.com](https://github.com) and sign in (or create a free account).
2. Click the **+** icon (top right) → **New repository**.
3. Name it something like `tiktok-analytics`, set it to **Public**, then click **Create repository**.
4. On the next page, click **uploading an existing file**.
5. **Drag and drop** your `tiktok_analytics.html` file into the upload box.
6. Scroll down and click **Commit changes**.

### Part B — Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with your GitHub account.
2. Click **Add New → Project**.
3. Under **Import Git Repository**, find your `tiktok-analytics` repo and click **Import**.
4. Leave all settings as default → click **Deploy**.
5. Wait ~30 seconds. Vercel will give you a **public link** like:
   `https://tiktok-analytics-abc123.vercel.app`
6. Share that link with anyone — they can use the dashboard from their browser!

### 🔄 Updating the Dashboard Later

Whenever you update `tiktok_analytics.html`:
1. Go back to your GitHub repo.
2. Click **Add file → Upload files** and re-upload the updated file.
3. Vercel will **automatically redeploy** within seconds — your link stays the same!

> **Note:** The tool still processes data 100% in the browser. No TikTok data is ever sent to any server.
