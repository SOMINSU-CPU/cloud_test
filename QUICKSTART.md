# 🚀 빠른 시작 가이드

## 1단계: 환경 변수 설정

프로젝트 루트 디렉토리에 `.env.local` 파일을 생성하세요:

```env
OPENAI_API_KEY=sk-your-openai-api-key-here
USDA_API_KEY=your-usda-api-key-here
```

### API 키 발급

**OpenAI API Key:**
- https://platform.openai.com/api-keys
- 로그인 → API keys → Create new secret key

**USDA API Key (무료):**
- https://fdc.nal.usda.gov/api-guide.html
- Get an API Key → 이메일 입력

## 2단계: 개발 서버 실행

```bash
npm run dev
```

브라우저에서 http://localhost:3000 열기

## 3단계: 테스트

1. 홈 페이지에서 입력 예시:
   - "체지방 줄이고 싶고 하루 1500kcal 목표야. 아몬드 알레르기 있어."
   - "근육 늘리고 싶어. 하루 2500칼로리 먹고 싶고, 채식 선호해"

2. "식단 생성하기" 버튼 클릭

3. 추천된 식단 확인 (아침/점심/저녁 탭)

## ✅ 체크리스트

- [ ] Node.js 설치 완료
- [ ] `npm install` 완료
- [ ] `.env.local` 파일 생성 및 API 키 설정
- [ ] `npm run dev` 실행 성공
- [ ] 브라우저에서 http://localhost:3000 접속 가능

## 🐛 문제 해결

**포트 3000이 이미 사용 중인 경우:**
```bash
npm run dev -- -p 3001
```

**의존성 재설치:**
```bash
rm -rf node_modules package-lock.json
npm install
```

**TypeScript 오류 확인:**
```bash
npm run lint
```

