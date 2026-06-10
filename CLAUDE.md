# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 언어 및 커뮤니케이션 규칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

---

## 프로젝트 개요

개발자 웹 이력서 (포트폴리오) 프로젝트. 빌드 도구 없이 순수 HTML/CSS/JS로 작성하며, TailwindCSS는 CDN 방식으로 로드한다.

- **기술 스택**: HTML5, CSS3, Vanilla JavaScript, TailwindCSS v3 (CDN)
- **배포 대상**: GitHub Pages / Vercel / Netlify (정적 호스팅)
- **개발 로드맵**: `ROADMAP.md` 참고

---

## 프로젝트 구조

```
resume/
├── index.html       # 진입점, 모든 섹션 포함
├── style.css        # TailwindCSS로 처리되지 않는 커스텀 스타일
├── main.js          # 인터랙션 전체 (스크롤, 다크모드, 애니메이션 등)
└── assets/
    ├── images/      # 프로필 사진 등
    └── icons/       # SVG 아이콘
```

---

## 개발 서버 실행

빌드 도구가 없으므로 브라우저에서 직접 열거나 간단한 로컬 서버를 사용한다.

```powershell
# VS Code Live Server 확장 사용 (권장)
# 또는 Node.js가 설치된 경우
npx serve .

# Python이 설치된 경우
python -m http.server 8080
```

---

## 아키텍처 핵심 사항

### TailwindCSS 적용 방식
CDN 방식이므로 `tailwind.config.js` 없이 `index.html` `<head>`에 스크립트 태그로 로드한다. 다크모드는 `class` 전략을 사용하며, `<html>` 태그에 `dark` 클래스를 토글하는 방식으로 동작한다.

### JavaScript 구조 (`main.js`)
별도 프레임워크 없이 단일 파일로 관리한다. 주요 기능:
- **Intersection Observer**: 네비게이션 활성화 섹션 감지 + 스크롤 페이드인 애니메이션
- **다크모드**: `localStorage`에 설정 저장, 페이지 로드 시 복원
- **모바일 메뉴**: 햄버거 버튼 클릭으로 네비게이션 토글

### 반응형 기준 (TailwindCSS breakpoints)
- 모바일 기본값 → `md:` (768px) 태블릿 → `lg:` (1024px) 데스크탑

---

## 커밋 메시지 규칙

```
feat: 새로운 기능 추가
fix: 버그 수정
style: 스타일 변경 (기능 변경 없음)
refactor: 코드 리팩터링
docs: 문서 수정
chore: 빌드/설정 변경
```

예시: `feat: 프로젝트 카드 필터링 기능 추가`
