<div align="center">

  <img src="https://raw.githubusercontent.com/sahebkhadem/risto/refs/heads/master/public/img/logo.webp" alt="Risto Logo" width="200" />

### A Modern Anime Tracker for Enthusiasts

Track, organize, and manage your anime watchlist with a clean and intuitive interface.

[![Live Demo](https://img.shields.io/badge/demo-live-success?style=for-the-badge)](https://risto-peach.vercel.app/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

</div>

---

## 🚀 Tech Stack

<div align="center">

![Next.js](https://img.shields.io/badge/Next.js_15-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=react&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

## 📸 Showcase

![Risto Homepage](./public/img/mockup.png)

## ✨ Features

- 📺 **Anime Tracking** — Add anime and manage status (watching, completed, planned, etc.)
- 🔐 **Authentication** — Email + password auth with email verification and secure sessions
- 🔍 **Search & Filter** — Quickly find anime in your list
- 📊 **Progress Tracking** — Track watching progress and basic statistics
- 🌙 **Dark Mode** — Built-in theme support
- 📱 **Responsive** — Works well on desktop and mobile
- ✅ **Type-safe Forms** — React Hook Form + Zod validation
- 🧪 **Tests** — Unit tests with Jest

## 🎯 Getting Started

### Prerequisites

- Node.js 18 or higher
- npm / yarn / pnpm / bun
- MongoDB database

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/sahebkhadem/risto.git
   cd risto
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**

   ```bash
   cp .env.example .env.local
   # or
   npm run setup-env
   ```

   Then fill in the values in `.env.local`:

   ```env
   DATABASE_URL="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?retryWrites=true&w=majority"
   RESEND_API_KEY="your_resend_api_key"
   NEXT_PUBLIC_APP_URL="http://localhost:3000"
   SESSION_COOKIE_NAME="session_token"
   NODE_ENV="development"
   ```

4. **Initialize the database**

   ```bash
   npx prisma generate
   npx prisma db push
   ```

5. **Start the development server**

   ```bash
   npm run dev
   ```

6. Open [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```
risto/
├── prisma/
│   └── schema.prisma
├── scripts/
│   └── create-env.js
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── api/                # API routes (auth, users, etc.)
│   │   ├── page.tsx
│   │   └── layout.tsx
│   ├── components/
│   │   ├── ui/                 # shadcn/ui components
│   │   └── anime-dialog/
│   ├── emails/                 # React Email templates
│   ├── hooks/
│   ├── lib/                    # Prisma client, session utils, helpers
│   ├── store/                  # Zustand stores
│   └── types/
├── public/
│   └── img/
└── ...
```

## 🛠️ Built With

- **Next.js 15** + **React 19** + **TypeScript**
- **MongoDB** + **Prisma**
- **Tailwind CSS v4** + **shadcn/ui**
- **Zustand** for client state
- **React Hook Form** + **Zod** for forms
- **Resend** + **React Email** for authentication emails
- **Jest** for testing
- **Vercel** for deployment

## 🚀 Deployment

Deployed on Vercel. To deploy your own instance:

1. Push the repo to GitHub
2. Import the project in Vercel
3. Add the environment variables
4. Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/sahebkhadem/risto)

## 📝 Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run setup-env    # Create .env.local with placeholders
npm run test         # Run tests
npm run test:watch   # Run tests in watch mode
```

## 📄 License

This project is licensed under the MIT License.

## 📧 Contact

**Saheb Khadem** — [GitHub](https://github.com/sahebkhadem)

**Live Demo:** [https://risto-peach.vercel.app](https://risto-peach.vercel.app)  
**Repository:** [https://github.com/sahebkhadem/risto](https://github.com/sahebkhadem/risto)

---

<div align="center">
  Made by Saheb Khadem
</div>
