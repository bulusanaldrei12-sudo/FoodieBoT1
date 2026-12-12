# 🤖 FOODIE BOT – Food Selling Management System
A static website (HTML + CSS + JavaScript only). No PHP, MySQL, XAMPP or server. Works on GitHub Pages.

## Features
Welcome + login pages · Dashboard (today's revenue/profit, totals, best seller, line chart, recent sales) · Food Management (add/edit/delete/search) · New Transaction (auto price, capital, revenue, profit) · Profit & Revenue (totals + daily/weekly/monthly chart) · Sales History (search, date filter, details, edit, delete with confirmation) · Reports (daily/weekly/monthly, CSV export, print to PDF) · Settings (business name, username, password, clear records, JSON backup/restore) · Interactive 3D robot chef (Three.js).

Each sale keeps its own selling price and capital cost, so changing a food's price later never changes old profit.

## Run it
Double-click `index.html` (internet needed once for the Three.js robot library).
**Login:** `admin` / `admin123` – change it in Settings. Sample foods/transactions are included: delete foods in Food Management and use Settings → Clear All Records for sales.

## ⚠️ Where is my data?
Records are saved in **localStorage**: they belong to one browser on one device and do **not** sync between devices. Clearing browser data erases them. Use **Settings → Backup Data** to download a JSON file, and **Restore Backup** to load it on another browser or device. The login only blocks casual visitors (everything runs in the browser).

## Upload to GitHub
1. Create a repository on github.com (e.g. `FoodieBoT`).
2. Click **Add file → Upload files**, drag in the *contents* of this folder (`index.html`, `css`, `js`, `assets`, `README.md`, `.gitignore`), then **Commit changes**.
   Or use Git: `git init && git add . && git commit -m "Foodie Bot" && git branch -M main && git remote add origin <repo-url> && git push -u origin main`

## Enable GitHub Pages
Repository **Settings → Pages → Source: Deploy from a branch → Branch: main, folder: / (root) → Save**. After 1–2 minutes your site is at `https://<username>.github.io/<repo-name>/`.

## Screenshots
_(add images here)_
