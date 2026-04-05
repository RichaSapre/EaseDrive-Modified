# EaseDrive (Modified)

This repository is a modified version of the original EaseDrive project, repurposed for another class.

## Project Overview
EaseDrive is a modern file storage and management application built with:
- **Framework**: [Next.js](https://nextjs.org/)
- **Styling**: [Tailwind CSS](https://tailwindcss.com/)
- **Database/Auth**: [Appwrite](https://appwrite.io/)
- **Components**: [Radix UI](https://www.radix-ui.com/) & [Shadcn/UI](https://ui.shadcn.com/)

## Getting Started

### 1. Install Dependencies
```bash
npm install
```

### 2. Configure Environment Variables
You'll need to set up an Appwrite project and add your credentials to a `.env.local` file. Refer to `lib/appwrite/config.ts` for the required keys.

### 3. Run Development Server
```bash
npm run dev
```

## How to push to your own GitHub
1. Create a new empty repository on GitHub.
2. Run the following commands:
```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```
