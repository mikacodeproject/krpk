# Islamic Life Dashboard | لوحة تحكم الحياة الإسلامية

تطبيق ويب شامل لتتبع العبادات والأذكار مع نظام النقاط والتحفيز، مبني بـ Next.js و Tailwind CSS.

## 🌟 المميزات

- **نظام XP والمستويات**: اكسب نقاط عند إتمام العبادات
- **تتبع الصلوات**: متابعة الصلوات الخمس يومياً
- **النوافل**: إضافة وتتبع النوافل المختلفة
- **حفظ القرآن**: تتبع تقدم الحفظ بالآيات والسور
- **رف الكتب الإسلامية**: مكتبة شخصية للكتب الإسلامية
- **الأذكار**: أذكار الصباح والمساء والأذكار العامة
- **100 تذكير**: تذكيرات إسلامية قصيرة ومفيدة
- **الأربعون النووية**: قراءة وتتبع الأحاديث النبوية
- **التصدير والاستيراد**: نسخ احتياطي للبيانات
- **الوضع المظلم/الفاتح**: تبديل سهل بين الأوضاع
- **تصميم متجاوب**: يعمل على جميع الأجهزة
- **دعم RTL**: واجهة عربية كاملة

## 🚀 التشغيل المحلي

### المتطلبات
- Node.js 18+ 
- npm أو yarn أو pnpm

### خطوات التشغيل

1. **فك الضغط عن الملف**
   ```bash
   unzip islamic-life-dashboard.zip
   cd islamic-life-dashboard
   ```

2. **تثبيت المكتبات**
   ```bash
   npm install
   # أو
   yarn install
   # أو
   pnpm install
   ```

3. **تشغيل الخادم المحلي**
   ```bash
   npm run dev
   # أو
   yarn dev
   # أو
   pnpm dev
   ```

4. **فتح التطبيق**
   افتح [http://localhost:3000](http://localhost:3000) في متصفحك

## 🎨 تخصيص الألوان والإعدادات

### تعديل الألوان
يمكنك تعديل الألوان في ملف `tailwind.config.js`:

```javascript
colors: {
  primary: {
    500: '#1F7A3A', // الأخضر الأساسي
    600: '#15582B', // الأخضر الداكن
    // ... باقي التدرجات
  },
  dark: {
    bg: '#0b0f0b',     // خلفية داكنة
    card: '#1a1f1a',   // لون الكروت
    border: '#2a2f2a', // لون الحدود
  }
}
```

### تعديل نقاط XP
يمكنك تعديل نقاط الخبرة في ملف `src/lib/storage.ts`:

```javascript
export const XP_REWARDS: XPRewards = {
  prayer: 20,  // نقاط الصلاة
  nafl: 10,    // نقاط النوافل
  dhikr: 5,    // نقاط الأذكار
  hifz: 15,    // نقاط الحفظ
  book: 8,     // نقاط القراءة
  hadith: 12,  // نقاط الأحاديث
}
```

## 🗄️ ربط قواعد البيانات الخارجية

### Supabase

1. **إنشاء مشروع جديد**
   - اذهب إلى [supabase.com](https://supabase.com)
   - أنشئ حساب جديد أو سجل دخول
   - أنشئ مشروع جديد

2. **الحصول على المفاتيح**
   - اذهب إلى Settings > API
   - انسخ Project URL و anon public key

3. **إعداد المتغيرات**
   ```bash
   cp .env.example .env.local
   ```
   
   أضف في `.env.local`:
   ```
   NEXT_PUBLIC_SUPABASE_URL=your_project_url
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
   DATABASE_TYPE=supabase
   ```

4. **إنشاء الجداول**
   ```sql
   -- في Supabase SQL Editor
   CREATE TABLE user_data (
     id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
     user_id TEXT UNIQUE,
     data JSONB,
     created_at TIMESTAMP DEFAULT NOW(),
     updated_at TIMESTAMP DEFAULT NOW()
   );
   ```

### Firebase

1. **إنشاء مشروع Firebase**
   - اذهب إلى [console.firebase.google.com](https://console.firebase.google.com)
   - أنشئ مشروع جديد
   - فعّل Firestore Database

2. **الحصول على إعدادات التطبيق**
   - اذهب إلى Project Settings
   - أضف تطبيق ويب جديد
   - انسخ إعدادات Firebase

3. **إعداد المتغيرات**
   أضف في `.env.local`:
   ```
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   DATABASE_TYPE=firebase
   ```

## 📤 رفع المشروع على GitHub

### من المتصفح (بدون Git)

1. **إنشاء حساب GitHub**
   - اذهب إلى [github.com](https://github.com)
   - أنشئ حساب جديد أو سجل دخول

2. **إنشاء مستودع جديد**
   - اضغط على "New repository"
   - اكتب اسم المشروع: `islamic-life-dashboard`
   - اختر "Public" أو "Private"
   - اضغط "Create repository"

3. **رفع الملفات**
   - اضغط "uploading an existing file"
   - اسحب جميع ملفات المشروع (ما عدا node_modules)
   - أو اضغط "choose your files" واختر الملفات
   - اكتب رسالة commit: "Initial commit"
   - اضغط "Commit changes"

### باستخدام Git (للمطورين)

```bash
# في مجلد المشروع
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/username/islamic-life-dashboard.git
git push -u origin main
```

## 🌐 النشر على Vercel

### الطريقة السهلة (من GitHub)

1. **إنشاء حساب Vercel**
   - اذهب إلى [vercel.com](https://vercel.com)
   - سجل دخول باستخدام GitHub

2. **ربط المشروع**
   - اضغط "New Project"
   - اختر مستودع `islamic-life-dashboard`
   - اضغط "Import"

3. **إعداد النشر**
   - Framework Preset: Next.js
   - Root Directory: `./` (افتراضي)
   - Build Command: `npm run build` (افتراضي)
   - Output Directory: `.next` (افتراضي)
   - Install Command: `npm install` (افتراضي)

4. **النشر**
   - اضغط "Deploy"
   - انتظر حتى ينتهي النشر
   - احصل على رابط التطبيق

### حل مشكلة "No Next.js version detected"

إذا واجهت هذه المشكلة:

1. **تأكد من وجود package.json في المجلد الرئيسي**
   ```json
   {
     "name": "islamic-life-dashboard",
     "scripts": {
       "dev": "next dev",
       "build": "next build",
       "start": "next start"
     },
     "dependencies": {
       "next": "^15.5.2",
       "react": "^19.1.1",
       "react-dom": "^19.1.1"
     }
   }
   ```

2. **تأكد من وجود next في dependencies**
   - افتح package.json
   - تأكد من وجود `"next": "^15.5.2"` في dependencies

3. **إعادة النشر**
   - في Vercel Dashboard
   - اذهب إلى Deployments
   - اضغط على النقاط الثلاث بجانب آخر deployment
   - اختر "Redeploy"

4. **إعدادات بديلة**
   - في Project Settings
   - Build & Development Settings
   - Framework Preset: Other
   - Build Command: `npm run build`
   - Output Directory: `.next`

## 📱 استخدام التطبيق

### البداية السريعة

1. **إعداد الملف الشخصي**
   - افتح التطبيق
   - ستبدأ بـ 0 نقطة ومستوى 1

2. **تتبع الصلوات**
   - اضغط على كارت "الصلوات"
   - اضغط على الصلاة عند أدائها
   - احصل على 20 نقطة لكل صلاة

3. **إضافة النوافل**
   - اضغط على "+" في كارت النوافل
   - اختر النافلة المناسبة
   - احصل على 10 نقاط لكل نافلة

4. **تتبع الحفظ**
   - اضغط على كارت "الحفظ"
   - أضف عدد الآيات المحفوظة
   - احصل على 15 نقطة لكل آية

5. **قراءة الأذكار**
   - اضغط على "عرض الأذكار"
   - اقرأ الأذكار واضغط على ✓
   - احصل على 5 نقاط لكل ذكر

### النسخ الاحتياطي

- **التصدير**: اضغط "تصدير البيانات" لحفظ نسخة احتياطية
- **الاستيراد**: اضغط "استيراد البيانات" لاستعادة البيانات

## 🔧 التطوير والتخصيص

### إضافة مميزات جديدة

1. **إضافة كارت جديد**
   ```typescript
   // في src/components/NewCard.tsx
   export default function NewCard({ userData, updateUserData, addXP }) {
     // منطق الكارت الجديد
   }
   ```

2. **إضافة بيانات جديدة**
   ```typescript
   // في src/types/index.ts
   export interface UserData {
     // ... البيانات الموجودة
     newFeature: NewFeatureType
   }
   ```

3. **تحديث التخزين**
   ```typescript
   // في src/lib/storage.ts
   export const getDefaultUserData = (): UserData => ({
     // ... البيانات الافتراضية
     newFeature: defaultNewFeatureData,
   })
   ```

### إضافة أذكار جديدة

```typescript
// في src/data/adhkar.ts
export const customAdhkar: Dhikr[] = [
  {
    id: 'custom-1',
    text: 'النص العربي للذكر',
    translation: 'الترجمة أو الشرح',
    count: 10,
    completed: false,
    category: 'general',
  },
]
```

## 📚 مصادر المحتوى الإسلامي

### الأذكار
- **المصدر**: حصن المسلم للشيخ سعيد بن وهف القحطاني
- **المراجعة**: تم مراجعة جميع الأذكار من مصادر معتبرة

### الأحاديث النبوية
- **المصدر**: الأربعون النووية للإمام النووي
- **التخريج**: البخاري ومسلم وغيرهما من كتب الحديث المعتبرة

### التذكيرات الإسلامية
- **المصدر**: القرآن الكريم والسنة النبوية
- **المراجعة**: تم اختيار التذكيرات من مصادر إسلامية موثوقة

## 🤝 المساهمة

نرحب بمساهماتكم لتطوير التطبيق:

1. Fork المشروع
2. أنشئ branch جديد للميزة
3. اكتب الكود مع التعليقات
4. اختبر التغييرات
5. أرسل Pull Request

## 📄 الترخيص

هذا المشروع مفتوح المصدر تحت رخصة MIT. يمكنك استخدامه وتعديله بحرية.

## 🆘 الدعم والمساعدة

إذا واجهت أي مشاكل:

1. **تحقق من الأخطاء الشائعة** في هذا الملف
2. **ابحث في Issues** على GitHub
3. **أنشئ Issue جديد** مع وصف المشكلة
4. **تواصل معنا** عبر البريد الإلكتروني

## 🎯 الخطط المستقبلية

- [ ] إضافة تذكيرات الصلاة
- [ ] تطبيق الجوال (React Native)
- [ ] مشاركة التقدم مع الأصدقاء
- [ ] إحصائيات متقدمة
- [ ] المزيد من الكتب الإسلامية
- [ ] دعم لغات إضافية

---

**بارك الله فيكم وجعل هذا العمل في ميزان حسناتنا جميعاً** 🤲

**Islamic Life Dashboard Team**

