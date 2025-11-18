# CAL AI - Nutrition Planner

AI 기반 맞춤형 식단 추천 웹앱 (Next.js 14)

## 🚀 기능

- **자연어 기반 식단 분석**: 사용자의 건강 목표, 칼로리 목표, 알레르기 정보를 자연어로 입력
- **AI 식단 추천**: OpenAI GPT를 활용한 맞춤형 식단 생성
- **영양 정보 제공**: USDA FoodData Central API를 통한 정확한 영양 성분 데이터
- **하루 식단 구성**: 아침, 점심, 저녁 식단을 자동으로 구성
- **영양 균형 분석**: 칼로리, 단백질, 지방, 탄수화물 균형 제공

## 🛠️ 기술 스택

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: TailwindCSS
- **AI**: OpenAI GPT-4o-mini
- **Nutrition API**: USDA FoodData Central API
- **Deployment**: Vercel (Serverless)

## 📦 설치 및 실행

### 1. 의존성 설치

```bash
npm install
```

### 2. 환경 변수 설정

`.env.local` 파일을 생성하고 다음 변수들을 설정하세요:

```env
OPENAI_API_KEY=sk-your-openai-api-key-here
USDA_API_KEY=your-usda-api-key-here
```

**API 키 발급 방법:**

- **OpenAI API Key**: [OpenAI Platform](https://platform.openai.com/api-keys)에서 발급
- **USDA API Key**: [USDA FoodData Central](https://fdc.nal.usda.gov/api-guide.html)에서 무료로 발급

### 3. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인하세요.

### 4. 프로덕션 빌드

```bash
npm run build
npm start
```

## 📁 프로젝트 구조

```
cal-ai-nutrition/
├── app/
│   ├── api/
│   │   ├── analyzeInput/      # 사용자 입력 분석 API
│   │   ├── searchFood/        # USDA 음식 검색 API
│   │   └── recommendMeals/    # 식단 추천 API
│   ├── plan/                  # 식단 추천 결과 페이지
│   ├── globals.css            # 전역 스타일
│   ├── layout.tsx             # 루트 레이아웃
│   └── page.tsx               # 홈 페이지
├── public/                    # 정적 파일
├── package.json
├── tailwind.config.ts         # TailwindCSS 설정
├── tsconfig.json              # TypeScript 설정
└── next.config.js             # Next.js 설정
```

## 🔌 API 엔드포인트

### POST `/api/analyzeInput`

사용자의 자연어 입력을 구조화된 데이터로 변환합니다.

**Request:**
```json
{
  "input": "체지방 줄이고 싶고 하루 1500kcal 목표야. 아몬드 알레르기 있어."
}
```

**Response:**
```json
{
  "goal": "fat_loss",
  "dailyCalories": 1500,
  "preferences": [],
  "restrictions": ["nut_allergy"]
}
```

### GET `/api/searchFood?query=chicken`

USDA API를 통해 음식을 검색합니다.

**Response:**
```json
{
  "foods": [
    {
      "fdcId": 12345,
      "name": "Chicken Breast",
      "calories": 165,
      "protein": 31,
      "fat": 3.6,
      "carbs": 0
    }
  ]
}
```

### POST `/api/recommendMeals`

사용자 데이터를 기반으로 식단을 추천합니다.

**Request:**
```json
{
  "user": {
    "goal": "fat_loss",
    "dailyCalories": 1500,
    "preferences": [],
    "restrictions": ["nut_allergy"]
  }
}
```

**Response:**
```json
{
  "breakfast": [...],
  "lunch": [...],
  "dinner": [...],
  "summary": {
    "calories": 1500,
    "protein": 120,
    "fat": 50,
    "carbs": 170
  }
}
```

## 🎨 UI 특징

- **CAL AI 스타일**: 미니멀하고 깔끔한 디자인
- **반응형 디자인**: 모바일, 태블릿, 데스크톱 지원
- **인터랙티브 UI**: 탭 기반 식단 표시, 부드러운 애니메이션

## 🚀 Vercel 배포

1. GitHub에 프로젝트를 푸시합니다
2. [Vercel](https://vercel.com)에 로그인하고 새 프로젝트를 생성합니다
3. GitHub 저장소를 연결합니다
4. 환경 변수를 설정합니다:
   - `OPENAI_API_KEY`
   - `USDA_API_KEY`
5. 배포를 완료합니다

Vercel은 Next.js App Router의 Route Handlers를 자동으로 Serverless Functions로 변환합니다.

## 📝 향후 개선 사항

- [ ] 주간 식단 자동 생성
- [ ] 장보기 리스트 자동 생성
- [ ] 음식 이미지 → AI 영양 성분 분석 (Vision API)
- [ ] 사용자 프로필 및 식단 저장 기능
- [ ] Supabase DB 연동
- [ ] 지역 기반 음식점 정보 연동

## 📄 라이선스

MIT

## 👨‍💻 개발자

CAL AI Team

