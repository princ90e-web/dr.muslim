# Dr. Muslim Hassan Khalaf - Academic Website
## Complete Downloadable Package

---

## 📦 Package Contents

```
dr-khalaf-academic-website/
├── src/
│   ├── app/
│   │   ├── admin/              # CMS Dashboard
│   │   │   ├── login/          # Login page
│   │   │   ├── profile/        # Profile editor
│   │   │   ├── publications/   # Publications manager
│   │   │   ├── courses/        # Courses manager
│   │   │   ├── research/       # Research manager
│   │   │   └── platforms/      # Platforms manager
│   │   ├── api/                # API routes
│   │   │   ├── auth/           # Authentication
│   │   │   ├── profile/        # Profile CRUD
│   │   │   ├── publications/   # Publications CRUD
│   │   │   ├── courses/        # Courses CRUD
│   │   │   ├── research-areas/ # Research areas CRUD
│   │   │   ├── research-projects/
│   │   │   ├── platforms/      # Platforms CRUD
│   │   │   ├── stats/          # Statistics
│   │   │   └── seed/           # Database seeding
│   │   ├── layout.tsx          # Root layout
│   │   ├── page.tsx            # Public website
│   │   └── globals.css         # Global styles
│   ├── components/
│   │   ├── academic/           # Website components
│   │   │   ├── Navigation.tsx
│   │   │   ├── HeroSection.tsx
│   │   │   ├── AboutSection.tsx
│   │   │   ├── ResearchSection.tsx
│   │   │   ├── PublicationsSection.tsx
│   │   │   ├── CoursesSection.tsx
│   │   │   ├── PlatformsSection.tsx
│   │   │   ├── ContactSection.tsx
│   │   │   └── Footer.tsx
│   │   └── ui/                 # UI components (shadcn)
│   ├── contexts/
│   │   ├── AuthContext.tsx     # Authentication context
│   │   └── LanguageContext.tsx # Translations (EN/AR)
│   ├── lib/
│   │   ├── db.ts               # Database client
│   │   └── utils.ts            # Utilities
│   └── hooks/                  # Custom hooks
├── prisma/
│   ├── schema.prisma           # Database schema
│   └── seed.ts                 # Seed data
├── public/
│   └── logo.svg                # Site logo
├── package.json
├── next.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── .env                        # Environment variables
├── README.md                   # This file
└── DEPLOYMENT.md               # Deployment guide
```

---

## ⚡ Quick Start

### Prerequisites
- Node.js 18+ or Bun
- Git

### Installation

```bash
# 1. Extract the ZIP file
unzip dr-khalaf-academic-website.zip
cd dr-khalaf-academic-website

# 2. Install dependencies
bun install
# OR
npm install

# 3. Setup database
bun run db:push
bun run db:generate
bun run seed

# 4. Start development server
bun run dev
# OR
npm run dev

# 5. Open browser
# Website: http://localhost:3000
# Admin: http://localhost:3000/admin/login
```

---

## 🔐 Admin Login Credentials

| Field | Value |
|-------|-------|
| **Email** | `admin@drkhalaf.edu` |
| **Password** | `admin123` |

⚠️ **IMPORTANT**: Change the password after first login!

---

## 📝 How to Edit Content

### Method 1: Using CMS Dashboard (Recommended)

1. Go to `/admin/login`
2. Login with credentials above
3. Navigate to each section:
   - **Profile**: Edit name, title, bio, contact info
   - **Publications**: Add/edit/delete publications
   - **Courses**: Manage courses
   - **Research**: Update research areas and projects
   - **Platforms**: Update ORCID, ResearchGate, Scopus, Google Scholar links

### Method 2: Edit Translations File

Edit `src/contexts/LanguageContext.tsx`:

```typescript
export const translations = {
  en: {
    hero: {
      greeting: 'Welcome to My Academic Website',
      name: 'Dr. Muslim Hassan Khalaf',
      title: 'Faculty Member & Researcher',
      subtitle: 'Your custom subtitle here',
      // ... more fields
    },
    // ... more sections
  },
  ar: {
    hero: {
      greeting: 'مرحباً بكم في موقعي الأكاديمي',
      name: 'د. مسلم حسن خلف',
      // ... Arabic translations
    },
  },
}
```

### Method 3: Edit Database Directly

The SQLite database is located at `db/custom.db`. You can use:
- Prisma Studio: `bun run prisma studio`
- Any SQLite browser

---

## 🎨 Customization Guide

### 1. Change Colors

Edit `src/app/globals.css`:

```css
:root {
  /* Primary colors - Emerald/Teal theme */
  --primary: oklch(0.205 0 0);
  /* Change to your preferred color */
}
```

### 2. Change Font

Edit `src/app/layout.tsx`:

```typescript
import { YourFont } from "next/font/google";

const yourFont = YourFont({
  variable: "--font-your-font",
  subsets: ["latin"],
});
```

### 3. Add Your Photo

1. Place your photo in `public/` folder
2. Edit `src/components/academic/HeroSection.tsx`
3. Replace the placeholder with:

```tsx
<img
  src="/your-photo.jpg"
  alt="Dr. Muslim Hassan Khalaf"
  className="w-full h-full rounded-full object-cover"
/>
```

### 4. Update Academic Platform Links

Edit in CMS or in `src/components/academic/PlatformsSection.tsx`:

```typescript
const platforms = [
  {
    name: 'ORCID',
    url: 'https://orcid.org/YOUR-ORCID-ID',
    // ...
  },
  // ...
]
```

---

## 🗄️ Database Schema

### Tables

| Table | Description |
|-------|-------------|
| `User` | Admin users |
| `Profile` | Personal information |
| `Education` | Education history |
| `Experience` | Work experience |
| `ResearchInterest` | Research interests |
| `ResearchArea` | Research areas |
| `ResearchProject` | Current projects |
| `Collaborator` | Collaborators |
| `Publication` | Publications |
| `Course` | Courses |
| `AcademicPlatform` | Platform links |
| `SiteStats` | Website statistics |
| `ContactMessage` | Contact form submissions |

### Reset Database

```bash
bun run db:reset
bun run seed
```

---

## 🚀 Deployment

### Vercel (FREE - Recommended)

1. **Create GitHub repository**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/dr-khalaf.git
   git push -u origin main
   ```

2. **Deploy to Vercel**
   - Go to https://vercel.com/new
   - Import your GitHub repository
   - Click "Deploy"
   - Done! 🎉

3. **Your URLs**
   - Website: `https://dr-khalaf.vercel.app`
   - Admin: `https://dr-khalaf.vercel.app/admin/login`

### Netlify (FREE - Static Only)

For static version without CMS:

1. **Modify `next.config.ts`:**
   ```typescript
   const nextConfig: NextConfig = {
     output: "export",
     trailingSlash: true,
     images: { unoptimized: true },
   };
   ```

2. **Build and deploy:**
   ```bash
   bun run build
   # Upload 'out' folder to Netlify
   ```

### Railway (FREE Tier)

1. Go to https://railway.app
2. Sign up with GitHub
3. Deploy from repository

### Render (FREE Tier)

1. Go to https://render.com
2. Create new Web Service
3. Connect GitHub repository

---

## 📱 Features

| Feature | Status |
|---------|--------|
| Bilingual (EN/AR) | ✅ |
| RTL Support | ✅ |
| Responsive Design | ✅ |
| Admin Dashboard | ✅ |
| Profile Editor | ✅ |
| Publications Manager | ✅ |
| Courses Manager | ✅ |
| Research Manager | ✅ |
| Platform Links | ✅ |
| Contact Form | ✅ |
| SEO Optimized | ✅ |
| Dark Mode Ready | ✅ |

---

## 🔧 Available Scripts

| Command | Description |
|---------|-------------|
| `bun run dev` | Start development server |
| `bun run build` | Build for production |
| `bun run start` | Start production server |
| `bun run lint` | Run ESLint |
| `bun run db:push` | Push schema to database |
| `bun run db:generate` | Generate Prisma client |
| `bun run seed` | Seed database with sample data |

---

## 🆘 Troubleshooting

### Database Issues
```bash
# Reset everything
rm -rf db/custom.db
bun run db:push
bun run seed
```

### Build Errors
```bash
# Clear cache
rm -rf .next node_modules
bun install
bun run build
```

### Can't Login
1. Make sure database is seeded: `bun run seed`
2. Check credentials: `admin@drkhalaf.edu` / `admin123`
3. Clear browser cookies

---

## 📞 Support

For issues or questions:
1. Check this README
2. Check DEPLOYMENT.md
3. Review the code comments

---

## 📄 License

This project is created for Dr. Muslim Hassan Khalaf.
Feel free to modify and use for your academic website.

---

**Version**: 1.0.0
**Last Updated**: March 2025
