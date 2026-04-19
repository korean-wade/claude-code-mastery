# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## 🌍 언어 및 커뮤니케이션 규칙

### 기본 원칙

- **기본 응답 언어**: 한국어
- **코드 주석**: 한국어로 작성
- **커밋 메시지**: 한국어로 작성
- **문서화**: 한국어로 작성
- **변수명/함수명**: 영어 (코드 표준 준수)

### 예시

```javascript
// 좋은 예: 영어 함수명, 한국어 주석
function calculateTotalPrice(items) {
  // 모든 항목의 가격을 합산합니다
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

---

## 📋 프로젝트 개요

**개발자 웹 이력서 포트폴리오** - HTML, CSS, JavaScript, TailwindCSS를 활용한 반응형 웹 포트폴리오 사이트

### 기술스택

- **마크업**: HTML5
- **스타일링**: CSS3, TailwindCSS
- **상호작용**: Vanilla JavaScript (ES6+)
- **빌드 도구**: npm (TailwindCSS CLI)

---

## 📁 프로젝트 구조

```
web-resume/
├── index.html              # 메인 페이지
├── package.json            # npm 의존성 및 스크립트
├── tailwind.config.js      # TailwindCSS 커스텀 설정
├── postcss.config.js       # PostCSS 설정
├── css/
│   ├── input.css          # Tailwind 입력 파일
│   ├── style.css          # 컴파일된 CSS (자동 생성)
│   └── custom.css         # 커스텀 스타일
├── js/
│   ├── main.js            # 메인 초기화 스크립트
│   ├── navigation.js      # 네비게이션 기능
│   └── animations.js      # 스크롤 애니메이션
└── assets/
    ├── images/            # 프로필, 프로젝트 이미지
    ├── icons/             # 아이콘 파일
    └── documents/         # PDF 이력서 등
```

### HTML 섹션 구성

1. **Header/Navigation** - 고정 네비게이션 바, 반응형 메뉴
2. **Hero Section** - 프로필, 자기소개, CTA 버튼
3. **About Section** - 경력 및 학력 정보
4. **Skills Section** - 기술스택 카드 (진행률 표시)
5. **Experience Section** - 경력 타임라인
6. **Projects Section** - 프로젝트 포트폴리오
7. **Contact Section** - 연락처 및 소셜 링크
8. **Footer** - 저작권 정보

---

## 🚀 개발 명령어

### 초기 설정

```bash
# npm 의존성 설치
npm install
```

### 개발 모드

```bash
# TailwindCSS 감시 모드 (CSS 실시간 컴파일)
npm run dev
```

### 프로덕션 빌드

```bash
# CSS 최소화
npm run build
```

---

## 🎨 개발 가이드라인

### HTML 마크업

- 시맨틱 HTML5 태그 사용 (`<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`)
- 접근성 고려 (`role`, `aria-label` 등)
- 반응형 이미지 (srcset 활용)

### CSS/TailwindCSS 스타일

- **우선순위**: TailwindCSS 유틸리티 클래스 > 커스텀 CSS
- 커스텀 스타일은 `css/custom.css`에 작성
- 색상, 간격, 폰트는 `tailwind.config.js`에서 중앙 집중식 관리
- 반응형: 모바일 우선 (sm, md, lg, xl breakpoint 사용)

### JavaScript 상호작용

- Vanilla JS 사용 (필요한 경우만 라이브러리 추가)
- Intersection Observer API로 스크롤 애니메이션 구현
- 이벤트 위임 패턴 활용
- DOM 조작 최소화 (성능 고려)

---

## 📝 코딩 컨벤션

### 파일명

- HTML: 소문자 + 하이픈 (예: `index.html`)
- CSS: 소문자 + 하이픈 (예: `style.css`, `custom.css`)
- JS: 소문자 + 하이픈 (예: `main.js`, `navigation.js`)

### 함수명

```javascript
function handleNavigation() { }      // camelCase
const smoothScroll = () => { }       // camelCase
```

### 클래스명

```html
<!-- Tailwind 유틸리티 클래스 우선 사용 -->
<div class="bg-gray-900 py-20 px-4">
  <!-- 커스텀 클래스가 필요한 경우만 추가 -->
  <div class="custom-hero">
</div>
```

---

## ✅ 주요 개발 체크리스트

### Phase 1: 기본 설정

- npm 의존성 설치
- TailwindCSS 개발 서버 실행

### Phase 2: 레이아웃 & 스타일

- HTML 마크업 작성 (모든 섹션)
- TailwindCSS 스타일 적용
- 모바일 반응형 테스트 (375px, 768px, 1024px)

### Phase 3: 상호작용

- 모바일 메뉴 토글
- 부드러운 스크롤 네비게이션
- 스크롤 애니메이션
- 활성 섹션 네비게이션 하이라이트

### Phase 4: 최적화 & 배포

- 이미지 최적화
- SEO 메타 태그
- 접근성 검사
- 성능 최적화 (Lighthouse)
- GitHub Pages/Netlify 배포

---

## 📌 주의사항

- 외부 라이브러리 추가 전 Vanilla JS로 구현 가능한지 검토
- 성능을 고려하여 필요한 애니메이션만 구현
- 모든 화면 크기에서 반응형 테스트 필수
- 접근성(a11y)을 개발 초기부터 고려

---

## 🔗 참고 자료

- [ROADMAP.md](./ROADMAP.md) - 단계별 개발 계획
- [README.md](./README.md) - 프로젝트 설명
- [TailwindCSS 문서](https://tailwindcss.com/docs)
- [MDN Web Docs](https://developer.mozilla.org/)

