# occupy-one-tool
mkdir web api device db
db/schema.sql
api/worker.js
device/esp32.ino
cd web
npx create-next-app .
npm install @supabase/supabase-js
web/app/page.tsx
web/app/dashboard/page.tsx
web/app/room/[id]/page.tsx
web/lib/supabase.ts
web/.env.local
NEXT_PUBLIC_SUPABASE_URL=your_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_key
git add .
git commit -m "initial occupancy system"
git push origin main
