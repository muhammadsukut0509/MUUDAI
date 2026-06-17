# 🧠 MuudAI — Daylio Clone + AI Coach
### Product Requirements Document (PRD)
### Gemini AI Agent uchun To'liq Texnik Vazifa

> **Stack:** React Native (Android + iOS)  
> **AI:** Gemini API (Google)  
> **UI/UX:** Modern Minimalism — Apple uslubi  
> **Versiya:** 1.0.0  
> **Sana:** 2026

---

## 📋 MUNDARIJA

1. [Loyiha Haqida](#1-loyiha-haqida)
2. [Arxitektura va Texnik Stack](#2-arxitektura-va-texnik-stack)
3. [Ma'lumotlar Bazasi Strukturasi](#3-malumotlar-bazasi-strukturasi)
4. [Ekranlar va Navigation](#4-ekranlar-va-navigation)
5. [Asosiy Funksiyalar — Daylio Logikasi](#5-asosiy-funksiyalar--daylio-logikasi)
6. [AI Funksiyalar — Gemini Integration](#6-ai-funksiyalar--gemini-integration)
7. [UI/UX Design Tizimi](#7-uiux-design-tizimi)
8. [Komponentlar Kutubxonasi](#8-komponentlar-kutubxonasi)
9. [Xavfsizlik va Maxfiylik](#9-xavfsizlik-va-maxfiylik)
10. [Bildirishnomalar Tizimi](#10-bildirishnomalar-tizimi)
11. [Offline va Sinxronizatsiya](#11-offline-va-sinxronizatsiya)
12. [Freemium Model](#12-freemium-model)
13. [Ekran-ekran Spesifikatsiya](#13-ekran-ekran-spesifikatsiya)

---

## 1. LOYIHA HAQIDA

### 1.1 Maqsad
Daylio ilovasining to'liq funksional kloni, lekin:
- **Modern minimalist Apple uslubida** yangi UI/UX
- **Gemini AI** orqali aqlli coaching, tahlil va shaxsiy maslahat
- **React Native** — bir kod bazasi, Android va iOS uchun

### 1.2 Asosiy Konsepsiya
```
Foydalanuvchi kayfiyatini + faoliyatini qayd etadi
        ↓
Gemini AI ma'lumotlarni tahlil qiladi
        ↓
Shaxsiy coaching, maslahat, bashorat beradi
        ↓
Foydalanuvchi hayotini yaxshilaydi
```

### 1.3 Maqsadli Foydalanuvchilar
- 16–45 yoshdagi mobil foydalanuvchilar
- O'z his-tuyg'ulari va odatlarini kuzatmoqchi bo'lganlar
- Mental salomatlikni yaxshilashni xohlaganlar
- Shaxsiy o'sishga intilganlar

### 1.4 Raqobatchilardan Farqi

| Xususiyat | Daylio | MuudAI (Bizning app) |
|---|---|---|
| Kayfiyat kuzatuvi | ✅ | ✅ |
| Faoliyat kuzatuvi | ✅ | ✅ |
| Statistika | ✅ | ✅ |
| AI Coach | ❌ | ✅ |
| AI Chat Therapist | ❌ | ✅ |
| AI Mood Prediction | ❌ | ✅ |
| AI Journal Writer | ❌ | ✅ |
| CBT Exercises | ❌ | ✅ |
| Modern Apple UI | ❌ | ✅ |
| Cross-platform | ❌ | ✅ |

---

## 2. ARXITEKTURA VA TEXNIK STACK

### 2.1 Frontend (React Native)
```
React Native 0.74+
├── Expo SDK 51+ (managed workflow)
├── React Navigation 6 (navigation)
├── Zustand (state management)
├── React Query / TanStack Query (data fetching)
├── React Native Reanimated 3 (animations)
├── React Native Gesture Handler (gestures)
├── React Native MMKV (fast local storage)
├── WatermelonDB (offline-first database)
├── Victory Native / Skia Charts (charts)
├── React Native Bottom Sheet
├── React Native Image Picker
├── React Native Audio Recorder
└── Lottie React Native (micro-animations)
```

### 2.2 Backend (Firebase)
```
Firebase
├── Authentication (Google, Apple, Email)
├── Firestore (cloud sync)
├── Storage (photos, audio)
├── Cloud Functions (AI processing)
└── Cloud Messaging (push notifications)
```

### 2.3 AI Layer (Gemini)
```
Gemini API
├── gemini-1.5-pro (complex analysis)
├── gemini-1.5-flash (real-time chat)
├── Gemini Live API (voice interaction)
└── Gemini Embedding (pattern detection)
```

### 2.4 Loyiha Papka Strukturasi
```
MoodAI/
├── src/
│   ├── screens/           # Barcha ekranlar
│   │   ├── onboarding/
│   │   ├── home/
│   │   ├── entry/
│   │   ├── journal/
│   │   ├── stats/
│   │   ├── habits/
│   │   ├── goals/
│   │   ├── ai/
│   │   └── settings/
│   ├── components/        # Qayta ishlatiladigan komponentlar
│   │   ├── ui/           # Base UI elements
│   │   ├── mood/         # Mood-specific components
│   │   ├── charts/       # Chart components
│   │   └── ai/           # AI components
│   ├── navigation/        # Navigation config
│   ├── store/             # Zustand stores
│   ├── services/          # API services
│   │   ├── gemini/       # Gemini AI service
│   │   ├── firebase/     # Firebase service
│   │   └── notifications/ # Push notifications
│   ├── hooks/             # Custom hooks
│   ├── utils/             # Utility functions
│   ├── constants/         # App constants
│   ├── types/             # TypeScript types
│   └── theme/             # Design tokens
├── assets/
│   ├── icons/
│   ├── animations/
│   └── images/
└── app.json
```

---

## 3. MA'LUMOTLAR BAZASI STRUKTURASI

### 3.1 Local Database (WatermelonDB)

#### `moods` jadvali
```typescript
interface Mood {
  id: string;
  name: string;           // "Ajoyib", "Yaxshi", "Normal", "Yomon", "Dahshatli"
  emoji: string;          // Unicode emoji yoki custom
  color: string;          // Hex color (#FF6B6B)
  level: 1 | 2 | 3 | 4 | 5;  // 5=eng yaxshi, 1=eng yomon
  isDefault: boolean;
  order: number;
  createdAt: Date;
  updatedAt: Date;
}
```

#### `activities` jadvali
```typescript
interface Activity {
  id: string;
  name: string;           // "Sport", "Uyqu", "Ijtimoiy"
  icon: string;           // Icon nomi yoki unicode
  color: string;
  categoryId: string;     // Kategoriyaga bog'liq
  isDefault: boolean;
  order: number;
  createdAt: Date;
  updatedAt: Date;
}
```

#### `activity_categories` jadvali
```typescript
interface ActivityCategory {
  id: string;
  name: string;           // "Sport", "Ijtimoiy", "Uyqu", "Ovqat"
  icon: string;
  color: string;
  order: number;
}
```

#### `entries` jadvali (Asosiy jadval)
```typescript
interface Entry {
  id: string;
  moodId: string;         // Mood ga bog'liq
  moodLevel: number;      // 1-5 (denormalized for quick queries)
  note: string;           // Matn yozuvi
  date: Date;             // Yozuv sanasi
  time: Date;             // Yozuv vaqti
  photos: string[];       // Local photo paths
  audioPath: string | null; // Local audio path
  isSynced: boolean;      // Firebase sync holati
  aiInsight: string | null; // AI tahlili (cached)
  createdAt: Date;
  updatedAt: Date;
}
```

#### `entry_activities` jadvali (Ko'p-ko'p bog'liqlik)
```typescript
interface EntryActivity {
  id: string;
  entryId: string;
  activityId: string;
}
```

#### `habits` jadvali
```typescript
interface Habit {
  id: string;
  name: string;
  icon: string;
  color: string;
  frequency: 'daily' | 'weekly' | 'monthly';
  targetCount: number;    // Necha marta bajarish kerak
  reminderTime: Date | null;
  isActive: boolean;
  createdAt: Date;
}
```

#### `habit_logs` jadvali
```typescript
interface HabitLog {
  id: string;
  habitId: string;
  date: Date;
  isCompleted: boolean;
  completedAt: Date | null;
  note: string | null;
}
```

#### `goals` jadvali
```typescript
interface Goal {
  id: string;
  title: string;
  description: string;
  icon: string;
  color: string;
  type: 'daily' | 'weekly' | 'monthly';
  targetValue: number;
  currentValue: number;
  unit: string;           // "marta", "daqiqa", "km"
  deadline: Date | null;
  isCompleted: boolean;
  isActive: boolean;
  linkedActivityIds: string[];
  createdAt: Date;
}
```

#### `ai_conversations` jadvali
```typescript
interface AIConversation {
  id: string;
  type: 'coach' | 'therapist' | 'journal_helper';
  messages: AIMessage[];
  context: string;        // Compressed context for Gemini
  createdAt: Date;
  updatedAt: Date;
}

interface AIMessage {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  metadata?: {
    moodData?: any;
    suggestions?: string[];
    exercises?: CBTExercise[];
  };
}
```

#### `achievements` jadvali
```typescript
interface Achievement {
  id: string;
  type: string;           // 'streak_7', 'entries_100', 'mood_improved'
  title: string;
  description: string;
  icon: string;
  unlockedAt: Date | null;
  isUnlocked: boolean;
}
```

#### `settings` jadvali
```typescript
interface Settings {
  // Appearance
  theme: 'light' | 'dark' | 'system';
  accentColor: string;
  fontScale: 'small' | 'medium' | 'large';
  
  // Reminders
  dailyReminderEnabled: boolean;
  dailyReminderTime: Date;
  multipleRemindersEnabled: boolean;
  reminderTimes: Date[];
  
  // Privacy
  pinEnabled: boolean;
  pinCode: string | null;
  biometricEnabled: boolean;
  
  // AI
  aiCoachEnabled: boolean;
  aiLanguage: 'uz' | 'ru' | 'en';
  aiPersonality: 'motivating' | 'calm' | 'analytical';
  
  // Sync
  cloudSyncEnabled: boolean;
  autoBackupEnabled: boolean;
  
  // Premium
  isPremium: boolean;
  premiumExpiresAt: Date | null;
}
```

---

## 4. EKRANLAR VA NAVIGATION

### 4.1 Navigation Strukturasi
```
App
├── AuthStack (foydalanuvchi kirmaganda)
│   ├── SplashScreen
│   ├── OnboardingScreen (1-2-3-4 sahifali)
│   ├── LoginScreen
│   └── RegisterScreen
│
└── MainStack (foydalanuvchi kirganidan keyin)
    ├── BottomTabNavigator
    │   ├── HomeTab → HomeScreen
    │   ├── JournalTab → JournalScreen
    │   ├── AddEntryTab → AddEntryModal (special center button)
    │   ├── StatsTab → StatsScreen
    │   └── ProfileTab → ProfileScreen
    │
    ├── Modals (Bottom Sheet yoki Full Screen)
    │   ├── AddEntryModal
    │   ├── EditEntryModal
    │   ├── EntryDetailModal
    │   ├── MoodSelectorModal
    │   ├── ActivitySelectorModal
    │   └── AIInsightModal
    │
    └── Stack Screens (push navigation)
        ├── HabitsScreen
        ├── HabitDetailScreen
        ├── GoalsScreen
        ├── GoalDetailScreen
        ├── AICoachScreen
        ├── AITherapistScreen
        ├── AIJournalScreen
        ├── StatDetailScreen
        ├── YearInPixelsScreen
        ├── AchievementsScreen
        ├── SettingsScreen
        ├── MoodCustomizeScreen
        ├── ActivityCustomizeScreen
        ├── ThemeScreen
        ├── ReminderScreen
        ├── BackupScreen
        ├── PremiumScreen
        └── AboutScreen
```

### 4.2 Barcha Ekranlar Ro'yxati (28 ta ekran)

| # | Ekran nomi | Stack | Tavsif |
|---|---|---|---|
| 1 | SplashScreen | Auth | Ilova yuklanish ekrani |
| 2 | OnboardingScreen | Auth | 4 sahifali kirish yo'riqnomasi |
| 3 | LoginScreen | Auth | Kirish ekrani |
| 4 | RegisterScreen | Auth | Ro'yxatdan o'tish |
| 5 | HomeScreen | Main/Tab | Asosiy ekran — bugungi holat |
| 6 | JournalScreen | Main/Tab | Barcha yozuvlar ro'yxati |
| 7 | AddEntryScreen | Modal | Yangi kayfiyat qo'shish |
| 8 | EntryDetailScreen | Stack | Yozuv tafsilotlari |
| 9 | StatsScreen | Main/Tab | Statistika bosh ekrani |
| 10 | ProfileScreen | Main/Tab | Profil va sozlamalar |
| 11 | HabitsScreen | Stack | Odatlar ro'yxati |
| 12 | HabitDetailScreen | Stack | Odat tafsilotlari |
| 13 | GoalsScreen | Stack | Maqsadlar ro'yxati |
| 14 | GoalDetailScreen | Stack | Maqsad tafsilotlari |
| 15 | AICoachScreen | Stack | AI Coach chat |
| 16 | AITherapistScreen | Stack | AI Terapevt chat |
| 17 | AIJournalScreen | Stack | AI Journal yordamchisi |
| 18 | AIMoodPredictorScreen | Stack | Kayfiyat bashorati |
| 19 | YearInPixelsScreen | Stack | Yil piksel ko'rinishi |
| 20 | MoodStatsDetailScreen | Stack | Kayfiyat statistika tafsiloti |
| 21 | ActivityStatsScreen | Stack | Faoliyat statistikasi |
| 22 | AchievementsScreen | Stack | Yutuqlar ekrani |
| 23 | SettingsScreen | Stack | Sozlamalar |
| 24 | MoodCustomizeScreen | Stack | Kayfiyatlarni sozlash |
| 25 | ActivityCustomizeScreen | Stack | Faoliyatlarni sozlash |
| 26 | ThemeScreen | Stack | Mavzu va rang |
| 27 | ReminderScreen | Stack | Eslatmalar |
| 28 | PremiumScreen | Stack | Premium xarid qilish |

---

## 5. ASOSIY FUNKSIYALAR — DAYLIO LOGIKASI

### 5.1 Kayfiyat Tizimi

#### Default 5 ta kayfiyat:
```
5 — 😄 Ajoyib    → #4CAF50 (yashil)
4 — 🙂 Yaxshi    → #8BC34A (och yashil)
3 — 😐 Normal    → #FFC107 (sariq)
2 — 😔 Yomon     → #FF9800 (to'q sariq)
1 — 😢 Dahshatli → #F44336 (qizil)
```

#### Kayfiyat yaratish qoidalari:
- Foydalanuvchi kayfiyat nomini o'zgartirishi mumkin
- Emoji o'zgartirish mumkin (emoji picker)
- Rang o'zgartirish mumkin (color picker)
- Yangi kayfiyat qo'shish mumkin (Premium: cheksiz, Free: 5 ta)
- Tartibini drag-and-drop bilan o'zgartirish
- Kayfiyatni o'chirish (lekin u bog'liq yozuvlar o'chmasin)

### 5.2 Faoliyat Tizimi

#### Default kategoriyalar va faoliyatlar:
```
🏃 Sport
  ├── Yugurish
  ├── Sport zali
  ├── Yoga
  ├── Velosiped
  └── Suzish

😴 Uyqu
  ├── Yaxshi uyqulagan
  ├── Kam uyqulagan
  └── Kunduzi uxladim

🍎 Ovqat
  ├── Sog'lom ovqat
  ├── Fast food
  └── Ovqatlanmadim

👥 Ijtimoiy
  ├── Do'stlar bilan
  ├── Oila bilan
  ├── Yolg'iz
  └── Yangi odam uchradim

💼 Ish
  ├── Unumdor kechdi
  ├── Unumsiz kechdi
  ├── Meeting
  └── Kreativ ish

🎮 Dam olish
  ├── Film/Serial
  ├── O'yin
  ├── Kitob
  ├── Musiqa
  └── Sayohat

🧘 O'z-o'ziga g'amxo'rlik
  ├── Meditatsiya
  ├── Dush
  ├── Tabiat
  └── Jurnalda yozish
```

#### Faoliyat yaratish qoidalari:
- Icon kutubxonasidan (500+ icon) tanlash
- Rang tanlash
- Kategoriyaga qo'shish
- Drag-and-drop tartib
- Guruh (group) yaratish mumkin
- Premium: cheksiz faoliyat, Free: 8 ta

### 5.3 Yozuv Qo'shish Logikasi (Entry Flow)

```
1. Foydalanuvchi "+" tugmasini bosadi
2. Kayfiyat tanlash sahifasi ochiladi
3. Kayfiyatni tanlaydi (swipe yoki tap)
4. Faoliyatlar sahifasi ochiladi
5. Bir yoki bir nechta faoliyat tanlaydi
6. Ixtiyoriy:
   ├── Matn yozadi
   ├── Rasm qo'shadi (max 3 ta)
   └── Audio yozadi
7. Sana/vaqtni tekshiradi (o'zgartirish mumkin)
8. "Saqlash" bosiladi
9. AI avtomatik ravishda insight generate qiladi (background)
10. Animatsiya bilan asosiy ekranga qaytadi
```

#### Bir kunda bir nechta yozuv:
- Kun ichida istalgancha yozuv qo'shish mumkin
- Vaqt bo'yicha tartiblash
- "Ertalab", "Tushdan keyin", "Kechqurun" belgilari

### 5.4 Journal (Ro'yxat) Ko'rinishi

#### Filtrlash imkoniyatlari:
- Sana bo'yicha (kalendar picker)
- Kayfiyat bo'yicha (mood filter chips)
- Faoliyat bo'yicha
- Matn qidirish (full-text search)

#### Guruh ko'rinishlari:
- Kunlik guruh (default)
- Haftalik guruh
- Oylik guruh

#### Har bir yozuv kartochkasida:
- Kayfiyat emoji + rangli chiziq
- Sana va vaqt
- Faoliyat iconlari (max 4 ta, qolganlar "+N")
- Matn preview (2 qator)
- Rasm thumbnail (agar bo'lsa)

### 5.5 Statistika Tizimi

#### 5.5.1 Asosiy statistikalar:
```
Haftalik:
├── Kayfiyat grafigi (line chart)
├── O'rtacha kayfiyat ball
├── Jami yozuvlar soni
└── Eng ko'p ishlatiladigan faoliyatlar

Oylik:
├── Kayfiyat trend grafigi
├── Kayfiyat taqsimoti (pie/donut)
├── Faoliyat heat map
├── Best/Worst kunlar
└── Streak (ketma-ketlik)

Yillik:
├── Year in Pixels (mood calendar)
├── Oylik o'rtacha kayfiyat
├── Eng yaxshi/yomon oylar
└── Jami yozuvlar
```

#### 5.5.2 Faoliyat korrelyatsiyasi:
```
Har bir faoliyat uchun:
├── O'rtacha kayfiyat (bu faoliyat bajarilganda)
├── Bajarilish chastotasi
├── Trend (oshyapti/kamayapti)
└── Kayfiyatga ta'siri (+ yoki -)
```

#### 5.5.3 Mood Stability Score:
- Kayfiyat o'zgaruvchanligi hisobi
- Barqaror / O'zgaruvchan / Beqaror

### 5.6 Odatlar (Habits) Tizimi

#### Odat yaratish:
```typescript
{
  name: "Har kuni yugurish",
  icon: "🏃",
  color: "#4CAF50",
  frequency: "daily",
  targetCount: 1,           // Kuniga 1 marta
  reminderTime: "07:00",
  linkedActivity: "yugurish_id"
}
```

#### Odat kuzatuvi:
- Streak counter (ketma-ket bajarish)
- Completion rate (%)
- Calendar heatmap
- Mood correlation (odat bajarilgandagi kayfiyat)

### 5.7 Maqsadlar (Goals) Tizimi

#### Maqsad turlari:
```
Kunlik: "Har kuni 8000 qadam"
Haftalik: "Haftada 3 marta sport"
Oylik: "Oyda 5 ta yangi kitob o'qi"
```

#### Maqsad kuzatuvi:
- Progress bar
- Milestone celebrations
- AI-based suggestions (maqsad uchun)
- Streak system

### 5.8 Streak va Yutuqlar (Achievements) Tizimi

#### Streak turlari:
```
📅 Kundalik streak: Ketma-ket yozuv yozilgan kunlar
🏃 Odat streak: Odatni ketma-ket bajarish
😊 Mood streak: Ketma-ket "Yaxshi" yoki undan yuqori kayfiyat
```

#### Yutuqlar ro'yxati:
```
🌱 Boshliq        — 1 ta yozuv
🔥 Haftalik       — 7 kun streak
💎 Oylik          — 30 kun streak  
🏆 Professional   — 100 ta yozuv
🌟 Yilduz         — 365 kun streak
🧘 Balansli       — 30 kun 3+ kayfiyat
📊 Tahlilchi      — Statistikani 10 marta ko'rdi
🤖 AI Do'sti      — AI Coach bilan 10 ta suhbat
```

---

## 6. AI FUNKSIYALAR — GEMINI INTEGRATION

### 6.1 Gemini Service Arxitekturasi

```typescript
// src/services/gemini/GeminiService.ts

class GeminiService {
  private model: GenerativeModel;
  private flashModel: GenerativeModel;
  
  // Foydalanuvchi kontekstini tayyorlash
  private buildUserContext(userId: string): Promise<string>
  
  // AI Coach
  async startCoachSession(userContext: UserContext): Promise<ChatSession>
  async sendCoachMessage(message: string, session: ChatSession): Promise<AIResponse>
  
  // AI Therapist
  async startTherapistSession(userContext: UserContext): Promise<ChatSession>
  async sendTherapistMessage(message: string, session: ChatSession): Promise<TherapistResponse>
  
  // Mood Analysis
  async analyzeMoodEntry(entry: Entry, history: Entry[]): Promise<MoodInsight>
  async generateWeeklyReport(entries: Entry[]): Promise<WeeklyReport>
  async generateMonthlyInsight(entries: Entry[]): Promise<MonthlyInsight>
  
  // Mood Prediction
  async predictTomorrowMood(history: Entry[], todayActivities: string[]): Promise<MoodPrediction>
  
  // Journal Helper
  async generateJournalFromMood(mood: Mood, activities: Activity[], voice?: string): Promise<string>
  async improveJournalNote(draft: string, mood: Mood): Promise<string>
  
  // CBT Exercises
  async suggestCBTExercise(currentMood: Mood, recentEntries: Entry[]): Promise<CBTExercise>
  
  // Pattern Detection
  async detectPatterns(entries: Entry[]): Promise<Pattern[]>
  async findMoodTriggers(entries: Entry[]): Promise<Trigger[]>
}
```

### 6.2 AI Coach — To'liq Spesifikatsiya

#### Maqsad:
Foydalanuvchining kayfiyati va faoliyatlarini tahlil qilib, shaxsiy motivatsion maslahat va kundalik vazifalar beruvchi AI suhbatdosh.

#### Ishlash logikasi:
```
1. Foydalanuvchi AI Coach ga kiradi
2. Gemini so'nggi 30 kunlik ma'lumotlarni tahlil qiladi
3. Kirish xabari generatsiya qilinadi:
   "Salom! So'nggi hafta ma'lumotlaringizga ko'ra, 
    sport qilgan kunlaringizda kayfiyatingiz 40% yaxshiroq. 
    Bugun sport qilish rejangiz bormi?"
4. Foydalanuvchi javob beradi
5. Suhbat davom etadi
6. Har suhbat oxirida:
   ├── Bugungi vazifa (Action Item)
   ├── Motivatsion ibora
   └── Kuzatish maslahat
```

#### AI Coach Prompt Template:
```
TIZIM ROLI:
Sen MoodAI ilovasining AI Coach'isisan. 
Sening ismingiz [Ism — foydalanuvchi tanlaydi].
Sening vazifang: foydalanuvchi ma'lumotlarini tahlil qilib, 
shaxsiy, issiq, lekin professional maslahat berish.

FOYDALANUVCHI MA'LUMOTLARI:
- Ism: {userName}
- So'nggi 30 kun o'rtacha kayfiyati: {avgMood}/5
- Eng ko'p faoliyati: {topActivities}
- Eng past kayfiyat sabablari: {lowMoodTriggers}
- Streak: {currentStreak} kun
- Maqsadlar: {activeGoals}

QOIDALAR:
1. Har doim english va interfeys tili qanday bo'lsa gaplash
2. Iliq, do'stona lekin professional bo'l
3. Aniq ma'lumotlarga asoslanib gapir
4. Har suhbatda 1 ta amaliy vazifa ber
5. Haddan tashqari rasmiy bo'lma
6. Foydalanuvchini yuqori ko'tar
7. Psixologik maslahat emas, coaching ber
8. Keskin o'zgarishlarni sezсang therapist ga yo'lla

JAVOB FORMATI:
{
  "message": "Asosiy xabar",
  "actionItem": "Bugungi vazifa",
  "moodTip": "Kayfiyat maslahat",
  "followUpQuestion": "Keyingi savol"
}
```

#### AI Shaxsiyat turlari:
```
🔥 Motivatsion Coach — Energetik, rag'batlantiruvchi
🌊 Sakin Coach — Tinch, aqliy, meditative
📊 Tahlilchi Coach — Ma'lumotga asoslangan, aniq, statistik
```

### 6.3 AI Terapevt — CBT Uslubida

#### Maqsad:
CBT (Cognitive Behavioral Therapy) texnikalaridan foydalanib, foydalanuvchiga his-tuyg'ularini tushunishga yordam berish.

#### CBT Texnikalari (Gemini bajaradi):
```
1. Thought Record (Fikr Qaydnomasi)
   "Nima yuz berdi? → Qanday his qildingiz? → 
    Qanday fikr keldi? → Alternativ fikr nima bo'lishi mumkin?"

2. Behavioral Activation (Faollik Aktivatsiya)
   Yaxshi kayfiyat keltiruvchi faoliyatlarni rejalashtirish

3. Grounding Technique (5-4-3-2-1)
   5 narsa ko'r → 4 narsa his qil → 3 narsa eshit → ...

4. Gratitude Journal (Minnatdorlik Jurnali)
   "Bugun 3 ta yaxshi narsa nima bo'ldi?"

5. Progressive Muscle Relaxation
   Bosqichma-bosqich mushaklarni bo'shashtirish yo'riqnomasi

6. Cognitive Restructuring
   Salbiy fikrlarni ijobiyga o'zgartirish
```

#### Terapevt Prompt Template:
```
TIZIM ROLI:
Sen CBT uslubida ishlaydigan, hamdard va professional 
virtual yordamchisan. Sen psixiatr emas — foydalanuvchiga 
o'z his-tuyg'ularini anglashga va boshqarishga yordam berasan.

MUHIM:
- Hech qachon tibbiy tashxis qo'yma
- Jiddiy holatda mutaxassisga yo'lla
- Suitsidal fikrlar bo'lsa: darhol yordam resurslari taqdim et
- Faqat tekshirilgan CBT texnikalarini qo'lla

FOYDALANUVCHI HOLATI:
- Hozirgi kayfiyat: {currentMood}
- So'nggi 7 kun trend: {moodTrend}
- Suhbat tarixi: {conversationHistory}

JAVOB FORMATI:
{
  "message": "Empatik javob",
  "exercise": {
    "name": "Mashq nomi",
    "instructions": ["Qadam 1", "Qadam 2"],
    "duration": "5 daqiqa"
  },
  "affirmation": "Ijobiy tasdiqlash",
  "nextStep": "Keyingi qadam"
}
```

### 6.4 AI Mood Predictor

#### Ishlash logikasi:
```
INPUT:
├── So'nggi 90 kunlik ma'lumotlar
├── Bugungi kun (dushanba/payshanba/...)
├── Ob-havo (ixtiyoriy, API orqali)
├── Rejalashtirilgan faoliyatlar
└── Streak holati

PROCESSING (Gemini gemini-1.5-pro):
├── Vaqt seriyasi tahlili
├── Faoliyat-kayfiyat korrelyatsiyasi
├── Hafta kuni pattern
└── Mavsumiy pattern

OUTPUT:
{
  "predictedMood": 4.2,
  "confidence": 78,
  "reason": "Dushanba kunlari sport qilasiz va 
             kayfiyatingiz odatda 4+ bo'ladi",
  "suggestions": [
    "Bugun sport qilishni rejalashtiring",
    "Do'stlar bilan uchrashing"
  ],
  "warningFactors": ["Kam uxlaganingiz sezildi"]
}
```

### 6.5 AI Journal Writer

#### Funksiya 1: Ovozdan Journal
```
1. Foydalanuvchi microphone ga gapiradi
2. Gemini Live API ovozni text ga o'giradi
3. Matn emotional tahlil qilinadi
4. Kayfiyat avtomatik aniqlanadi
5. Strukturlangan journal yozuvi yaratiladi
6. Foydalanuvchi tahrirlash imkoniga ega
```

#### Funksiya 2: Kayfiyatdan Journal
```
INPUT: Kayfiyat (😢 Yomon) + Faoliyatlar (ish, stress)

GEMINI OUTPUT:
"Bugun og'ir kechdi. Ish yuklami sezildi va 
 energiya past bo'ldi. Lekin bu o'tkinchi — 
 ertaga yangi imkoniyat..."

Foydalanuvchi: O'zgartiradi yoki qabul qiladi
```

#### Funksiya 3: Journal Yaxshilashtirish
```
INPUT: "Bugun yomon kechdi. Ish ko'p edi."
OUTPUT: "Bugun haqiqatan ham charchagan kun bo'ldi. 
         Ish yuklamasi og'ir edi va o'zimni to'liq 
         sarflangandek his qildim. Kechqurun dam 
         olish muhim ekanligini angladim..."
```

### 6.6 Haftalik AI Report

```
Har dushanba kuni avtomatik generate:

📊 HAFTALIK HISOBOT (16-22 iyun)

😊 O'rtacha kayfiyatingiz: 3.8/5 (+0.3 o'tgan haftaga nisbatan)

🏆 Eng yaxshi kun: Juma — Sport + Do'stlar
📉 Eng qiyin kun: Chorshanba — Kam uyqu

🔍 Tahlil:
Sport qilgan 3 kuningizda kayfiyatingiz 42% yuqori bo'ldi.
Ijtimoiy faoliyat kayfiyatingizga eng ko'p ijobiy ta'sir ko'rsatdi.

💡 Keyingi hafta uchun maslahat:
1. Sport kunlarini oshiring (4 ga)
2. Chorshanba kechalari erta yoting
3. Ijtimoiy uchrashuvlarni saqlab qoling

🎯 Maqsad holati: 2/3 maqsad bajarildi
```

### 6.7 Pattern Detection

```typescript
// Gemini tomonidan aniqlanadiganlar:

interface Pattern {
  type: 'positive' | 'negative' | 'neutral';
  description: string;
  frequency: number;
  confidence: number;
  example: string;
}

// Misol patternlar:
[
  {
    type: 'positive',
    description: 'Sport kunlari kayfiyatingiz yaxshilanadi',
    frequency: 85, // 85% hollarda
    confidence: 92,
    example: 'O\'tgan 30 kunda sport qilgan 12 kuningizning 10 tasida kayfiyatingiz 4+ bo\'ldi'
  },
  {
    type: 'negative', 
    description: 'Kam uyqudan keyin kayfiyat pastlaydi',
    frequency: 78,
    confidence: 88,
    example: '6 soatdan kam uxlaganingizdan keyin o\'rtacha kayfiyat 2.3 bo\'ldi'
  }
]
```

---

## 7. UI/UX DESIGN TIZIMI

### 7.1 Design Falsafasi

**Apple Minimalizm Tamoyillari:**huashu-design.skills  ios 27
```
1. NAFOSATLI SODDALIK
   - Har bir element o'z o'rnida
   - Ortiqcha element yo'q
   - Oq bo'shliq — dizayn elementi

2. MAZMUNLI HARAKAT
   - Har animatsiya maqsadga ega
   - Spring physics (tabiiy silkinish)
   - 60-120fps barcha animatsiyalar  #  (Zero Lag) #. Biz UI/UX MacBook uslubida silliq bo'lishini xohlaymiz. Shuning uchun Framer Motion'da faqat GPU (videokarta) da ishlaydigan transform va opacity ni animatsiya qilamiz. Ilova har qanday eski Android'da ham suvdek silliq ishlashi shart.

3. HIERARHIYA
   - Tipografiya orqali tartib
   - Rang orqali e'tibor
   - Masofa orqali guruh

4. SEZGIR DIZAYN
   - Haptic feedback
   - Immediate visual response
   - Error states aniq ko'rsatiladi
```

### 7.2 Rang Tizimi (Design Tokens)

```typescript
// src/theme/colors.ts

const colors = {
  // Primary
  primary: '#007AFF',        // Apple Blue
  primaryLight: '#4DA3FF',
  primaryDark: '#0051D5',
  
  // Semantic Colors
  success: '#34C759',        // Apple Green
  warning: '#FF9F0A',        // Apple Orange  
  error: '#FF3B30',          // Apple Red
  info: '#5AC8FA',           // Apple Light Blue
  
  // Mood Colors
  mood: {
    rad: '#4CAF50',
    good: '#8BC34A',
    neutral: '#FFC107',
    bad: '#FF9800',
    awful: '#F44336',
  },
  
  // Neutral (Light Mode)
  light: {
    background: '#F2F2F7',   // Apple iOS 27 Background
    surface: '#FFFFFF',
    surfaceSecondary: '#F2F2F7',
    border: '#E5E5EA',
    separator: '#C6C6C8',
    
    text: {
      primary: '#000000',
      secondary: '#3C3C43CC', // 80% opacity
      tertiary: '#3C3C4399',  // 60% opacity
      placeholder: '#3C3C4360', // 38% opacity
      inverse: '#FFFFFF',
    },
  },
  
  // Neutral (Dark Mode)
  dark: {
    background: '#000000',
    surface: '#1C1C1E',
    surfaceSecondary: '#2C2C2E',
    border: '#38383A',
    separator: '#38383A',
    
    text: {
      primary: '#FFFFFF',
      secondary: '#EBEBF599',
      tertiary: '#EBEBF561',
      placeholder: '#EBEBF53D',
      inverse: '#000000',
    },
  },
};
```

### 7.3 Tipografiya

```typescript
// src/theme/typography.ts
// San Francisco (iOS) / Roboto (Android) — System fonts

const typography = {
  // Display
  largeTitle: { fontSize: 34, fontWeight: '700', letterSpacing: 0.37 },
  title1:     { fontSize: 28, fontWeight: '700', letterSpacing: 0.36 },
  title2:     { fontSize: 22, fontWeight: '700', letterSpacing: 0.35 },
  title3:     { fontSize: 20, fontWeight: '600', letterSpacing: 0.38 },
  
  // Body
  headline:   { fontSize: 17, fontWeight: '600', letterSpacing: -0.41 },
  body:       { fontSize: 17, fontWeight: '400', letterSpacing: -0.41 },
  callout:    { fontSize: 16, fontWeight: '400', letterSpacing: -0.32 },
  subheadline:{ fontSize: 15, fontWeight: '400', letterSpacing: -0.24 },
  footnote:   { fontSize: 13, fontWeight: '400', letterSpacing: -0.08 },
  
  // Small
  caption1:   { fontSize: 12, fontWeight: '400', letterSpacing: 0 },
  caption2:   { fontSize: 11, fontWeight: '400', letterSpacing: 0.07 },
};
```

### 7.4 Spacing Tizimi

```typescript
// src/theme/spacing.ts
// 4px grid system

const spacing = {
  xs:  4,   // 4px
  sm:  8,   // 8px
  md:  12,  // 12px
  lg:  16,  // 16px
  xl:  20,  // 20px
  '2xl': 24, // 24px
  '3xl': 32, // 32px
  '4xl': 40, // 40px
  '5xl': 48, // 48px
  '6xl': 64, // 64px
};

const borderRadius = {
  sm:   8,
  md:   12,
  lg:   16,
  xl:   20,
  full: 9999,
};
```

### 7.5 Animatsiya Tizimi

```typescript
// src/theme/animations.ts

const animations = {
  // Spring configs (Reanimated)
  spring: {
    gentle:   { damping: 20, stiffness: 200 },
    bouncy:   { damping: 15, stiffness: 300 },
    stiff:    { damping: 25, stiffness: 400 },
  },
  
  // Duration
  duration: {
    fast:   150,
    normal: 250,
    slow:   400,
  },
  
  // Easing
  easing: {
    default:   'ease-in-out',
    enter:     'ease-out',
    exit:      'ease-in',
    spring:    'spring',
  },
};
```

### 7.6 Micro-interactions

```
✅ Kayfiyat tanlash: Scale + haptic (medium)
✅ Faoliyat tanlash: Bounce animation + haptic (light)
✅ Saqlash: Checkmark animation + haptic (success)
✅ O'chirish: Shake + haptic (error)
✅ Achievement unlock: Lottie confetti + haptic (heavy)
✅ Streak yangilanish: Flame animation
✅ Pull to refresh: Custom rubber band
✅ Swipe delete: Red reveal + haptic
✅ Long press: Scale down 0.95
```

### 7.7 Bottom Tab Bar

```
[  Bosh  ] [  Jurnal  ] [  ➕  ] [  Statistika  ] [  Profil  ]
  🏠           📖         (big)       📊              👤

Markaziy + tugmasi:
- Floating, doira shaklida
- Primary color (gradient)
- Shadow va elevation
- Bosganda: AddEntry bottom sheet chiqadi
```

---

## 8. KOMPONENTLAR KUTUBXONASI

### 8.1 Base UI Components

```typescript
// MoodSelector — kayfiyat tanlash komponent
<MoodSelector
  moods={userMoods}
  selected={selectedMood}
  onSelect={(mood) => setSelectedMood(mood)}
  size="large" // 'small' | 'medium' | 'large'
  variant="grid" // 'row' | 'grid'
/>

// ActivityGrid — faoliyat tanlash
<ActivityGrid
  activities={userActivities}
  selected={selectedActivities}
  onToggle={(activity) => toggleActivity(activity)}
  columns={4}
/>

// MoodChart — kayfiyat grafigi
<MoodChart
  data={moodHistory}
  period="week" // 'week' | 'month' | 'year'
  variant="line" // 'line' | 'bar' | 'area'
  showAverage
/>

// EntryCard — yozuv kartochkasi
<EntryCard
  entry={entry}
  onPress={() => openDetail(entry)}
  onLongPress={() => showOptions(entry)}
  variant="full" // 'compact' | 'full'
/>

// HabitCard — odat kartochkasi
<HabitCard
  habit={habit}
  isCompleted={isCompleted}
  onToggle={() => toggleHabit(habit.id)}
  streak={streak}
/>

// AIMessageBubble — AI chat pufagi
<AIMessageBubble
  message={message}
  isAI={message.role === 'assistant'}
  showAvatar
  isLoading={isGenerating}
/>

// YearInPixels — yil piksel ekrani
<YearInPixels
  year={2026}
  entries={allEntries}
  moodColors={moodColors}
  onDayPress={(date) => openDay(date)}
/>
```

### 8.2 Chart Components

```typescript
// MoodLineChart — kayfiyat chiziq grafigi
// MoodBarChart — kayfiyat ustun grafigi
// MoodDonutChart — taqsimot grafigi
// ActivityHeatmap — faoliyat issiqlik xaritasi
// HabitProgressRing — odat progress doira
// GoalProgressBar — maqsad progress qatori
// MoodCalendar — oylik kalendar (rang bilan)
// CorrelationChart — korrelyatsiya grafigi
```

---

## 9. XAVFSIZLIK VA MAXFIYLIK

### 9.1 Mahalliy Xavfsizlik

```
PIN Lock:
├── 4 yoki 6 raqamli PIN
├── 3 marta xato → 30 soniya blok
├── 10 marta xato → ma'lumotlar o'chishi (ixtiyoriy)
└── PIN o'zgartirish parolni talab qiladi

Biometrik:
├── Fingerprint (Android: BiometricPrompt)
├── Face ID (iOS: LocalAuthentication)
└── Fallback: PIN

App Lock sozlamalari:
├── Darhol (app background ga o'tsa)
├── 1 daqiqadan keyin
├── 5 daqiqadan keyin
└── O'chirilgan
```

### 9.2 Ma'lumot Xavfsizligi

```
Local Storage:
├── WatermelonDB (SQLite) — shifrlanmagan
├── MMKV — shifrlanmagan (settings)
└── Sensitive data: Keychain/Keystore

Cloud Sync:
├── Firebase Firestore
├── Har foydalanuvchi o'z ma'lumotlariga ega (UID based rules)
├── Transfer: HTTPS/TLS
└── At rest: Firebase encryption

AI Data:
├── Gemini API ga yuborilgan ma'lumotlar anonymized
├── Gemini tarixi saqlanmaydi (no data retention)
├── Local context cache only
└── Opt-out imkoniyati
```

### 9.3 Firebase Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null 
                         && request.auth.uid == userId;
    }
  }
}
```

---

## 10. BILDIRISHNOMALAR TIZIMI

### 10.1 Bildirishnoma Turlari

```
1. Kundalik Eslatma
   "Bugungi kayfiyatingizni yozdingizmi? 🌟"
   Vaqt: Foydalanuvchi tanlagan vaqt (default: 21:00)

2. Streak Xavfi
   "Streak'ingiz 7 kun! Bugun ham yozing 🔥" #duolingo yoki boshqa
   Trigger: Streak + 2 soat qoldi va yozilmagan #agressiv FOMO

3. AI Coach Kundalik
   "Sizning bugungi maslahatcha... #apple siri yoki apple iconlar"
   Vaqt: Ertalab 08:00

4. Haftalik Hisobot
   "Haftalik hisobotingiz tayyor! 📊"
   Trigger: Har dushanba 10:00

5. Maqsad Eslatmasi
   "Bugungi maqsadingiz: Yugurish 🏃" # ideal odamga hos
   Trigger: Maqsad vaqtida

6. Achievement Unlock
   "Yangi yutuq! 🏆 30 kun streak"
   Trigger: Darhol

7. AI Insight
   "Ilginç pattern aniqladim! Ko'rish uchun bosing 💡"
   Trigger: Pattern aniqlanganda
```

### 10.2 Bildirishnoma Sozlamalari

```
Foydalanuvchi boshqaradi:
├── Har bir tur uchun on/off
├── Quiet hours (masalan: 23:00 - 07:00)
├── Bildirishnoma tili
└── Rang/ikonka (Android) (apple)
```

---

## 11. OFFLINE VA SINXRONIZATSIYA

### 11.1 Offline-First Arxitektura

```
Barcha ma'lumotlar avval LOCAL ga yoziladi:
Foydalanuvchi → Local DB (WatermelonDB)
                     ↓
              Sync Queue (isSynced: false)
                     ↓
              Internet kelganda → Firebase Firestore
```

### 11.2 Conflict Resolution

```
Agar bir xil yozuv ikkita qurilmada o'zgargan bo'lsa:
→ updatedAt vaqti kattasini qabul qilish (Last Write Wins)
→ Foydalanuvchiga conflict haqida xabar berish (premium)
```

### 11.3 Backup

```
Avtomatik backup (Premium):
├── Google Drive (Android)
├── iCloud (iOS)
├── Har kech 02:00 da
└── 30 kunlik versiya tarixi

Manual backup:
├── Export PDF
├── Export CSV
└── JSON backup fayl
```

---

## 12. FREEMIUM MODEL

### 12.1 Bepul vs Premium

| Xususiyat | Bepul | Premium |
|---|---|---|
| Kayfiyat (soni) | 5 | Cheksiz |
| Faoliyat (soni) | 8 | Cheksiz |
| Maqsad (soni) | 3 | Cheksiz |
| Rasm (yozuvda) | 1 ta | 3 ta |
| Audio yozuv | ❌ | ✅ |
| AI Coach | Kuniga 1 xabar | Cheksiz |
| AI Therapist | ❌ | ✅ |
| AI Mood Predictor | ❌ | ✅ |
| AI Journal Writer | ❌ | ✅ |
| AI Haftalik Hisobot | ❌ | ✅ |
| Kengaytirilgan statistika | ❌ | ✅ |
| Year in Pixels | ❌ | ✅ |
| Cloud Backup | ❌ | ✅ |
| PDF/CSV Export | ❌ | ✅ |
| Mavzular | 2 ta | Barchasi |
| Reklama | Bor | Yo'q |
| PIN/Biometrik | ✅ | ✅ |

### 12.2 Narxlar
```
Oylik:   $4.99 / oyiga
Yillik:  $29.99 / yiliga (50% chegirma)
Umrlik: $79.99 (bir martalik)
```

---

## 13. EKRAN-EKRAN SPESIFIKATSIYA

### 13.1 ONBOARDING (4 sahifa)

```
Sahifa 1: "Kayfiyatingizni kuzating"  # apple style design minimalizm
  - Lottie animatsiya (mood emojis floating)
  - Sarlavha + qisqa tavsif
  - "Davom etish" tugmasi

Sahifa 2: "Faoliyatlaringizni yozing"  
  - Animatsiyali faoliyat iconlari grid
  - Sarlavha + tavsif

Sahifa 3: "AI Coach siz bilan"
  - AI chat preview animatsiya
  - AI xususiyatlar ro'yxati

Sahifa 4: "Boshlang"
  - Ismingizni kiriting
  - AI shaxsiyatni tanlang (Motivatsion/Sakin/Tahlilchi)
  - "Boshlash" tugmasi → HomeScreen
```

### 13.2 HOME SCREEN

```
Layout (yuqoridan pastga):
┌─────────────────────────────────┐
│  Salom, [Ism]! 👋    [🔔] [⚙️] │  ← Header
│  Dushanba, 16 iyun              │
├─────────────────────────────────┤
│                                 │
│   Bugun qanday kayfiyatdasiz?   │  ← Daily prompt
│                                 │
│  😄  🙂  😐  😔  😢           │  ← Mood quick select
│                                 │
├─────────────────────────────────┤
│ 📊 Haftalik ko'rinish           │  ← Week chart (compact)
│ [─────────────chart──────────]  │
│  D  S  CH  P  J  SH  Y         │
│  3  4   2  5  4   3  -         │
├─────────────────────────────────┤
│ 🔥 Streak: 12 kun               │  ← Streak card
│ 🏆 Yutuq: 30 kunga 18 qoldi    │
├─────────────────────────────────┤
│ 🤖 AI Coach maslahat            │  ← AI daily tip card
│ "Sport qilgan kunlaringizda..." │
│                    [Ko'proq →]  │
├─────────────────────────────────┤
│ 📋 Bugungi yozuvlar             │  ← Today entries
│ [Entry card 1]                  │
│ [Entry card 2]                  │
└─────────────────────────────────┘
```

### 13.3 ADD ENTRY SCREEN (Bottom Sheet)

```
Step 1 — Kayfiyat tanlash:
┌─────────────────────────────────┐
│  ╌╌╌╌╌╌╌╌  (drag handle)       │
│                                 │
│  Qanday his qilyapsiz?          │
│                                 │
│  😄     🙂     😐     😔     😢 │
│ Ajoyib Yaxshi Normal Yomon Dahshatli│
│                                 │
│  [Sana: Bugun, 21:30 ▼]        │
│                                 │
│        [Davom etish →]          │
└─────────────────────────────────┘

Step 2 — Faoliyat tanlash:
┌─────────────────────────────────┐
│  ← Orqaga                      │
│                                 │
│  Nima qildingiz? (tanlang)      │
│                                 │
│  [Sport] [Uyqu] [Ovqat] [Ish]  │  ← Category tabs
│                                 │
│  🏃  🚴  🧘  🏊  ⚽  🎾       │  ← Activity grid
│ Yuguriш Velo Yoga  Suzish...   │
│                                 │
│  [+ Yangi faoliyat]             │
│                                 │
│        [Davom etish →]          │
└─────────────────────────────────┘

Step 3 — Yozuv qo'shish (ixtiyoriy):
┌─────────────────────────────────┐
│  ← Orqaga                      │
│                                 │
│  📝 Yozuv (ixtiyoriy)          │
│  ┌─────────────────────────┐    │
│  │ Bugun qanday kechdi?... │    │
│  └─────────────────────────┘    │
│                                 │
│  🤖 AI yozib bersin             │  ← AI Journal button
│                                 │
│  📷 [+Rasm]  🎤 [Ovoz]         │
│                                 │
│        [💾 Saqlash]             │
└─────────────────────────────────┘
```

### 13.4 STATS SCREEN

```
┌─────────────────────────────────┐
│  Statistika           [Haft/Oy/Yil] │
├─────────────────────────────────┤
│  O'rtacha kayfiyat              │
│  ████████████ 3.8 / 5           │
│  +0.3 ↑ o'tgan haftaga          │
├─────────────────────────────────┤
│  Kayfiyat grafigi               │
│  [───────────line chart────]    │
│   D   S  CH   P   J  SH   Y    │
├─────────────────────────────────┤
│  Kayfiyat taqsimoti             │
│       [donut chart]             │
│  😄23% 🙂31% 😐27% 😔15% 😢4% │
├─────────────────────────────────┤
│  Faoliyat ta'siri               │
│  🏃 Sport    ████ +0.8          │
│  👥 Ijtimoiy ███  +0.6          │
│  💼 Ish      ██   -0.3          │
├─────────────────────────────────┤
│  🤖 AI Pattern                  │
│  "Sport kunlari 40% yuqori..."  │
│                    [Ko'proq →]  │
└─────────────────────────────────┘
```

### 13.5 AI COACH SCREEN

```
┌─────────────────────────────────┐
│  ←   🤖 Nova (AI Coach)    [ℹ️] │
│  Motivatsion · Online           │
├─────────────────────────────────┤
│                                 │
│  ╭───────────────────────────╮  │
│  │ 🤖                        │  │
│  │ Salom! Bugun sport         │  │
│  │ qildingizmi? Statistika    │  │
│  │ ko'rsatmoqdaki...         │  │
│  ╰───────────────────────────╯  │
│                                 │
│        ╭──────────────────╮     │
│        │ Ha, bugun yugurdim │   │
│        ╰──────────────────╯     │
│                                 │
│  ╭───────────────────────────╮  │
│  │ 🤖 Ajoyib! Bu haqda      │  │
│  │ bilmoqchiman — qancha...  │  │
│  │                           │  │
│  │ 💡 Bugungi vazifa:        │  │
│  │ Kechqurun 8 soat uxlang   │  │
│  ╰───────────────────────────╯  │
│                                 │
├─────────────────────────────────┤
│ [Typing...]                🎤  │
│ [──────────────────────] [→]   │
└─────────────────────────────────┘
```

### 13.6 YEAR IN PIXELS SCREEN

```
┌─────────────────────────────────┐
│  ←   2026 yil pikselda          │
├─────────────────────────────────┤
│                                 │
│  Oy: Y F M A M I I A S O N D   │
│   1  🟢🟡🟠🟢🟢🔴              │
│   2  🟢🟢🟡🟢🟡🟢             │
│   3  🟠🟢🟢🟡🟢🟢             │
│  ... (365 piksel)               │
│                                 │
│  ─────────────────────────────  │
│  Rang qo'llanmasi:              │
│  🟢 Ajoyib  🟡 Yaxshi           │
│  🟠 Normal  🔴 Yomon  ⬛ Dahshatli│
│                                 │
│  Jami: 180 kun / 365 kun        │
│  O'rtacha: 3.8 / 5              │
└─────────────────────────────────┘
```

---

## 🚀 ISHLAB CHIQISH BOSQICHLARI

### Bosqich 1 — MVP (6 hafta)
```
Hafta 1-2: Loyiha sozlash + Navigation + DB
Hafta 3-4: Kayfiyat + Faoliyat + Yozuv qo'shish
Hafta 5:   Journal + Statistika (asosiy)
Hafta 6:   Testlash + Bug fix
```

### Bosqich 2 — AI Integration (4 hafta)
```
Hafta 7-8:  Gemini service + AI Coach
Hafta 9:    AI Therapist + Journal Writer
Hafta 10:   Mood Predictor + Pattern Detection
```

### Bosqich 3 — Polish (3 hafta)
```
Hafta 11: Animatsiyalar + Micro-interactions
Hafta 12: Notifications + Backup + Export
Hafta 13: Premium + App Store tayyorlik
```

---

## 📌 MUHIM ESLATMALAR GEMINI UCHUN

### Kodlash qoidalari:
1. **TypeScript** — barcha fayllar `.ts` yoki `.tsx`
2. **Functional components** — class component ishlatma
3. **Custom hooks** — logikani komponentdan ajrat
4. **Zustand** — global state uchun (Redux emas)
5. **React Query** — server state uchun
6. **Reanimated 3** — barcha animatsiyalar uchun

### UI qoidalari:
1. **StyleSheet.create** yoki **Tamagui/Unistyles** ishlatish #huashu-design.skllis
2. **SafeAreaView** — barcha screen wraplari
3. **KeyboardAvoidingView** — input bo'lgan joylarda
4. **FlatList** — ro'yxatlar uchun (ScrollView emas katta listlarda)
5. **React.memo** — qayta render optimallashtirish

### AI qoidalari:
1. Gemini API kalitini `.env` faylda saqlash
2. Gemini chaqiruvlarini try-catch bilan o'rash
3. Loading state har doim ko'rsatish
4. Offline holatda AI funksiyalar o'chirilishi
5. Rate limiting — bir daqiqada max 10 so'rov

### Cross-platform qoidalari:
1. `Platform.OS` bilan platform farqlarni boshqarish
2. Android: Material ripple, iOS: opacity feedback
3. Font: System font ishlatish (SF Pro / Roboto)
4. Haptics: `expo-haptics` kutubxonasi
5. Icons: `@expo/vector-icons` (Ionicons)

---

*Hujjat Gemini AI Agent tomonidan React Native dastur yaratish uchun tayyorlangan.*  
*Versiya: 1.0.0 | MoodAI Project*
