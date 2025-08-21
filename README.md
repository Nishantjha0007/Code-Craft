<h1 align="center">
  ✨ SaaS Code Editor – Code-Craft (Next.js 15) ✨
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Next.js-15-black?style=flat&logo=next.js" />
  <img src="https://img.shields.io/badge/TypeScript-5-blue?style=flat&logo=typescript" />
  <img src="https://img.shields.io/badge/TailwindCSS-3-38B2AC?style=flat&logo=tailwindcss" />
  <img src="https://img.shields.io/badge/Convex-Backend-purple?style=flat" />
  <img src="https://img.shields.io/badge/Clerk-Auth-orange?style=flat" />
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat" />
</p>

---

## 🚀 Overview

**Code-Craft** is a full-stack, browser-based code editor built with **Next.js 15**, **Convex**, **Clerk**, and **TypeScript**.  
It provides a VS Code–inspired interface with multi-language support, smart output handling, theme customization, and community-powered code sharing.

---

## ✨ Highlights

### 🛠 Tech Stack
- **Frontend**: Next.js 15 (App Router), TypeScript, Tailwind CSS, Radix UI, Lucide Icons  
- **Backend**: Convex (real-time DB + functions), Clerk (authentication + webhooks)  
- **Monetization**: Lemon Squeezy (Free & Pro plans)

### 💡 Core Features
- Online IDE with **10 programming languages**
- **5 customizable VS Code themes**
- Smart output with success/error states
- Community-based **code snippet sharing**
- Personal profiles with snippet histories
- Comprehensive **dashboard** (stats, filters, search)
- Adjustable font sizes
- **Webhook integration** support
- Step-by-step **deployment guide**

---

## ⚙️ Setup Instructions

### 1️⃣ Environment Variables

Create a `.env` file in the project root:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CONVEX_URL=your_convex_project_url
CONVEX_DEPLOYMENT=your_convex_deployment_name

2️⃣ Run Locally
npm install
npm run dev


📜 License
This project is licensed under the MIT License.
MIT License

Copyright (c) 2025 Nishant Kumar

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
