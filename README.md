# Ishchi-Admin Topshiriqlar Tizimi

Bu loyiha ishchilar va adminlar uchun topshiriqlarni boshqarish tizimidir. React, TypeScript, Express, va shadcn-ui komponentlari yordamida yaratilgan.

## Texnologiyalar

- **Frontend:** React 18, TypeScript, Vite
- **Backend:** Express.js, Node.js
- **Database:** PostgreSQL (Drizzle ORM) yoki In-Memory Storage
- **UI:** shadcn-ui, Tailwind CSS
- **State Management:** TanStack Query (React Query)
- **Routing:** Wouter
- **Forms:** React Hook Form + Zod validation

## Xususiyatlar

### 🏠 Dashboard
- Topshiriqlar statistikasi
- So'nggi topshiriqlar ko'rinishi
- Tizim holati haqida ma'lumot
- Muddati o'tgan topshiriqlar uchun ogohlantirishlar

### 📋 Topshiriqlar Boshqaruvi
- Yangi topshiriq yaratish
- Topshiriqlar ro'yxatini ko'rish va filtrlash
- Topshiriq holatini yangilash (kutilmoqda → jarayonda → tugallangan)
- Muhimlik darajasi bo'yicha kategoriyalash
- Izohlar qo'shish imkoniyati

### 👥 Admin Panel
- Foydalanuvchilarni boshqarish
- Yangi foydalanuvchi qo'shish
- Rol tayinlash (admin/ishchi)
- Foydalanuvchilar statistikasi

### 🚀 Deployment
- Replit deployment configuration
- Environment variables setup
- Performance optimization
- Automated build process

### 🎨 UI/UX
- Zamonaviy va intuitiv interfeys
- Dark/Light mode qo'llab-quvvatlash
- Responsive dizayn
- Real-time yangilanishlar

## Replit Deployment

### 1. Replit-da ishga tushirish

Bu loyiha Replit uchun maxsus moslashtirilgan. Deployment qilish uchun:

1. **Replit-da import qiling:**
   - Replit.com ga kiring
   - "Import from GitHub" tugmasini bosing
   - Repository URL ni kiriting

2. **Environment Variables ni sozlang:**
   - Replit Secrets bo'limiga kiring
   - Quyidagi o'zgaruvchilarni qo'shing:
     ```
     DATABASE_URL=your_database_url (optional)
     NODE_ENV=production
     PORT=5000
     