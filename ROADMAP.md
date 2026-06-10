# 개발자 웹 이력서 개발 로드맵

## 프로젝트 개요

- **목표**: HTML, CSS, JavaScript, TailwindCSS를 활용한 개발자 웹 이력서 제작
- **기술 스택**: HTML5, CSS3, JavaScript (Vanilla), TailwindCSS v3
- **목적**: 개인 포트폴리오 겸 이력서 웹사이트

---

## 단계별 개발 계획

### Phase 1. 프로젝트 초기 세팅
- [ ] 디렉터리 구조 설계
- [ ] `index.html` 기본 HTML 뼈대 작성
- [ ] TailwindCSS CDN 또는 CLI 방식 설정
- [ ] `style.css` 커스텀 스타일 파일 생성
- [ ] `main.js` JavaScript 파일 생성
- [ ] 폰트 설정 (Google Fonts — Noto Sans KR 또는 Inter)
- [ ] 파비콘 설정

```
resume/
├── index.html
├── style.css
├── main.js
├── assets/
│   ├── images/
│   │   └── profile.jpg
│   └── icons/
└── ROADMAP.md
```

---

### Phase 2. 레이아웃 설계 및 섹션 구조 작성

#### 전체 페이지 구성 (Single Page)
- [ ] 헤더 (Header) — 이름, 직함, 소개 한 줄
- [ ] 네비게이션 (Navigation) — 섹션 이동 링크 (sticky)
- [ ] About — 자기소개
- [ ] Skills — 기술 스택
- [ ] Experience — 경력 사항
- [ ] Projects — 프로젝트 목록
- [ ] Education — 학력
- [ ] Contact — 연락처
- [ ] 푸터 (Footer)

---

### Phase 3. 섹션별 콘텐츠 작성

#### 3-1. Hero / Header 섹션
- [ ] 프로필 사진 원형 표시
- [ ] 이름: **김개발** (예시)
- [ ] 직함: **Frontend Developer**
- [ ] 한 줄 소개: *"사용자 경험을 최우선으로 생각하는 프론트엔드 개발자입니다."*
- [ ] GitHub / LinkedIn / 이메일 아이콘 링크
- [ ] 이력서 PDF 다운로드 버튼

#### 3-2. About 섹션
- [ ] 자기소개 텍스트 (3~4문장)
- [ ] 관심 분야 / 강점 태그

> 예시: 3년차 프론트엔드 개발자로, React와 TypeScript를 주로 사용합니다.
> 깔끔한 UI와 성능 최적화에 관심이 많으며, 팀 협업을 중시합니다.

#### 3-3. Skills 섹션
- [ ] 카테고리별 기술 정리
  - **Frontend**: HTML5, CSS3, JavaScript, TypeScript, React, Vue.js
  - **Styling**: TailwindCSS, SCSS, Styled-Components
  - **Backend**: Node.js, Express (기초)
  - **Tools**: Git, GitHub, Figma, VS Code, Webpack, Vite
  - **Database**: MySQL, MongoDB (기초)
- [ ] 스킬 바 또는 뱃지 형태 UI

#### 3-4. Experience 섹션
- [ ] 타임라인 형태 UI
- [ ] 경력 항목 예시:

| 기간 | 회사 | 직책 | 주요 업무 |
|------|------|------|-----------|
| 2023.03 ~ 현재 | (주)테크스타트업 | Frontend Developer | React 기반 관리자 대시보드 개발 |
| 2022.01 ~ 2023.02 | (주)웹에이전시 | Junior Developer | 반응형 웹 퍼블리싱, jQuery 유지보수 |

#### 3-5. Projects 섹션
- [ ] 카드(Card) 형태 그리드 레이아웃
- [ ] 프로젝트 예시:

**프로젝트 1 — 쇼핑몰 웹앱**
- 기간: 2023.06 ~ 2023.09
- 기술: React, TailwindCSS, Node.js, MongoDB
- 설명: 상품 검색, 장바구니, 결제 기능을 포함한 풀스택 쇼핑몰
- 링크: GitHub / 데모

**프로젝트 2 — 날씨 대시보드**
- 기간: 2023.01 ~ 2023.02
- 기술: JavaScript, TailwindCSS, OpenWeather API
- 설명: 현재 위치 기반 날씨 정보 및 7일 예보 시각화
- 링크: GitHub / 데모

**프로젝트 3 — 개인 블로그**
- 기간: 2022.10 ~ 2022.12
- 기술: HTML, CSS, JavaScript
- 설명: 정적 사이트 기반 개인 기술 블로그
- 링크: GitHub / 데모

#### 3-6. Education 섹션
- [ ] 학력 정보

| 기간 | 학교 | 전공 |
|------|------|------|
| 2018.03 ~ 2022.02 | ○○대학교 | 컴퓨터공학과 (학사) |

- [ ] 자격증 / 수료 내역
  - 정보처리기사 (2022.06)
  - AWS Certified Cloud Practitioner (2023.09)

#### 3-7. Contact 섹션
- [ ] 이메일 주소
- [ ] GitHub 프로필 링크
- [ ] LinkedIn 링크
- [ ] 간단한 문의 폼 (선택 사항)

---

### Phase 4. UI/UX 스타일링 (TailwindCSS)

- [ ] 컬러 팔레트 정의 (Primary: Indigo / Accent: Cyan)
- [ ] 다크모드 지원 (`dark:` 클래스 활용)
- [ ] 반응형 레이아웃 (모바일 우선 설계)
  - 모바일: `sm:` 이하
  - 태블릿: `md:`
  - 데스크탑: `lg:` 이상
- [ ] 호버 효과 및 트랜지션 (`transition`, `hover:`, `group`)
- [ ] 섹션 간 구분선 및 여백 통일
- [ ] 스크롤 애니메이션 연동 준비

---

### Phase 5. JavaScript 인터랙션

- [ ] 네비게이션 스크롤 활성화 (Intersection Observer API)
- [ ] 부드러운 스크롤 이동 (`scrollIntoView`)
- [ ] 햄버거 메뉴 (모바일 토글)
- [ ] 다크모드 토글 버튼 및 localStorage 저장
- [ ] 스크롤 시 요소 페이드인 애니메이션 (Intersection Observer)
- [ ] 상단으로 이동 버튼 (scroll-to-top)
- [ ] 타이핑 효과 (Hero 섹션 직함 텍스트)
- [ ] 프로젝트 카드 필터링 (카테고리별)

---

### Phase 6. 성능 최적화 및 마무리

- [ ] 이미지 최적화 (WebP 변환, lazy loading)
- [ ] TailwindCSS PurgeCSS 설정 (불필요 클래스 제거)
- [ ] 메타 태그 작성 (SEO, OG 태그)
- [ ] 접근성 개선 (ARIA 레이블, alt 텍스트, 키보드 탐색)
- [ ] 크로스 브라우저 테스트 (Chrome, Firefox, Safari, Edge)
- [ ] 모바일 디바이스 테스트
- [ ] Lighthouse 성능 점수 확인 (목표: 90점 이상)

---

### Phase 7. 배포

- [ ] GitHub Repository 생성
- [ ] GitHub Pages 또는 Vercel / Netlify 배포
- [ ] 커스텀 도메인 연결 (선택 사항)
- [ ] HTTPS 적용 확인

---

## 예상 일정

| 단계 | 내용 | 예상 기간 |
|------|------|----------|
| Phase 1 | 프로젝트 초기 세팅 | 0.5일 |
| Phase 2 | 레이아웃 구조 설계 | 0.5일 |
| Phase 3 | 콘텐츠 작성 | 1일 |
| Phase 4 | TailwindCSS 스타일링 | 2일 |
| Phase 5 | JavaScript 인터랙션 | 1.5일 |
| Phase 6 | 최적화 및 마무리 | 1일 |
| Phase 7 | 배포 | 0.5일 |
| **합계** | | **약 7일** |

---

## 디자인 레퍼런스

- 컬러: 화이트 배경 + Indigo 계열 포인트 컬러
- 폰트: `Inter` (영문) + `Noto Sans KR` (한글)
- 레이아웃: Single Page Application (SPA) 스타일
- 스타일: 미니멀, 클린, 모던

---

## 완성 체크리스트

- [ ] 모든 섹션 구현 완료
- [ ] 반응형 레이아웃 확인 (모바일/태블릿/데스크탑)
- [ ] 다크모드 정상 동작
- [ ] JavaScript 인터랙션 정상 동작
- [ ] 크로스 브라우저 호환성 확인
- [ ] 배포 완료 및 URL 확인
