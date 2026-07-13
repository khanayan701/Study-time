# Smart AI Study & Exam Prep Planner - Project Structure

## Directory Architecture

```
smart-study-planner/
├── app/                                    # Next.js App Router
│   ├── layout.tsx                         # Root layout
│   ├── page.tsx                           # Landing page
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── forgot-password/
│   │       └── page.tsx
│   ├── (dashboard)/
│   │   ├── layout.tsx
│   │   ├── dashboard/
│   │   │   └── page.tsx                   # Main dashboard
│   │   ├── timetable/
│   │   │   ├── page.tsx                   # View timetable
│   │   │   ├── generator/
│   │   │   │   └── page.tsx               # Generate timetable
│   │   │   └── recalibrate/
│   │   │       └── page.tsx               # Recalibrate schedule
│   │   ├── doubt-room/
│   │   │   └── page.tsx                   # AI doubt-clearing chat
│   │   ├── summarizer/
│   │   │   ├── page.tsx                   # Summarizer dashboard
│   │   │   └── [id]/
│   │   │       └── page.tsx               # Summary detail view
│   │   ├── flashcards/
│   │   │   ├── page.tsx                   # Flashcard library
│   │   │   ├── [id]/
│   │   │   │   └── page.tsx               # Study flashcards
│   │   │   └── [id]/
│   │   │       └── edit/
│   │   │           └── page.tsx
│   │   ├── mock-tests/
│   │   │   ├── page.tsx                   # Mock test selection
│   │   │   ├── [id]/
│   │   │   │   ├── page.tsx               # Take mock test
│   │   │   │   └── results/
│   │   │   │       └── page.tsx           # Mock results
│   │   │   └── analytics/
│   │   │       └── page.tsx               # Performance analytics
│   │   ├── analytics/
│   │   │   └── page.tsx                   # Detailed progress analytics
│   │   ├── settings/
│   │   │   ├── page.tsx                   # User settings
│   │   │   └── curriculum/
│   │   │       └── page.tsx               # Curriculum preferences
│   │   └── profile/
│   │       └── page.tsx
│   ├── api/
│   │   ├── auth/
│   │   │   ├── register/
│   │   │   │   └── route.ts
│   │   │   ├── login/
│   │   │   │   └── route.ts
│   │   │   ├── logout/
│   │   │   │   └── route.ts
│   │   │   └── refresh/
│   │   │       └── route.ts
│   │   ├── timetable/
│   │   │   ├── generate/
│   │   │   │   └── route.ts               # AI timetable generation
│   │   │   ├── recalibrate/
│   │   │   │   └── route.ts               # Recalibration logic
│   │   │   ├── [id]/
│   │   │   │   └── route.ts               # Get/update specific timetable
│   │   │   └── list/
│   │   │       └── route.ts               # List user timetables
│   │   ├── doubt-room/
│   │   │   ├── ask/
│   │   │   │   └── route.ts               # Submit doubt with streaming
│   │   │   ├── upload-image/
│   │   │   │   └── route.ts               # OCR image processing
│   │   │   ├── history/
│   │   │   │   └── route.ts               # Get doubt history
│   │   │   └── [id]/
│   │   │       └── route.ts               # Get specific doubt
│   │   ├── summarizer/
│   │   │   ├── generate/
│   │   │   │   └── route.ts               # Generate summary from text/PDF
│   │   │   ├── list/
│   │   │   │   └── route.ts               # List summaries
│   │   │   └── [id]/
│   │   │       └── route.ts               # Get/update specific summary
│   │   ├── flashcards/
│   │   │   ├── generate/
│   │   │   │   └── route.ts               # Generate flashcards from summary
│   │   │   ├── list/
│   │   │   │   └── route.ts               # List flashcards
│   │   │   ├── [id]/
│   │   │   │   └── route.ts               # Get/update flashcard
│   │   │   └── progress/
│   │   │       └── route.ts               # Track flashcard progress
│   │   ├── mock-tests/
│   │   │   ├── generate/
│   │   │   │   └── route.ts               # Generate mock questions
│   │   │   ├── list/
│   │   │   │   └── route.ts               # List available mocks
│   │   │   ├── [id]/
│   │   │   │   ├── route.ts               # Get mock test details
│   │   │   │   └── submit/
│   │   │   │       └── route.ts           # Submit mock answers
│   │   │   └── analytics/
│   │   │       └── route.ts               # Get mock analytics
│   │   ├── curriculum/
│   │   │   ├── standards/
│   │   │   │   └── route.ts               # Get standards (9-12)
│   │   │   ├── streams/
│   │   │   │   └── route.ts               # Get streams by standard
│   │   │   ├── textbooks/
│   │   │   │   └── route.ts               # Get textbooks by stream
│   │   │   └── chapters/
│   │   │       └── route.ts               # Get chapters by textbook
│   │   ├── analytics/
│   │   │   ├── progress/
│   │   │   │   └── route.ts               # Get user progress data
│   │   │   ├── weak-topics/
│   │   │   │   └── route.ts               # Identify weak areas
│   │   │   └── streaks/
│   │   │       └── route.ts               # Get study streaks
│   │   └── user/
│   │       ├── profile/
│   │       │   └── route.ts
│   │       ├── preferences/
│   │       │   └── route.ts
│   │       └── progress/
│   │           └── route.ts
│   └── error.tsx
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   ├── DashboardLayout.tsx
│   │   └── Footer.tsx
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   ├── RegisterForm.tsx
│   │   └── OAuthButton.tsx
│   ├── timetable/
│   │   ├── TimetableGenerator.tsx
│   │   ├── TimetableView.tsx
│   │   ├── TimetableRecalibrator.tsx
│   │   └── TimetableCard.tsx
│   ├── doubt-room/
│   │   ├── DoubtChat.tsx
│   │   ├── ChatMessage.tsx
│   │   ├── ImageUploader.tsx
│   │   └── DoubtHistory.tsx
│   ├── summarizer/
│   │   ├── SummarizerForm.tsx
│   │   ├── SummaryView.tsx
│   │   ├── TextExtractor.tsx
│   │   └── PDFUploader.tsx
│   ├── flashcards/
│   │   ├── FlashcardStudy.tsx
│   │   ├── FlashcardCard.tsx
│   │   ├── FlashcardLibrary.tsx
│   │   └── FlashcardProgress.tsx
│   ├── mock-tests/
│   │   ├── MockTestSelector.tsx
│   │   ├── MockTestInterface.tsx
│   │   ├── QuestionCard.tsx
│   │   ├── MockResults.tsx
│   │   └── MockAnalytics.tsx
│   ├── analytics/
│   │   ├── ProgressChart.tsx
│   │   ├── WeakTopicsChart.tsx
│   │   ├── StreakTracker.tsx
│   │   ├── PerformanceHeatmap.tsx
│   │   └── TopicBreakdown.tsx
│   ├── curriculum/
│   │   ├── CurriculumSelector.tsx
│   │   ├── StreamSelector.tsx
│   │   ├── TextbookSelector.tsx
│   │   └── ChapterSelector.tsx
│   └── common/
│       ├── LoadingSpinner.tsx
│       ├── ErrorBoundary.tsx
│       ├── Modal.tsx
│       ├── Button.tsx
│       ├── Card.tsx
│       └── Toast.tsx
├── lib/
│   ├── ai/
│   │   ├── streamingChat.ts              # Vercel AI SDK integration
│   │   ├── timetableGenerator.ts         # AI timetable logic
│   │   ├── doubtSolver.ts                # AI doubt resolution
│   │   ├── summarizer.ts                 # AI summarization
│   │   ├── flashcardGenerator.ts         # Flashcard generation
│   │   └── mockQuestionGenerator.ts      # Mock question generation
│   ├── db/
│   │   ├── prisma.ts                     # Prisma client
│   │   ├── queries/
│   │   │   ├── user.ts
│   │   │   ├── timetable.ts
│   │   │   ├── doubt.ts
│   │   │   ├── summary.ts
│   │   │   ├── flashcard.ts
│   │   │   ├── mockTest.ts
│   │   │   └── analytics.ts
│   │   └── seeds/
│   │       ├── standards.ts              # 9-12 standards seed
│   │       ├── streams.ts                # Commerce, Arts, PCM, PCB
│   │       ├── textbooks.ts              # Indian textbooks seed
│   │       └── chapters.ts               # Chapters seed
│   ├── auth/
│   │   ├── jwt.ts
│   │   ├── hash.ts
│   │   └── session.ts
│   ├── utils/
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   ├── constants.ts
│   │   ├── ocr.ts                        # OCR processing
│   │   └── pdf-parser.ts                 # PDF text extraction
│   ├── curriculum/
│   │   ├── curriculumContext.ts          # Context isolation
│   │   └── streamMapping.ts              # Stream/track configurations
│   └── hooks/
│       ├── useAuth.ts
│       ├── useTimetable.ts
│       ├── useDoubt.ts
│       ├── useSummary.ts
│       ├── useFlashcard.ts
│       ├── useMockTest.ts
│       └── useAnalytics.ts
├── prisma/
│   ├── schema.prisma                     # Database schema
│   ├── migrations/
│   │   └── [migration files]
│   └── seed.ts                           # Database seeding
├── public/
│   ├── images/
│   ├── icons/
│   └── curriculum/                       # Curriculum data JSONs
│       ├── standards.json
│       ├── streams.json
│       ├── textbooks.json
│       └── chapters.json
├── styles/
│   ├── globals.css                       # Tailwind globals
│   └── components.css
├── types/
│   ├── index.ts
│   ├── curriculum.ts                     # Curriculum types
│   ├── timetable.ts
│   ├── doubt.ts
│   ├── summary.ts
│   ├── flashcard.ts
│   ├── mockTest.ts
│   └── analytics.ts
├── middleware.ts                         # Next.js middleware for auth
├── env.example                           # Environment variables template
├── .env.local                            # Environment variables
├── next.config.js
├── tailwind.config.ts
├── tsconfig.json
├── package.json
└── README.md
```

## Key Architecture Decisions

### 1. **Curriculum Hierarchy Model**
- **Standard** (9, 10, 11, 12)
  - ↓
- **Stream** (9-10: General; 11-12: Commerce, Arts, PCM, PCB)
  - ↓
- **Textbook/Guide** (NCERT, State Boards, Guides, Reference Books)
  - ↓
- **Chapter** (Organized by subject)
  - ↓
- **Topics** (Sub-chapters for granular AI context)

### 2. **AI Context Isolation**
- System prompts dynamically adjust based on user's selected Standard, Stream, and Textbook context.
- Ensures AI provides curriculum-specific, relevant answers only.

### 3. **Data Flow**
- User selects Standard/Stream → API fetches relevant Textbooks/Guides → User selects Topics → AI context is isolated for chat/summarization.

### 4. **Authentication & Session Management**
- JWT-based authentication with refresh tokens.
- User preferences (Standard, Stream, Textbooks) stored in session & database.

### 5. **Performance Optimization**
- Server-side streaming for AI responses (Vercel AI SDK).
- Image upload with compression and OCR on-demand.
- Caching layer for frequently accessed curriculum data.
