# Railway.app da loyihani deploy qilish bo'yicha qo'llanma

Ushbu loyiha ikkita asosiy qismdan iborat: **Backend** (Node.js) va **Frontend** (React + Vite). Ularni Railway da alohida xizmat (service) sifatida joylashtirish tavsiya etiladi.

## 1. Tayyorgarlik

Loyihani GitHub ga yuklaganingizga ishonch hosil qiling.

## 2. Ma'lumotlar bazasini (Database) yaratish

1. Railway loyihangizda **New** tugmasini bosing.
2. **Database** -> **MySQL** ni tanlang.
3. Baza yaratilgach, uning **Variables** bo'limiga o'ting va ulanish ma'lumotlarini oling (`MYSQLHOST`, `MYSQLUSER`, `MYSQLPASSWORD`, `MYSQLDATABASE`, `MYSQLPORT`).

## 3. Backend ni deploy qilish

1. Railway da **New** -> **GitHub Repo** ni tanlang va ushbu repozitoriyani tanlang.
2. **Settings** bo'limiga o'ting:
   - **Root Directory**: `backend` deb yozing.
   - **Watch Paths**: `/backend/**` (ixtiyoriy, o'zgarishlarni kuzatish uchun).
3. **Variables** bo'limiga o'ting va quyidagi o'zgaruvchilarni qo'shing:
   - `PORT`: `3000` (yoki Railway o'zi bergan port)
   - `DB_HOST`: MySQL hosti (baza ma'lumotlaridan oling)
   - `DB_USER`: MySQL user
   - `DB_PASSWORD`: MySQL paroli
   - `DB_NAME`: MySQL bazasi nomi
   - `JWT_SECRET`: Maxfiy so'z (o'zingiz o'ylab toping)
   - `NODE_ENV`: `production`

4. Deploy jarayoni tugashini kuting. Backend ishlagandan so'ng, **Settings** -> **Networking** bo'limidan **Generate Domain** tugmasini bosib, unga domen (URL) oling (masalan: `backend-production.up.railway.app`).

## 4. Frontend ni deploy qilish

1. Railway da yana **New** -> **GitHub Repo** ni tanlang va xuddi shu repozitoriyani tanlang.
2. **Settings** bo'limiga o'ting:
   - **Root Directory**: `frontend-react` deb yozing.
3. **Variables** bo'limiga o'ting va quyidagi o'zgaruvchini qo'shing:
   - `VITE_API_URL`: Backend URL manzili (masalan: `https://backend-production.up.railway.app`). **Eslatma:** Oxirida `/` belgisi bo'lmasligi kerak.
4. Railway avtomatik ravishda Vite loyihasini aniqlaydi va `npm run build` komandasini ishga tushiradi.
5. Deploy tugagach, **Networking** bo'limidan domen oling.

## 5. Yakuniy tekshirish

Frontend domeniga kiring va tizimga kirish (Login) funksiyasini tekshirib ko'ring. Agar hammasi to'g'ri sozlangan bo'lsa, frontend backend ga so'rov yubora oladi.

## Qo'shimcha eslatmalar

- **Database jadvallari:** Backend birinchi marta ishga tushganda jadvallar avtomatik yaratiladimi yoki yo'qmi tekshiring. Agar `schema.sql` ni qo'lda yurgizish kerak bo'lsa, Railway da MySQL CLI orqali yoki `backend/database/schema.sql` faylini ishlatib jadvallarni yarating.
- **Backend Loglari:** Agar xatolik bo'lsa, Deployments -> View Logs bo'limini tekshiring.
