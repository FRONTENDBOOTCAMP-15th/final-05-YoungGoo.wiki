<br>

우유조의 wiki 페이지입니다!🥛

회의, 진행 상황을 남기는 공간입니다 :)

<br>

# 5조 우유: 💊영구(영양제 구독)

<br>

<img width="950" height="530" alt="global" src="https://github.com/user-attachments/assets/a1650c9e-f46e-4908-8c29-48b2a821d1b0" />

<br>
<br>

## 🚀 프로젝트 개요  
**영구**(영양제 구독)는 사용자의 컨디션 상태를 기준으로 건강식품을 추천하고 구성해 정기적으로 제공하는 맞춤형 구독 서비스다.

기존 건강식품 구독 서비스는 성분이나 연령대 기준으로 추천해, 개인의 실제 컨디션 변화를 반영하지 못한다. 
이 서비스는 **사용자의 현재 컨디션 설문과 기록을 바탕**으로 필요한 영양소와 건강식품을 **AI**가 추천해준다. 
매달 고정된 제품이 아닌 상태에 따라 구성되는 유연한 구독을 제공한다. 
단순히 제품을 파는 것이 아니라, 사용자가 자신의 컨디션을 이해하고 관리하도록 돕는 서비스다.  

<br>
<br>

## 🕖기간
**2026.1.14 ~ 2026.2.13**

<br>
<br>

## 🧑‍💻 팀원 역할 및소개
| <img width="220" src="https://github.com/user-attachments/assets/ef18f0f1-0bc2-4db2-8932-3932634f161d" /> | <img width="220" src="https://github.com/user-attachments/assets/bd5a64c8-9b6b-4ec3-8d66-b75771b4ca9e" /> | <img width="220" src="https://github.com/user-attachments/assets/00b76f24-1a47-4181-ab5a-787b30fb4d53" /> | <img width="220"  src="https://github.com/user-attachments/assets/c271bd28-98a7-4b69-9405-c3bc7eb29a8b" /> |
|:--:|:--:|:--:|:--:|
| **이유진** | **백승준** | **김은재** | **장수정** |
| 조장 (PM) | PL | 서기 | 발표 |
| 결제/구독 및 마이페이지 | 공통·메인 및 로그인/회원가입 | 설문·AI 추천 결과 | 상품 목록·상세 |





<br>
<br>

## 🛠 기술 스택

| 항목 | 내용 |
|------|------|
| **프레임워크 & 코어** | <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white"/> <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/> |
| **언어** | <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/> |
| **스타일링** | <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white"/> |
| **상태 관리** | <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge"/> |
| **툴** | <img src="https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white"/> <img src="https://img.shields.io/badge/Prettier-F7B93E?style=for-the-badge&logo=prettier&logoColor=black"/> |
| **배포** | <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white"/> |
| **커뮤니케이션** | <img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white"/> <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white"/> |




<br>
<br>


**🗂️폴더 구조**
```bash
📁 final-05-YoungGoo/
│
├── 📁 app/                              # Next.js App Router
│   │
│   ├── 📁 (auth)/                       # 인증 라우트 그룹
│   │   ├── 📁 login/
│   │   │   ├── 📄 page.tsx              # 로그인 페이지
│   │   │   └── 📁 kakao/                # 카카오 콜백
│   │   │       └── 📄 page.tsx
│   │   └── 📁 signup/
│   │       └── 📄 page.tsx              # 회원가입 페이지
│   │
│   ├── 📁 products/                     # 상품
│   │   ├── 📄 page.tsx                  # 상품 목록
│   │   └── 📁 [id]/                     # 상품 상세
│   │       ├── 📄 page.tsx
│   │       ├── 📄 loading.tsx
│   │       └── 📄 error.tsx
│   │
│   ├── 📁 survey/                       # AI 설문
│   │   ├── 📄 page.tsx                  # 설문 시작
│   │   ├── 📁 question/
│   │   │   └── 📄 page.tsx              # 설문 질문
│   │   ├── 📁 result/
│   │   │   ├── 📄 page.tsx              # 설문 결과
│   │   │   └── 📄 SurveyResultClient.tsx
│   │   └── 📁 history/
│   │       └── 📁 [id]/
│   │           └── 📄 page.tsx          # 설문 이력 상세
│   │
│   ├── 📁 subscription/                 # 구독
│   │   ├── 📄 page.tsx
│   │   └── 📁 complete/
│   │       └── 📄 page.tsx
│   │
│   ├── 📁 mypage/                       # 마이페이지
│   │   ├── 📄 page.tsx
│   │   └── 📄 MyPageClient.tsx
│   │
│   ├── 📁 api/                          # API Route
│   │   ├── 📁 ai/
│   │   │   ├── 📁 answer/
│   │   │   └── 📁 recommend/
│   │   └── 📁 certify/
│   │
│   ├── 📄 layout.tsx
│   └── 📄 page.tsx                      # 메인 페이지
│
├── 📁 components/                       # UI 컴포넌트
│   ├── 📁 common/                       # 공통 UI
│   ├── 📁 auth/                         # 로그인/회원가입
│   ├── 📁 products/                     # 상품 관련 UI
│   ├── 📁 survey/                       # 설문 UI
│   │   ├── 📁 questions/
│   │   └── 📁 result/
│   ├── 📁 subscription/
│   └── 📁 mypage/
│
├── 📁 hooks/                            # 커스텀 훅
│   ├── useSurveyPayload.ts
│   ├── useSurveySupplements.ts
│   └── useSurveyAiQuestions.ts
│
├── 📁 lib/                              # API 통신 로직
│   └── 📁 api/
│       ├── products.ts
│       ├── survey.ts
│       ├── subscription.ts
│       └── auth.ts
│
├── 📁 types/                            # 타입 정의
│   ├── product.ts
│   ├── survey.ts
│   ├── subscription.ts
│   └── auth.ts
│
├── 📁 store/                            # Zustand 상태관리
│   └── userStore.ts
│
├── 📁 public/                           # 정적 파일
│   ├── 📁 images/
│   ├── 📁 icons/
│   └── 📁 og/
│
└── 📄 README.md
```
 
