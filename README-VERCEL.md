# Vercel Deployment Guide - Ishchi-Admin Topshiriqlar Tizimi

Bu qo'llanma loyihani Vercel ga deploy qilish uchun mo'ljallangan.

## Deployment Qadamlari

### 1. Vercel Account
- [vercel.com](https://vercel.com) da ro'yxatdan o'ting
- GitHub hisobingiz bilan bog'lang

### 2. GitHub Repository
- Loyihani GitHub repository ga yuklang
- Repository public yoki private bo'lishi mumkin

### 3. Vercel Project Yaratish
1. Vercel dashboard ga kiring
2. "New Project" tugmasini bosing
3. GitHub repository ni tanlang
4. Import qiling

### 4. Environment Variables
Vercel da quyidagi environment variables ni sozlang:

#### Database (Majburiy):
```
DATABASE_URL=postgresql://postgres:your_password@your_project.supabase.co:6543/postgres
```

#### Environment (Avtomatik):
```
NODE_ENV=production
```

**Database Setup:**
1. [supabase.com](https://supabase.com) da yangi loyiha yarating
2. SQL Editor da database jadvallarini yarating yoki migration run qiling
3. Settings → Database → Connection string dan URL ni nusxalang
4. Vercel Environment Variables ga qo'shing

### 5. Build Settings
Vercel avtomatik ravishda quyidagi sozlamalarni ishlatadi:
- Build Command: `npm run build`
- Output Directory: `dist`
- Install Command: `npm install`

### 6. Deploy
- "Deploy" tugmasini bosing
- Birinchi deploy 2-3 daqiqa vaqt olishi mumkin

## Post-Deploy

### Domain
- Vercel avtomatik ravishda `your-project.vercel.app` domain beradi
- Custom domain qo'shishingiz mumkin

### Monitoring
- Vercel dashboard da real-time logs ko'rishingiz mumkin
- Function invocations va performance metrics mavjud

### Database Setup
Agar database connection xatosi bo'lsa:
1. Supabase loyihangiz ishga tushganini tekshiring
2. DATABASE_URL to'g'ri formatda ekanligini tekshiring
3. Supabase da IP whitelist sozlamalarini tekshiring (Vercel uchun barcha IP lar ga ruxsat berilishi kerak)

## Troubleshooting

### Build Errors
- Function logs ni Vercel dashboard da tekshiring
- Environment variables to'g'ri o'rnatilganini tekshiring

### Database Connection
- DATABASE_URL format: `postgresql://postgres:password@host:port/database`
- Supabase transaction pooler URL ishlating

### CORS Issues
- API functions avtomatik ravishda CORS headers qo'shadi
- Frontend va backend bir xil domain da ishlaydi

## Deployment Architecture

```
Frontend (React/Vite) → Static Files → Vercel CDN
API Routes → Serverless Functions → Vercel Edge Network
Database → Supabase PostgreSQL
```

Barcha static files (HTML, CSS, JS) global CDN orqali serve qilinadi, API routes esa serverless functions sifatida ishlaydi.