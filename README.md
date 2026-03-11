# Online Campus Event Scheduler

This repository contains a **Next.js** application designed for managing campus events. Users can browse,
register, and manage events, while administrators can create, edit, and oversee all campus activities.
The project uses **Supabase** for authentication, database management, and realtime features.

## 🚀 Features

- Public event listing and filtering
- User authentication (signup/login)
- Event registration and ticketing
- Admin dashboard for event creation and oversight
- Favorites and personal event management
- Attendance tracking and reporting
- Responsive UI with custom components

## 🛠 Tech Stack

- **Framework:** Next.js 14 (app router)
- **Language:** TypeScript
- **UI:** Tailwind CSS
- **Database:** PostgreSQL via Supabase
- **Auth & Backend:** Supabase serverless functions

## 📁 Project Structure

```text
/app               # Next.js app routes and pages
/components        # Reusable React components
/lib               # Shared utilities and type definitions
/public            # Static assets
/styles            # Global and component styles
/scripts           # SQL scripts for database schema and seeding
```

## ⚙️ Getting Started

### Prerequisites

- Node.js 20+
- pnpm (package manager)
- A Supabase project (free tier works)

### Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/your-org/Group-project-OCES-ST.git
   cd Group-project-OCES-ST
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Configure environment**
   Copy `.env.example` to `.env.local` and fill in your Supabase credentials:
   ```env
   NEXT_PUBLIC_SUPABASE_URL=...
   NEXT_PUBLIC_SUPABASE_ANON_KEY=...
   SUPABASE_SERVICE_ROLE_KEY=...
   ```

4. **Initialize the database**
   Run the SQL scripts under `scripts/` in order against your Supabase database.
   ```bash
   psql $DATABASE_URL -f scripts/001_create_tables.sql
   psql $DATABASE_URL -f scripts/002_create_functions.sql
   psql $DATABASE_URL -f scripts/003_seed_data.sql
   # continue with any additional scripts as needed
   ```

5. **Run the development server**
   ```bash
   pnpm dev
   ```

Open [http://localhost:3000](http://localhost:3000) to view the app.

## 🧪 Testing

_No tests included yet; contributions welcome!_

## 📦 Deployment

The app can be deployed on any platform supporting Next.js (Vercel, Netlify, etc.).
Set the same environment variables on the host and ensure Supabase credentials are secure.

## 💡 Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add feature"`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a pull request

Please follow the repo's coding standards and update documentation as needed.

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*You can also refer to the in-app documentation or contact the maintainers for questions.*
