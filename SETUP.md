# CAL AI Nutrition Planner - 설정 가이드

## 🚀 빠른 시작

### 1. 환경 변수 설정

프로젝트 루트에 `.env.local` 파일을 생성하고 다음 내용을 추가하세요:

```env
OPENAI_API_KEY=sk-your-openai-api-key-here
USDA_API_KEY=your-usda-api-key-here
```

**API 키 발급 방법:**

#### OpenAI API Key
1. [OpenAI Platform](https://platform.openai.com/api-keys)에 접속
2. 로그인 후 "API keys" 메뉴로 이동
3. "Create new secret key" 클릭
4. 생성된 키를 복사하여 `.env.local`에 붙여넣기

#### USDA FoodData Central API Key
1. [USDA FoodData Central](https://fdc.nal.usda.gov/api-guide.html)에 접속
2. "Get an API Key" 클릭
3. 이메일 주소 입력 후 API 키 발급
4. 발급된 키를 `.env.local`에 붙여넣기

**참고:** USDA API는 무료로 사용 가능합니다.

### 2. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 열어 확인하세요.

### 3. 프로덕션 빌드 테스트

```bash
npm run build
npm start
```

## 📝 사용 방법

1. 홈 페이지에서 건강 목표를 자연어로 입력
   - 예: "체지방 줄이고 싶고 하루 1500kcal 목표야. 아몬드 알레르기 있어."
   
2. "식단 생성하기" 버튼 클릭

3. AI가 추천한 식단 확인 (아침/점심/저녁)

## ⚠️ 문제 해결

### API 키 오류
- `.env.local` 파일이 프로젝트 루트에 있는지 확인
- 환경 변수 이름이 정확한지 확인 (대소문자 구분)
- 터미널을 재시작한 후 다시 시도

### 빌드 오류
- `node_modules` 삭제 후 `npm install` 재실행
- TypeScript 오류는 `npm run lint`로 확인

### 포트 충돌
- 다른 포트 사용: `npm run dev -- -p 3001`

## 🔗 유용한 링크

- [Next.js 문서](https://nextjs.org/docs)
- [OpenAI API 문서](https://platform.openai.com/docs)
- [USDA FoodData Central API](https://fdc.nal.usda.gov/api-guide.html)

