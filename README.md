**English** | [简体中文](./README_ZH.md)

# FlowCube 🌍✨

**FlowCube · Grow a Planet Through Focus**

A cyberpunk-style focus timer that lets you cultivate a planetary ecosystem through focused time.

<p align="center">
  <img src="./assets/flowcube-product.png" alt="FlowCube product" width="520" />
</p>

## 🎬 Demo Video

https://github.com/user-attachments/assets/8d239d47-3981-4735-8a8b-894c2c9944af

## 🎉 Ready Out of the Box

**No configuration required. Start using it right away!**

### Quick Start

```bash
# Install dependencies
npm install

# Start the development server
npm run dev
```

Open http://localhost:5173 to get started.

### Features

- ✅ **Preconfigured database**: Supabase is integrated and ready to use
- ✅ **User authentication**: Secure email/password sign-in
- ✅ **Personal data**: Each user has an isolated database space
- ✅ **Focus timer**: Count-up and countdown modes
- ✅ **Planet growth**: Evolve your planet based on focused time
- ✅ **Statistics**: Track your focus progress
- ✅ **Cyberpunk aesthetic**: An immersive UI design

---

## 🚀 User Guide

### 1️⃣ Create an Account

1. Open the sign-in page
2. Click "Create Account"
3. Enter **any username** and a password of at least 6 characters
   - You can use any string, such as `admin`, `player1`, or `test`
   - You may also use an email address (optional)
4. Click "REGISTER OPERATOR"
5. **No email verification is required. Sign in immediately!** ✨

### 2️⃣ Start Focusing

1. Sign in and open the home page
2. Choose a focus mode (study/workout)
3. Set the focus duration
4. Start focusing and watch your planet grow!

### 3️⃣ Review Your Progress

- **Home**: View focus statistics for the current week
- **Planet**: See the current growth stage of your planet
- **Universe**: Browse your focus history

---

## 🌱 Planet Growth System

Your planet evolves as your total focused time increases:

| Focus Time | Planet Stage | Visual Appearance |
|------------|--------------|-------------------|
| 0–5 hours | Barren | Gray rocky planet |
| 5–15 hours | Sprouting | Green vegetation begins to appear |
| 15–30 hours | Flourishing | Lush vegetation covers the planet |
| 30+ hours | Flow | A complete ecosystem |

---

## 🔧 Advanced Configuration (Optional)

### Use Your Own Supabase Project

If you want full control over your data:

1. Copy `.env.example` to `.env`
2. Add your Supabase credentials:
   ```bash
   VITE_SUPABASE_URL=https://your-project.supabase.co
   VITE_SUPABASE_ANON_KEY=your-anon-key
   ```
3. Run `supabase-schema.sql` in Supabase to initialize the database

See [SUPABASE_SETUP.md](./SUPABASE_SETUP.md) for detailed instructions.

---

## 📊 Database Structure

The application uses a Supabase PostgreSQL database:

- **user_stats**: User statistics such as total focused time and session count
- **focus_sessions**: Detailed records for each focus session
- **Automatic triggers**: Update statistics when a focus session is completed
- **Row-level security**: Protects the privacy of user data

---

## 🛠️ Tech Stack

- **Frontend**: React 19 + TypeScript
- **Routing**: React Router v7
- **Styling**: Tailwind CSS 4
- **Animation**: Motion
- **Database**: Supabase (PostgreSQL)
- **Authentication**: Supabase Auth
- **Build tool**: Vite 6

---

## 📝 Development

### Project Structure

```text
flow-cube_demo/
├── src/
│   ├── components/       # Reusable components
│   ├── pages/            # Page components
│   ├── lib/              # Utilities (Supabase client)
│   ├── App.tsx           # Application entry
│   └── main.tsx          # React entry
├── .env                  # Environment variables (preconfigured)
├── .env.example          # Environment variable template
├── supabase-schema.sql   # Database initialization script
└── package.json
```

### Available Commands

```bash
# Development mode
npm run dev

# Build for production
npm run build

# Preview the production build
npm run preview

# Type checking
npm run lint

# Remove build files
npm run clean
```

---

## 🔒 Security

- ✅ Secure authentication with Supabase Auth
- ✅ Row-level security (RLS) protects user data
- ✅ Automatic JWT token management
- ✅ Encrypted password storage
- ✅ Encrypted HTTPS transport

---

## 📄 License

Apache-2.0

---

## 🙏 Acknowledgments

Thanks to Supabase for providing a free database service!

---

**Start your focus journey and grow a planet of your own!** 🌍✨
