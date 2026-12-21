# CHAEWON LEE — Engineering Meets Technology

A bilingual portfolio combining engineering-based technical sales experience with ongoing AI and software learning.

## Project status

- Repository target: [Chaewon81/1-1-my_portfolio](https://github.com/Chaewon81/1-1-my_portfolio)
- GitHub username for repository cards: `Chaewon81` (configured in `js/script.js`)
- GitHub Pages: [https://chaewon81.github.io/1-1-my_portfolio/](https://chaewon81.github.io/1-1-my_portfolio/) (published; returned HTTP 200 during the deployment check).
- Contact form: validation and Formspree AJAX submission are implemented with endpoint `mzegjvyl`; a successful submission is documented in the Formspree screenshot below.
- Formspree submission screenshot: included below (email address masked).
- Desktop Hero, mobile view, and full-page interface screenshots are included below.

## Sections

Hero, About, Professional Experience, Career Highlights, Expertise, Projects, AI & Digital, GitHub, and Contact.

## Features

- English/Korean switching with saved preference
- Responsive mobile navigation and layouts
- Light/dark theme with saved preference and system color-scheme detection
- Smooth section navigation, scroll-to-top, and reveal animation
- GitHub repository cards, language filter, and loading/success/error/empty states
- Contact form validation and Formspree email delivery
- Hero typing effect with reduced-motion support

## Screenshots

### Portfolio hero — dark theme

![Portfolio Hero section in dark theme](images/portfolio-hero-dark.png)

### Mobile view

![Portfolio mobile screenshot](images/portfolio-mobile.png)

### Full-page capture

[Open or download the complete full-page screenshot](images/portfolio-full-page.png) (PNG, 800 × 16,384).

### Formspree submission confirmation

![Formspree submission confirmation with the email address hidden](images/formspree-confirmation.png)

The screenshot confirms a form submission reached Formspree. The recipient email is hidden for privacy.

## Technology

Plain HTML, CSS, and JavaScript. No framework or CSS library is used.

## Run locally

Open `index.html` with a local web server such as VS Code Live Server. GitHub API and Formspree requests need network access.

## Interaction and deployment notes

- The header gains its scrolled background after 60px.
- The scroll-to-top button appears after 300px.
- Section reveal uses an `IntersectionObserver` threshold of `0.2`.
- Responsive breakpoints are 768px and 1024px; base styles target mobile first.
- The site publishes from `main` at the repository root. Future pushes to `main` update the live site.
- Formspree endpoint `mzegjvyl` handles contact form submissions.

## 한국어 안내

엔지니어링 기반 기술영업 경력과 AI·소프트웨어 학습을 함께 소개하는 한·영 포트폴리오입니다. 순수 HTML, CSS, JavaScript로 제작했습니다.

영어/한국어 전환, 반응형 메뉴, 테마 저장과 시스템 테마 감지, GitHub 저장소 API와 언어 필터, 폼 검증과 Formspree AJAX 이메일 전송을 포함합니다. README에 다크 테마 Hero, 모바일 화면, 전체 페이지, 이메일 주소를 가린 Formspree 제출 확인 캡처와 스크롤 동작 기준을 기록했습니다. 사이트는 GitHub Pages에 배포되어 있습니다.




