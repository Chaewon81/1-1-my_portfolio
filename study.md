# 포트폴리오 미션 학습 노트

이 파일은 포트폴리오 미션을 진행하며 배운 내용을 정리하는 노트입니다. 각 단계를 공부할 때마다 핵심 개념, 코드의 역할, 직접 해 본 내용을 이어서 기록합니다.

## 미션 목표

HTML, CSS, JavaScript만 사용해 반응형 자기소개 웹사이트를 만듭니다. React, Vue, jQuery, Bootstrap, Tailwind CSS 같은 라이브러리나 프레임워크는 사용하지 않습니다.

완성할 사이트의 주요 영역:

- Hero: 첫 인사와 페이지 이동 버튼
- About: 자기소개
- Skills: 사용할 수 있는 기술 목록
- Projects: GitHub 저장소 목록
- Contact: 연락처와 문의 양식
- Footer: 저작권과 소셜 링크

### 과제 목표를 쉬운 말로 이해하기

이 과제의 목표는 웹사이트를 완성하는 데서 끝나지 않습니다. 내가 작성한 코드가 **사용자의 행동을 받아 화면을 바꾸는 과정**을 설명할 수 있어야 합니다. 이 기초가 다음에 배울 React의 컴포넌트와 상태 개념을 이해하는 데 도움이 됩니다.

#### 1. HTML: 왜 의미 있는 태그를 쓸까?

`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`는 각 내용의 역할을 이름으로 알려 주는 태그입니다. 예를 들어 `<nav>`는 메뉴, `<main>`은 페이지의 중심 내용이라는 뜻입니다. 페이지를 읽는 사람과 보조기술, 검색엔진이 내용 구조를 알아보기 쉽고, 코드를 고칠 때도 각 부분의 용도를 빠르게 찾을 수 있습니다.

태그를 고를 때는 “이 내용이 페이지에서 무슨 역할을 하는가?”를 먼저 생각합니다. 하나의 독립된 프로젝트 소개는 `<article>`, 여러 경력 카드를 묶는 영역은 `<section>`처럼 선택할 수 있습니다.

#### 2. CSS: Flexbox와 Grid는 언제 쓸까?

- **Flexbox**는 한 줄 또는 한 방향으로 요소를 정렬할 때 편합니다. 이 사이트에서는 헤더 안의 메뉴와 버튼, 연락처 링크를 나란히 정렬할 때 사용합니다.
- **Grid**는 행과 열을 함께 배치할 때 편합니다. About의 사진과 소개글, 여러 프로젝트 카드를 칸에 배치할 때 사용합니다.

쉽게 말해, 한 방향으로 정렬하면 Flexbox를 먼저 생각하고 카드처럼 행과 열을 만들면 Grid를 생각합니다.

#### 3. JavaScript: 버튼을 눌렀을 때 무슨 일이 일어날까?

`querySelector()`는 HTML에서 동작시킬 요소를 찾고, `addEventListener()`는 그 요소에서 클릭·입력·제출 같은 일이 일어날 때 함수를 실행하도록 연결합니다. HTML에 `onclick` 코드를 직접 넣지 않고 JS 파일에서 연결하면 화면 구조와 동작을 나누어 관리하기 쉽습니다.

예를 들어 메뉴 버튼을 누르면 JavaScript가 메뉴의 열림 상태를 바꾸고, CSS가 바뀐 상태에 맞춰 메뉴를 보여 줍니다.

#### 4. 화살표 함수, 구조분해, map/filter는 왜 쓸까?

- **화살표 함수**는 이벤트가 일어났을 때 실행할 동작을 짧게 작성하는 함수 문법입니다. 예: `button.addEventListener('click', () => { ... })`.
- **구조분해 할당**은 객체에서 필요한 값을 이름으로 꺼내는 문법입니다. 예: `({ name, language })`처럼 저장소의 이름과 언어를 바로 꺼낼 수 있습니다.
- **`map()`**은 배열의 각 항목을 다른 값으로 바꿔 새 배열을 만듭니다. 이 사이트는 GitHub 저장소 데이터를 프로젝트 카드로 바꿀 때 사용합니다.
- **`filter()`**는 조건에 맞는 항목만 골라 새 배열을 만듭니다. 이 사이트는 선택한 언어의 저장소만 남기거나 포크 저장소를 제외할 때 사용합니다.

#### 5. API 데이터는 어떻게 가져오고 화면에 보여 줄까?

GitHub에 저장소 목록을 요청하면 응답이 돌아오기까지 시간이 걸립니다. `fetch()`로 요청하고 `async`/`await`로 응답을 기다리며, `try`/`catch`로 성공과 실패를 나눕니다. 기다리는 동안은 로딩, 성공하면 카드, 실패하면 오류와 재시도, 결과가 없으면 빈 상태를 화면에 보여 줍니다.

#### 6. 하나의 기능은 이벤트 → 상태 → 화면 갱신으로 이어진다

이 흐름은 이 과제의 핵심입니다.

1. **이벤트:** 사용자가 언어 버튼을 클릭합니다.
2. **상태 변경:** JavaScript가 `STATE.language`를 `ko`로 바꿉니다.
3. **DOM 갱신:** 화면 문구와 페이지 언어 속성을 한국어로 바꿉니다.
4. **저장:** `localStorage`에 선택한 언어를 저장해 다음 방문에도 기억합니다.

GitHub 프로젝트도 같은 원리입니다. API 응답 이벤트가 발생하고 → 저장소 데이터를 상태에 담고 → 상태를 읽어 프로젝트 카드를 그립니다. React는 이런 이벤트·상태·화면 갱신 흐름을 더 체계적으로 다루는 도구이므로, 이 과제에서 원리를 먼저 익히는 것이 다음 학습의 준비가 됩니다.

## 학습 순서

- [x] 1. 프로젝트 파일 구조와 HTML 문서 뼈대
- [x] 2. 시맨틱 HTML, 링크, 이미지 대체 텍스트, 폼 레이블
- [x] 3. CSS 기본 스타일과 사용자 정의 속성
- [x] 4. Flexbox, Grid, 반응형 레이아웃 기초
- [x] 5. JavaScript 기초, DOM 선택과 이벤트 처리
- [x] 6. 모바일 메뉴, 부드러운 이동, 스크롤 버튼, 스크롤 헤더
- [x] 7. 다크 모드와 localStorage 저장
- [x] 8. Intersection Observer로 스크롤 애니메이션
- [x] 9. 문의 폼 유효성 검사
- [x] 10. GitHub API, fetch, async/await, 화면 상태 표시
- [x] 11. GitHub Pages 배포와 README 작성
- [x] 보너스: 언어 필터, 타자 효과, 실제 이메일 전송, 시스템 테마 감지

## 1단계: 프로젝트 구조와 HTML 시작

### 파일 구조

```text
my-portfolio/
├── index.html       # 웹 페이지의 내용과 구조
├── css/
│   └── style.css    # 색, 글꼴, 간격, 배치 등 모양
├── js/
│   └── script.js    # 메뉴나 버튼 같은 동작
├── images/          # 사진과 이미지 파일
└── study.md         # 학습한 내용 기록
```

HTML, CSS, JavaScript를 파일별로 나누면 각 파일의 역할을 찾고 수정하기 쉽습니다.

### HTML 문서 시작 부분

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
  <script src="js/script.js" defer></script>
</head>
```

- `<!doctype html>`: 브라우저에 HTML 문서임을 알립니다.
- `<html lang="en">`: 문서의 기본 언어가 영어라고 표시합니다.
- `<meta charset="UTF-8">`: 한글이 깨지지 않도록 문자 인코딩을 지정합니다.
- viewport 설정: 작은 화면에서도 화면 너비에 맞춰 표시되게 합니다.
- `<link>`: 별도 CSS 파일을 HTML에 연결합니다.
- `<script ... defer>`: JavaScript 파일을 연결하고, HTML을 읽은 뒤 실행하도록 합니다.

### `<head>`와 `<body>`의 차이

- `<head>`: 페이지 제목, 문자 인코딩, 화면 크기 설정, CSS 연결처럼 브라우저가 페이지를 표시하기 위해 참고하는 정보를 둡니다. 보통 페이지 본문처럼 화면에 보이지 않습니다.
- `<body>`: 방문자가 실제 화면에서 보는 제목, 메뉴, 문단, 사진, 폼 등을 둡니다.

```html
<head>
  <title>My Portfolio</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <h1>Hello!</h1>
</body>
```

`<link rel="stylesheet" href="css/style.css">`는 `css` 폴더의 `style.css`를 현재 HTML에 연결합니다. 이 태그는 `<body>`가 아니라 `<head>` 안에 둡니다.

JavaScript 파일은 다음처럼 `<head>`에서 연결할 수 있습니다.

```html
<script src="js/script.js" defer></script>
```

`src`는 JavaScript 파일의 경로이고, `defer`는 HTML 문서를 먼저 읽은 다음 스크립트를 실행하라는 뜻입니다. HTML 요소가 준비된 뒤 이벤트를 연결할 수 있어 편리합니다.

### 모바일 메뉴 버튼의 HTML

메뉴를 열고 닫는 버튼은 `<button>`으로 만들고, `aria-controls`로 조작할 메뉴를 가리킵니다. `aria-expanded`는 메뉴가 열렸는지 보조기술에 알려 주며, JavaScript에서 상태에 맞춰 값을 바꿉니다.

```html
<button
  id="menu-toggle"
  type="button"
  aria-expanded="false"
  aria-controls="site-nav"
>
  Menu
</button>

<nav id="site-nav" aria-label="Main navigation">
  <!-- navigation links -->
</nav>
```

버튼과 메뉴의 ID가 JavaScript에서 요소를 찾을 때 사용됩니다. 다음 단계에서 CSS로 모바일 화면에서만 버튼을 보이고 메뉴를 접은 뒤, JavaScript 이벤트로 열고 닫습니다.

### 버튼 클릭 이벤트로 메뉴 상태 바꾸기

```javascript
const menuToggle = document.querySelector('#menu-toggle');
const siteNav = document.querySelector('#site-nav');

menuToggle.addEventListener('click', () => {
  const isOpen = menuToggle.getAttribute('aria-expanded') === 'true';
  menuToggle.setAttribute('aria-expanded', String(!isOpen));
  siteNav.classList.toggle('active');
});
```

- `querySelector()`는 CSS 선택자와 일치하는 첫 HTML 요소를 찾습니다.
- `addEventListener('click', ...)`는 버튼 클릭 때 실행할 함수를 연결합니다.
- `getAttribute()`와 `setAttribute()`는 HTML 속성값을 읽고 바꿉니다.
- `classList.toggle('active')`는 `active` 클래스가 없으면 추가하고, 있으면 제거합니다.
- `!isOpen`은 현재 열림 상태를 반대로 바꿉니다. `String()`은 그 참/거짓 값을 HTML 속성에 넣을 문자열로 바꿉니다.

이 스크립트는 메뉴의 상태를 바꿉니다. 실제로 메뉴를 숨기거나 보이는 모양은 다음 CSS 규칙에서 정합니다.

### CSS로 모바일 메뉴 열고 닫기

데스크톱에서는 토글 버튼을 숨기고, 모바일 화면에서만 보이게 합니다. 모바일 메뉴는 기본적으로 숨긴 뒤 `active` 클래스가 있을 때 표시합니다.

```css
#menu-toggle {
  display: none;
}

@media (max-width: 768px) {
  #menu-toggle {
    display: block;
  }

  #site-nav {
    display: none;
    flex-direction: column;
    align-items: center;
  }

  #site-nav.active {
    display: flex;
  }
}
```

`display: none`은 요소를 숨기고, `display: flex`는 다시 표시하면서 Flexbox 배치를 적용합니다. JavaScript의 `classList.toggle('active')`와 CSS의 `#site-nav.active`가 연결되어 버튼을 누를 때 메뉴가 보이거나 숨겨집니다.

### 메뉴 링크를 누르면 모바일 메뉴 닫기

```javascript
siteNav.querySelectorAll('a').forEach((link) => {
  link.addEventListener('click', () => {
    siteNav.classList.remove('active');
    menuToggle.setAttribute('aria-expanded', 'false');
  });
});
```

- `querySelectorAll('a')`: 메뉴 안의 모든 링크를 찾습니다.
- `forEach()`: 찾은 링크들을 하나씩 반복합니다.
- 각 링크에 `click` 이벤트를 연결해 누르면 메뉴를 닫고 열림 상태도 `false`로 바꿉니다.

배열이나 요소 목록의 각 항목에 같은 처리를 할 때 `forEach()`를 쓸 수 있습니다.

### 섹션으로 부드럽게 스크롤하기

```css
html {
  scroll-behavior: smooth;
}
```

`html` 요소에 `scroll-behavior: smooth`를 적용하면 `href="#about"` 같은 내부 링크를 눌렀을 때 해당 섹션으로 부드럽게 이동합니다. 이 CSS는 JavaScript 이벤트 없이 브라우저의 기본 앵커 이동에 적용됩니다.

### 폼의 필수 입력과 이메일 형식

```html
<input id="name" name="name" type="text" required>
<input id="email" name="email" type="email" required>
<textarea id="message" name="message" required></textarea>
```

`required`는 해당 입력을 비워둔 채 제출하지 못하게 하는 HTML 기본 검사입니다. `type="email"`은 브라우저가 이메일 형식인지 검사하도록 합니다. 이 속성들만으로 빈 입력과 잘못된 이메일 주소를 먼저 막을 수 있으며, 미션에서 요구하는 입력칸 근처의 사용자 지정 오류 메시지는 JavaScript로 추가합니다.

### 사용자 지정 오류 메시지를 놓을 HTML

입력마다 오류를 표시할 자리를 만들고, 폼에 `novalidate`를 지정하면 제출 검사를 JavaScript에서 직접 제어할 수 있습니다.

```html
<form id="contact-form" novalidate>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required>
  <small id="email-error" class="error-message"></small>
  <p id="form-status" aria-live="polite"></p>
</form>
```

`novalidate`는 브라우저의 기본 팝업 검사를 끕니다. 필드에 `required`와 `type="email"`을 유지해 JavaScript에서 유효성을 확인할 수 있습니다. `<small>`은 입력 근처의 짧은 안내 문구, `aria-live="polite"`는 상태 메시지가 바뀌었을 때 보조기술에 알리는 용도입니다.

### 제출 이벤트에서 사용자 지정 유효성 검사

```javascript
contactForm.addEventListener('submit', (event) => {
  event.preventDefault();
  // 이전 오류 메시지를 비우고, 입력값을 검사합니다.
});
```

`submit` 이벤트는 폼의 Send 버튼을 누를 때 발생합니다. `event.preventDefault()`는 브라우저가 페이지를 새로고침하는 기본 제출 동작을 막습니다. 이후 JavaScript에서 `value.trim()`으로 공백을 제거한 입력값을 확인하고, 오류가 있으면 해당 `<small>`에 `textContent`로 메시지를 씁니다. 이메일은 `input.validity.typeMismatch`로 형식 오류를 확인할 수 있습니다.

### 시맨틱 태그와 섹션 링크

`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`처럼 의미가 있는 태그를 시맨틱 태그라고 합니다. 페이지의 각 영역이 어떤 역할을 하는지 브라우저와 사람에게 알려줍니다.

```html
<nav aria-label="Main navigation">
  <a href="#projects">Projects</a>
</nav>

<section id="projects">
  <h2>Projects</h2>
</section>
```

`href="#projects"`를 누르면 `id="projects"`인 요소로 이동합니다. 링크의 `#` 뒤 이름과 요소의 `id`가 같아야 합니다. `aria-label`은 화면 읽기 프로그램 사용자에게 메뉴의 목적을 알려줍니다.

### 현재 진행 상황

프로젝트 폴더와 `index.html`, `css/style.css`, `js/script.js`, `images/`가 준비되어 있습니다. `index.html`의 기본 문구는 영어로 바꾸었습니다. 현재 HTML에는 주요 섹션의 뼈대가 들어 있습니다.

## 2단계: 시맨틱 영역과 About 소개

### 주요 시맨틱 태그

- `<header>`: 페이지나 영역의 머리말입니다. 보통 로고와 메뉴가 들어갑니다.
- `<nav>`: 페이지 안팎으로 이동하는 메뉴 링크를 묶습니다.
- `<main>`: 페이지에서 가장 중요한 본문을 담습니다. 보통 한 페이지에 하나 둡니다.
- `<section>`: 하나의 주제를 묶습니다. 각 섹션에는 주제를 설명하는 제목이 있는 것이 좋습니다.
- `<article>`: 다른 곳과 분리해도 이해할 수 있는 독립 콘텐츠입니다. 개별 프로젝트 카드 등에 쓸 수 있습니다.
- `<footer>`: 페이지나 영역의 맺음말입니다. 저작권이나 관련 링크가 들어갈 수 있습니다.

시맨틱 태그는 기본적으로 화면 배치를 예쁘게 만들어 주지는 않습니다. 문서의 의미와 구조를 표현하며, CSS로 모양을 정합니다.

### About 섹션에 소개 추가하기

현재 `index.html`의 `<nav>`를 `<header>`로 감싸고, About 섹션에 본인에게 맞는 소개를 넣어 봅니다. 대괄호 안의 문구는 본인 내용으로 바꿉니다.

```html
<header>
  <nav aria-label="Main navigation">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section id="about">
  <h2>About Me</h2>
  <p>Hi, I'm [your name]. I'm learning web development.</p>
  <p>I enjoy [your interest], and I'm currently learning [a skill].</p>
</section>
```

`<h1>`은 페이지의 가장 큰 제목으로 보통 한 번 사용합니다. 섹션 제목에는 `<h2>`, 그 안의 하위 제목에는 `<h3>`처럼 순서를 지킵니다. 제목 태그는 글씨 크기만 바꾸려고 고르는 것이 아니라 내용의 계층을 나타냅니다.

### 지금 해 볼 것

1. `<nav>`를 `<header>` 안에 넣습니다.
2. About 섹션에 위 예시처럼 자기소개 두 문장을 영어로 작성합니다.
3. `[your name]`, `[your interest]`, `[a skill]`을 자신의 정보로 바꿉니다.

다음에는 Skills 섹션을 의미 있는 HTML 목록으로 만들고, 이미지에 `alt` 설명을 넣는 법을 배웁니다.

### Skills 목록 만들기

순서가 중요하지 않은 목록은 `<ul>`로 감싸고, 각 항목은 `<li>`로 작성합니다.

```html
<section id="skills">
  <h2>Skills</h2>
  <ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
  </ul>
</section>
```

현재 Skills 목록에 HTML, CSS, JavaScript를 넣었습니다. 배우는 중인 기술도 목록에 적어도 괜찮습니다.

### 이미지의 대체 텍스트 `alt`

`alt`는 이미지가 표시되지 않을 때나 화면 읽기 프로그램을 사용할 때 이미지의 의미를 전달하는 설명입니다. 이미지가 무엇을 보여주는지 짧고 구체적으로 씁니다.

```html
<img src="images/profile.jpg" alt="CHAEWON LEE smiling outdoors">
```

이 코드는 `images` 폴더의 `profile.jpg` 파일을 보여주며, `alt`에는 사진의 내용을 영어로 설명합니다. 실제 사진 파일 이름과 설명은 본인 이미지에 맞춰야 합니다.

이미지가 단순 장식이고 주변 내용만으로 충분히 이해된다면 `alt=""`로 표시할 수 있습니다. 미션의 자기소개 사진처럼 의미가 있는 이미지라면 설명을 넣습니다. 아직 사진을 준비하지 않았다면 `<img>` 코드는 추가하지 않아도 됩니다.

### 다음에 이어서 할 일

프로필 사진이 준비되면 `images/` 폴더에 넣고 About 섹션 안에 이미지를 추가합니다. 그다음 Contact 폼의 `<label>`과 입력 칸 연결을 배웁니다.

### Contact 폼과 `<label>` 연결

폼 입력마다 설명 태그 `<label>`을 연결합니다. `for` 값과 입력 요소의 `id` 값이 같아야 연결됩니다.

```html
<label for="email">Email</label>
<input id="email" name="email" type="email">
```

- `label`: 입력 칸에 어떤 정보를 적는지 설명합니다.
- `for="email"`와 `id="email"`: 두 값을 맞춰 라벨과 입력 칸을 연결합니다.
- `name="email"`: 폼 데이터를 보낼 때 사용할 필드 이름입니다.
- `type="email"`: 이메일 형식 입력에 알맞은 입력 칸을 만듭니다.
- `<textarea>`: 여러 줄 메시지를 입력할 때 사용합니다.
- `type="submit"`: 폼 제출 버튼을 만듭니다.

현재 Contact 섹션에 이름, 이메일, 메시지 입력칸과 전송 버튼을 추가했습니다. 지금은 입력 UI만 만든 상태이며, 필수 입력 검사, 오류 메시지, 제출 동작은 JavaScript 단계에서 구현합니다.

### HTML 구조 확인: `<body>` 안에 페이지 내용 두기

`<head>`에는 페이지 정보와 CSS/JavaScript 연결을 두고, 화면에 보이는 모든 내용은 `<body>` 안에 둡니다. `</head>` 다음에 `<body>`를 열고, 페이지 내용이 끝난 뒤 `</body>`를 닫습니다.

```html
</head>
<body>
  <header>...</header>
  <main>...</main>
  <footer>...</footer>
</body>
</html>
```

저장한 현재 `index.html`에서는 `<body>` 여는 태그가 빠져 있습니다. `</head>` 바로 다음 줄에 `<body>`를 추가하면 아래쪽의 기존 `</body>`와 짝이 맞습니다.

## 진행 메모

- `index.html`의 `lang`과 보이는 문구를 영어로 설정했습니다.
- About, Skills, Contact 섹션에 내용을 추가했습니다.
- About 사진에 설명이 있는 `alt` 속성을 넣었습니다.
- 메뉴와 섹션 링크는 `href="#..."`와 동일한 `id`를 사용합니다.
- HTML 문서에서 화면 내용은 반드시 `<body>` 안에 둡니다.

## 3단계: CSS 연결과 첫 스타일

### CSS 파일 연결 확인

CSS 파일을 HTML의 `<head>`에서 연결합니다.

```html
<link rel="stylesheet" href="css/style.css">
```

`href` 경로는 `index.html`이 있는 위치에서 시작합니다. 이 경우 `css` 폴더 안의 `style.css` 파일을 가리킵니다. `<title>My Portfolio</title>`은 브라우저 탭에 표시되고, `<body>` 안의 내용은 페이지 본문에 표시됩니다.

### CSS 규칙의 모양

CSS 규칙은 대상을 고르는 선택자와 적용할 속성/값으로 이루어집니다.

```css
body {
  color: #222222;
  background-color: #f4f6f8;
}
```

- `body`: 스타일을 적용할 대상(선택자)
- `color`: 글자색 속성
- `#222222`: 글자색 값
- `background-color`: 배경색 속성
- `{ }`: 이 선택자에 적용할 스타일을 묶습니다.

`css/style.css`에 기본 스타일을 작성하면 페이지 전체의 글꼴, 글자색, 배경색을 정할 수 있습니다. 이후 `header`, `section`, 버튼 등 특정 부분의 모양을 별도 선택자로 꾸밉니다.

### Flexbox로 메뉴를 가로 배치하기

기본적으로 링크는 문서 흐름에 따라 배치됩니다. 메뉴를 가로로 정렬하고 항목 사이 간격을 주려면 메뉴 요소를 Flexbox 컨테이너로 만들 수 있습니다.

```css
nav {
  display: flex;
  justify-content: center;
  gap: 24px;
  padding: 16px;
}
```

- `display: flex`: `nav`의 자식 링크를 Flexbox로 배치합니다.
- `justify-content: center`: 링크들을 가로 방향 가운데로 모읍니다.
- `gap: 24px`: 링크 사이에 24px 간격을 둡니다.
- `padding: 16px`: 메뉴 안쪽에 여백을 둡니다.

Flexbox는 한 방향(가로 또는 세로)으로 요소를 정렬할 때 편리합니다. 나중에 Projects처럼 카드가 여러 열로 놓이는 배치에는 Grid를 배웁니다.

### 본문 폭과 섹션 여백

내용이 화면 양 끝에 붙지 않도록 `main`의 폭을 제한하고 가운데에 놓을 수 있습니다.

```css
main {
  width: 90%;
  max-width: 960px;
  margin: 0 auto;
}

section {
  padding: 48px 0;
}
```

- `width: 90%`: 부모 너비의 90%를 사용합니다.
- `max-width: 960px`: 넓은 화면에서도 본문이 960px보다 넓어지지 않게 합니다.
- `margin: 0 auto`: 위아래 바깥 여백은 0, 좌우 바깥 여백은 자동으로 계산해 가운데에 둡니다.
- `padding: 48px 0`: 섹션 안쪽의 위아래에 48px 여백을 주고 좌우 여백은 0으로 둡니다.

`margin`은 요소 바깥쪽 여백, `padding`은 요소 안쪽 여백입니다. 두 값은 요소 사이 거리와 내부 공간을 조절합니다.

### CSS 사용자 정의 속성으로 색상 관리하기

반복해서 쓸 색상을 `:root`에 변수처럼 저장하고 `var()`로 가져올 수 있습니다.

```css
:root {
  --color-text: #222222;
  --color-background: #f4f6f8;
  --color-accent: #2563eb;
}

body {
  color: var(--color-text);
  background-color: var(--color-background);
}
```

- 사용자 정의 속성 이름은 `--`로 시작합니다.
- `:root`는 문서 전체에서 사용할 값을 선언하는 곳으로 자주 씁니다.
- `var(--color-text)`처럼 `var()` 안에 변수 이름을 넣어 사용합니다.

테마 색상을 한 곳에서 바꾸기 쉬워지고, 나중에 `[data-theme="dark"]`에 같은 변수 이름의 다른 값을 지정해 다크 모드를 만들 수 있습니다.

### About 사진 크기 조정하기

특정 영역 안에 있는 이미지만 선택하려면 영역의 ID와 `img`를 함께 선택할 수 있습니다.

```css
#about img {
  width: 180px;
  height: 220px;
  object-fit: cover;
  border-radius: 8px;
}
```

- `#about img`: `id="about"`인 요소 안에 있는 이미지 선택자입니다. CSS에서 ID는 `#`으로 표시합니다.
- `width`, `height`: 이미지가 차지할 너비와 높이입니다.
- `object-fit: cover`: 정해진 크기에 맞추되 이미지 비율을 유지하며 넘치는 부분을 잘라냅니다.
- `border-radius`: 모서리를 둥글게 합니다.

사진을 원형으로 보이고 싶다면 `border-radius: 50%`를 사용할 수 있습니다. 원형 사진은 너비와 높이를 같게 지정하는 것이 일반적입니다.

사진이 너무 크면 `width`와 `height` 값을 낮춥니다. 예를 들어 `120px` 너비, `150px` 높이로 줄일 수 있습니다. 단위 `px`는 화면의 픽셀 크기를 뜻합니다.

### 메뉴 링크 hover 효과와 transition

마우스를 올렸을 때(`:hover`) 메뉴 링크를 살짝 투명하게 만들고, `transition`으로 변화를 부드럽게 합니다.

```css
nav a {
  color: var(--color-accent);
  text-decoration: none;
  transition: opacity 0.2s ease;
}

nav a:hover {
  opacity: 0.7;
}
```

- `nav a`: `nav` 안에 있는 링크들을 선택합니다.
- `:hover`: 마우스 포인터가 요소 위에 있을 때 적용합니다.
- `opacity: 0.7`: 링크를 약간 투명하게 보이게 합니다.
- `transition`: 값이 바뀔 때 한순간에 바뀌지 않고 지정한 시간 동안 부드럽게 변하도록 합니다.

### 미디어 쿼리로 작은 화면 조정하기

미디어 쿼리는 화면 너비 같은 조건에 따라 다른 CSS를 적용합니다.

```css
@media (max-width: 768px) {
  nav {
    gap: 12px;
    flex-wrap: wrap;
  }

  section {
    padding: 32px 0;
  }
}
```

`max-width: 768px`는 화면 너비가 768px 이하일 때 안쪽 규칙을 적용하라는 뜻입니다. `flex-wrap: wrap`은 메뉴 항목이 한 줄에 다 들어가지 않으면 다음 줄로 보내고, 섹션의 세로 여백도 줄여 작은 화면에 맞춥니다. 미션에서는 모바일/태블릿 기준으로 768px, 데스크톱 기준으로 1024px을 제안합니다.

### 프로젝트 카드의 HTML 구조

프로젝트 하나는 제목과 설명만으로도 독립적으로 이해되는 콘텐츠이므로 `<article>`로 표현할 수 있습니다. 여러 카드를 묶는 바깥 요소에는 CSS에서 선택할 수 있도록 `class`를 붙입니다.

```html
<section id="projects">
  <h2>Projects</h2>
  <div class="project-grid">
    <article class="project-card">
      <h3>Project One</h3>
      <p>A short description of my project.</p>
    </article>
  </div>
</section>
```

`class="project-card"`는 비슷한 역할의 카드 여러 개에 같은 스타일을 적용할 때 사용합니다. CSS에서는 `.project-card`처럼 클래스 이름 앞에 점을 붙여 선택합니다. 위 제목과 설명은 실제 프로젝트 내용으로 교체할 임시 문구입니다.

### CSS Grid로 프로젝트 카드 배치하기

여러 카드를 행과 열로 배치하려면 Grid를 사용할 수 있습니다.

```css
.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 24px;
}

.project-card {
  padding: 24px;
  background-color: #ffffff;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgb(0 0 0 / 10%);
}
```

- `display: grid`: 이 요소를 Grid 컨테이너로 만듭니다.
- `minmax(220px, 1fr)`: 각 열은 최소 220px이며, 남은 공간을 나눠 가질 수 있습니다.
- `auto-fit`: 가능한 열을 자동으로 채워 화면 너비에 맞춥니다.
- `gap`: 행과 열 사이의 간격입니다.

Flexbox는 주로 한 방향 정렬, Grid는 행과 열이 있는 카드 배치에 편리합니다. `auto-fit`과 `minmax()`를 사용하면 화면 크기에 맞춰 카드 열 수가 바뀝니다.

프로젝트 카드에 hover 효과와 transition을 더할 수 있습니다.

```css
.project-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.project-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 8px 20px rgb(0 0 0 / 15%);
}
```

`:hover`일 때 카드를 위로 4px 이동하고 그림자를 조금 진하게 합니다. `transition`은 두 스타일이 바뀌는 과정을 부드럽게 보여줍니다.

## 다음에 이어서 기록할 내용

### Contact 폼과 오류 메시지 스타일

```css
form {
  display: grid;
  gap: 8px;
  max-width: 500px;
}

input,
textarea {
  width: 100%;
  box-sizing: border-box;
  padding: 12px;
  font: inherit;
}

.error-message {
  color: #b91c1c;
  min-height: 1.2em;
}
```

Grid는 폼 항목을 세로로 쌓고 `gap`은 항목 사이 간격을 둡니다. `box-sizing: border-box`는 입력칸의 지정 너비 안에 padding과 테두리를 포함합니다. `min-height`가 있어 오류가 없을 때도 주변 간격이 크게 흔들리지 않습니다.

### Scroll to top 버튼의 HTML

페이지 아래쪽에서 위로 이동하는 버튼을 `main` 뒤, `footer` 앞에 둡니다.

```html
<button id="scroll-top" type="button" aria-label="Scroll to top">
  Back to top
</button>
```

버튼의 ID는 JavaScript와 CSS에서 찾을 때 사용하고, `type="button"`은 폼 제출 버튼으로 오해되지 않게 합니다. `aria-label`은 버튼의 목적을 보조기술에 알려줍니다. 다음 단계에서 300px 아래로 스크롤했을 때만 버튼을 보이게 하고, 누르면 맨 위로 부드럽게 이동시킵니다.

버튼을 화면 오른쪽 아래에 고정하고, 기본 상태에서는 숨길 수 있습니다.

```css
#scroll-top {
  display: none;
  position: fixed;
  right: 24px;
  bottom: 24px;
}

#scroll-top.visible {
  display: block;
}
```

`position: fixed`는 페이지를 스크롤해도 버튼을 화면에 고정합니다. `visible` 클래스가 붙었을 때만 표시되도록 해 두고, JavaScript가 스크롤 위치에 따라 클래스를 추가하거나 제거합니다.

```javascript
const scrollTopButton = document.querySelector('#scroll-top');

window.addEventListener('scroll', () => {
  if (window.scrollY > 300) {
    scrollTopButton.classList.add('visible');
  } else {
    scrollTopButton.classList.remove('visible');
  }
});

scrollTopButton.addEventListener('click', () => {
  window.scrollTo({ top: 0, behavior: 'smooth' });
});
```

`window.scrollY`는 현재 페이지의 위쪽에서 얼마나 스크롤했는지 픽셀로 나타냅니다. `scroll` 이벤트에서 300px 초과인지 확인해 CSS 클래스 표시를 바꾸고, 클릭하면 맨 위까지 부드럽게 이동합니다.

### 스크롤 위치에 따라 헤더 배경 바꾸기

```javascript
const siteHeader = document.querySelector('header');

window.addEventListener('scroll', () => {
  if (window.scrollY > 60) {
    siteHeader.classList.add('scrolled');
  } else {
    siteHeader.classList.remove('scrolled');
  }
});
```

헤더를 `position: sticky`로 화면 위에 붙이고 `scrolled` 클래스에 배경색을 지정하면, 스크롤할 때 고정 메뉴의 배경이 바뀝니다. 현재 스크롤 위치는 `scrollTop`과 같은 `window.scrollY`로 확인합니다.

```css
header {
  position: sticky;
  top: 0;
  z-index: 10;
  transition: background-color 0.2s ease, box-shadow 0.2s ease;
}

header.scrolled {
  background-color: var(--color-background);
  box-shadow: 0 2px 8px rgb(0 0 0 / 10%);
}
```

## 오늘의 진행 정리

### 구현한 내용

- 영어 포트폴리오 HTML 구조와 About, Skills, Projects, Contact, Footer 영역
- 프로필 이미지의 `alt` 설명과 Skills 목록
- 이름, 이메일, 메시지 입력칸 및 입력칸별 오류 문구 자리
- CSS 연결, 색상 사용자 정의 속성, 기본 글꼴/색상/여백
- Flexbox 메뉴, 반응형 미디어 쿼리, Grid 프로젝트 카드
- 메뉴 링크와 카드 hover 효과 및 transition
- 모바일 메뉴 열기/닫기, 메뉴 선택 후 닫기
- 부드러운 앵커 이동, Scroll to top 버튼 표시/동작
- 60px 이상 스크롤할 때 헤더 배경을 바꾸는 코드
- 폼 필수 입력/이메일 검사와 성공 메시지 표시

### 다음에 확인할 내용

현재 HTML, CSS, JavaScript 파일에는 위 기능의 코드가 들어 있습니다. 다음 학습 때 폼 오류 메시지, Scroll to top, 스크롤 헤더가 브라우저에서 기대대로 동작하는지 하나씩 확인합니다. Contact 폼의 성공 메시지는 현재 화면 예시이며 이메일을 실제로 보내지는 않습니다.

### 남은 미션

1. 다크 모드와 localStorage 저장
2. Intersection Observer 스크롤 애니메이션
3. GitHub API에서 실제 저장소 목록 불러오기와 로딩/성공/오류/빈 상태 표시
4. README 작성 및 GitHub Pages 배포
5. 보너스 과제는 기본 기능 완료 뒤 선택: 프로젝트 언어 필터, 타자 효과, 실제 이메일 전송, 시스템 테마 감지

## 전문 포트폴리오 확장 진행

### 1단계: Hero와 About 콘텐츠

- Hero를 기술영업, 엔지니어링, AI·디지털 전환을 아우르는 소개로 바꿨습니다.
- About에 제공된 약 20년 경력 요약을 영어 기본 문구로 넣었습니다.
- Header 메뉴를 최종 섹션 이름으로 바꾸고, 각 메뉴와 문구에 `data-i18n` 키를 시작했습니다.
- `data-i18n`은 JavaScript의 한·영 번역 데이터와 연결하기 위한 표시입니다. 언어 전환 동작은 아직 구현하지 않았습니다.
- 다음 작업은 Experience/Career Highlights와 Expertise 영역을 추가해 현재 메뉴의 이동 대상을 완성하는 것입니다.

### 2단계: Experience, Career Highlights, Expertise

- Experience에 산업설비 기술영업, 엔지니어링·프로젝트 조정, 극저온·수소 기술을 구분해 추가했습니다.
- Career Highlights에 Duqm 납기 대응, 중국 EPC/End User 협의, 압축기 패키지 AFC 검토, 수소 설비 투자 검토, 극저온 고압 기화기 개발 관련 사례를 넣었습니다.
- Expertise를 Engineering, Technical Sales, Project Management, Digital Skills 네 그룹으로 구성했습니다.
- Digital Skills는 Professional, Learning, Exploring으로 구분했습니다. 사례의 구체적인 결과나 수치는 확인 전까지 추가하지 않습니다.
- 보너스 과제 네 가지도 진행하기로 했습니다: 프로젝트 언어 필터, Hero 타자 효과, 실제 이메일 전송, 시스템 테마 감지.

### 3단계: Projects, AI & Digital, GitHub 구조

- Projects에 경력 경험 2개와 학습 프로젝트 2개를 추가했습니다. 분석/자동화 사례는 아직 완성품이라고 주장하지 않고 Learning Project로 표시합니다.
- AI & Digital 섹션에는 AI Codyssey, AI 보조 업무 흐름 탐색, Heatlink 아이디어를 서로 다른 상태로 넣었습니다.
- GitHub 섹션에 저장소 필터, API 상태 메시지, 재시도 버튼, 카드 컨테이너를 추가했습니다. API 호출 자체는 다음 기능 단계에서 구현합니다.
- 원본 미션 요구사항을 `PORTFOLIO_PLAN.md`의 Mission 1-1 requirement audit 표로 대조했습니다. API, 테마 저장, 스크롤 애니메이션, 1024px 레이아웃, 실제 전송, 보너스 네 기능, README/배포가 아직 남아 있습니다.

### 4단계: 한·영 전환과 반응형 카드 스타일

- EN/KR 버튼으로 영어와 한국어를 바꾸고 언어 선택을 `localStorage`에 저장했습니다.
- HTML의 136개 번역 키가 모두 한국어 사전에 연결되는지 정적으로 확인했습니다.
- 이미지 대체 문구와 메뉴·필터의 접근성 이름도 언어 전환 대상에 포함했습니다.
- 폼 오류와 제출 상태 문구도 선택 언어로 표시되며, 실제 이메일은 아직 전송하지 않는다고 안내합니다.
- 콘텐츠 카드와 버튼 스타일을 CSS 변수로 통일하고, 1024px 및 768px 미디어 쿼리를 추가했습니다. 브라우저에서 각 화면 크기와 기능을 검토하는 일은 남아 있습니다.

### 5단계: 다크 모드와 시스템 테마

- `data-theme="dark"`일 때 CSS 변수 값을 바꿔 전체 색상을 전환합니다.
- 다크 모드 버튼을 누르면 테마 상태와 `aria-pressed` 값이 함께 바뀝니다.
- 직접 고른 테마는 `localStorage`에 저장하고 다시 방문할 때 복원합니다.
- 저장된 선택이 없으면 `prefers-color-scheme`에 따라 시스템 테마를 사용하고, 시스템 설정 변경도 감지합니다.

### 6단계: 스크롤 애니메이션

- 주요 섹션에 `data-reveal` 표시를 붙였습니다.
- `IntersectionObserver`가 섹션의 20% 이상이 화면에 들어오는 순간 `is-visible` 클래스를 추가합니다.
- CSS의 opacity와 위치 변화가 섹션을 부드럽게 드러냅니다.
- `prefers-reduced-motion` 설정을 선택한 사용자는 애니메이션 없이 내용을 바로 볼 수 있습니다.

### 7단계: 미션 요구사항 대조

- GitHub 저장소 UI를 Projects 섹션 안의 GitHub 하위 영역으로 두어 미션의 API 표시 위치 요구를 맞췄습니다.
- 기본 스타일은 모바일 화면을 먼저 구성하고, 769px과 1025px에서 넓은 화면용 배치를 추가합니다.
- 새로 추가한 상태: 언어 저장, 테마 저장/시스템 감지, 섹션 reveal.
- GitHub fetch의 로딩/성공/오류/빈 상태, 보너스 언어 필터와 타자 효과, Formspree 이메일 전송, README와 배포를 완료했습니다.

### 8단계: GitHub API, 프로젝트 필터, Hero 타자 효과

- GitHub API 요청은 공개 사용자 저장소 endpoint를 사용하며, 계정명은 `script.js`의 `githubUsername` 설정값으로 둡니다.
- `fetch`, `async`/`await`, `try`/`catch`로 API 데이터를 받고, 실패 시 재시도 버튼을 표시합니다.
- `map()`으로 카드 DOM을 만들고 `filter()`로 언어에 맞는 저장소만 보여줍니다. 외부 데이터는 `innerHTML`로 삽입하지 않고 `textContent`로 출력합니다.
- 상태 화면은 로딩, 성공, 오류/요청 제한, 빈 결과로 나뉩니다.
- Hero 타자 효과는 현재 언어 문장을 한 글자씩 보여줍니다. `prefers-reduced-motion` 설정에서는 문장을 즉시 표시합니다.
- GitHub API는 인증 없는 호출이 시간당 60회 제한이므로 빠르게 반복 새로고침하지 않습니다.

### 9단계: Formspree 전송 연결 준비

- 폼은 `fetch()`와 `FormData`를 사용해 Formspree endpoint로 POST하도록 구성했습니다.
- Form ID가 `YOUR_FORM_ID`인 동안에는 실제 요청을 보내지 않고 설정 안내를 표시합니다.
- endpoint가 설정되면 전송 중에는 버튼을 잠그고 `aria-busy`를 표시하며, 성공/실패 상태를 선택 언어로 안내합니다.
- Formspree endpoint는 대시보드에서 발급받는 공개 form ID가 필요합니다. 개인 계정 비밀번호나 비공개 인증 토큰은 브라우저 코드에 넣지 않습니다.

### 10단계: README와 공개 준비

- `README.md`에 프로젝트 소개, 기술, 실행 방법, 기능, 설정 전 확인사항을 작성했습니다.
- GitHub username과 Formspree Form ID는 실제 연동에 필요한 설정값으로 남아 있습니다.
- 현재 작업 폴더에는 Git remote가 연결되어 있지 않습니다. GitHub Pages 배포에는 저장소와 remote 연결이 필요합니다.
- 배포 후에는 실제 URL과 데스크톱/모바일/다크 테마 스크린샷을 README에 추가합니다.

### 상태 변경 후 화면 갱신 흐름

1. 언어 버튼 클릭 → `currentLanguage` 변경 → 문구, alt, aria-label, `html lang` 갱신 → 선택값 저장.
2. 테마 버튼 클릭 → `data-theme` 변경 → CSS 색상과 `aria-pressed` 갱신 → 선택값 저장.
3. 폼 제출 → `preventDefault()` → 입력 상태 확인 → 오류 또는 안내 문구 갱신.
4. 스크롤 → 현재 위치 확인 → 헤더와 위로 가기 버튼의 클래스 변경.

### Current completion status — 2026-12-21

- The portfolio now contains the bilingual professional sections and the four bonus-task implementations: repository language filtering, Hero typing, Formspree email flow, and system-theme detection.
- The GitHub username is set to `Chaewon81`; the supplied repository URL is recorded in `README.md`.
- AFC is described as Air Fin Cooler (air-cooled heat exchanger).
- A static consistency check found 140 unique HTML translation keys and no missing Korean dictionary entries.
- At that point, Formspree setup, screenshots, and GitHub Pages deployment were still pending. Later notes below record their completion.

### Contact option update

The contact form now validates the three fields, then opens a prefilled `mailto:` draft in the visitor's email app. It does not send email by itself. Set `publicContactEmail` in `js/script.js` to the address that should receive inquiries; until then, the form shows a clear setup message.

Note: the mailto: option does not send a message automatically. If the mission bonus requires server-side or service-based delivery, a mail service integration would still be needed.

### Formspree connection update

The form now posts to the Formspree endpoint supplied by the owner (`https://formspree.io/f/mzegjvyl`) with `fetch()` and `FormData`. It displays loading, success, and error status messages. The owner supplied a Formspree confirmation screenshot showing a submission was received. Its email address is masked in the copy used by the portfolio.

### README screenshots

- Added a desktop Hero screenshot in the dark theme and a Formspree submission confirmation screenshot.
- Masked the email address in the Formspree screenshot before linking it from README.
- Mobile and full-page screenshots remain for a later browser review.

### Mobile and full-page screenshots linked

- Linked `images/portfolio-mobile.png` for the mobile layout.
- Linked `images/portfolio-full-page.png` as a full-page PNG download because the tall image is easier to view separately.
- Kept the existing desktop Hero and privacy-redacted Formspree confirmation screenshots in the README.

### GitHub Pages deployment completed

- Initialized the local `my-portfolio` folder as a Git repository and connected `origin` to `Chaewon81/1-1-my_portfolio`.
- Committed the portfolio files and pushed the `main` branch. The commit author uses the account's GitHub noreply email.
- Enabled GitHub Pages from `main` at `/` using the saved GitHub credential without printing the token.
- The site URL returned HTTP 200 and the page title marker was present during the deployment check: `https://chaewon81.github.io/1-1-my_portfolio/`.



### Final mission audit corrections

- Converted the base CSS rules to mobile-first, with layout enhancements at 769px and the full desktop navigation at 1025px (the mission's 768px and 1024px breakpoints).
- Added the required Skills anchor while keeping the visible section title as Expertise.
- Added a GitHub social link in the Footer and made the scrolled header use the surface background color.
- Added root CSS variables for the base font and spacing tokens.
- Rendered GitHub cards from an escaped template literal and kept repository links restricted to HTTPS `github.com` URLs.
- Documented the 60px header, 300px scroll-to-top, and 0.2 reveal thresholds in README.

### 평가 피드백 반영: 폼, 상태 관리, 파일 연결

이 아래 내용은 앞의 초기 계획에 남아 있는 완료 전 설명을 현재 코드에 맞춰 보충합니다.

#### 폼을 입력하는 동안 오류 확인

- `blur` 이벤트는 입력 칸에서 다른 곳으로 이동할 때 실행합니다. 이때 이름·이메일·메시지 중 해당 칸을 검사해 필요한 오류를 보여줍니다.
- 오류가 보이는 상태에서 `input` 이벤트가 일어나면 값이 유효한지 다시 검사합니다. 고친 값이 유효하면 오류를 지우고, 여전히 틀렸으면 알맞은 안내를 유지합니다.
- 제출 시에도 세 칸을 다시 검사합니다. 모두 유효할 때만 Formspree로 전송하고, 전송 중·성공·실패 상태를 화면에 표시합니다.

#### `addEventListener()`를 사용하는 이유

HTML에는 `onclick="..."` 같은 JavaScript를 넣지 않고, `script.js`에서 `addEventListener()`로 동작을 연결합니다. 그러면 화면 구조(HTML)와 동작(JavaScript)을 따로 읽고 고칠 수 있고, 같은 이벤트에 필요한 동작도 코드에서 찾기 쉽습니다.

항상 이벤트 위임을 사용하는 것은 아닙니다. 언어 버튼과 메뉴처럼 처음부터 존재하는 요소에는 각각 이벤트를 연결합니다. GitHub 언어 필터 버튼은 API 데이터를 받은 뒤 새로 만들어지므로, 필터 버튼을 그릴 때 각 버튼에 클릭 이벤트를 연결합니다.

#### `STATE` 객체

`STATE`는 여러 화면 기능이 함께 쓰는 현재 값을 모아 둡니다. 지금은 선택 언어, GitHub 저장소 배열, 선택된 언어 필터, 저장소 데이터 로딩 완료 여부를 담습니다.

```js
const STATE = {
  language: 'en',
  githubRepositories: [],
  activeRepositoryLanguage: 'all',
  githubDataLoaded: false
};
```

값의 이름과 쓰임을 한곳에서 찾을 수 있어, 상태가 늘어날 때 흩어진 전역 변수를 추적하기 쉽습니다. 이벤트가 상태를 바꾸면 화면 렌더 함수가 그 값을 읽어 표시를 갱신합니다.

#### 파일이 서로 연결되는 방법

- `index.html`은 `css/style.css`를 `<link>`로 불러와 화면 모양을 적용하고, `<script src="js/script.js" defer>`로 동작 코드를 연결합니다.
- `style.css`는 HTML의 요소, 클래스, ID와 `data-theme` 같은 속성을 선택해 색과 배치를 정합니다.
- `script.js`는 DOM 요소를 선택하고 이벤트를 연결하며, 버튼 조작이나 API 결과에 따라 텍스트·클래스·속성을 바꿉니다.
- `study.md`는 이 구조와 기능을 배우며 이해한 내용을 기록합니다.

#### 시맨틱 태그와 CSS 선택

- `<header>`는 페이지 머리말, `<nav>`는 이동 링크, `<main>`은 중심 콘텐츠, `<section>`은 주제별 영역, `<footer>`는 끝부분 정보를 나타냅니다.
- `<article>`은 주변 섹션과 별개로 읽을 수 있는 카드형 콘텐츠에 사용합니다. 이 포트폴리오에서는 경력·프로젝트 카드를 각각 하나의 독립된 항목으로 표시합니다.
- Flexbox는 한 방향 정렬에 사용합니다. 헤더의 가로 항목, 버튼 모음, 연락처 링크가 예입니다.
- Grid는 행과 열을 함께 구성할 때 사용합니다. About 사진과 소개글, 경력·전문성·프로젝트 카드가 예입니다.
- `:root`에 둔 `--color-text`, `--space-md`, `--font-body` 같은 CSS 변수는 `color: var(--color-text)` 또는 `gap: var(--space-md)`처럼 여러 곳에서 재사용합니다. 테마 색은 `data-theme="dark"`에서 변수 값을 바꿉니다.

#### 화면 상태와 데이터 흐름

1. **언어:** 버튼 클릭 → `STATE.language` 변경 → 문구와 접근성 레이블 및 `html lang` 변경 → 선택 언어를 `localStorage`에 저장.
2. **테마:** 페이지 시작 시 저장된 테마가 있으면 복원하고, 없으면 기기 설정을 적용 → 버튼 클릭 시 `data-theme`와 `aria-pressed` 갱신 → 사용자가 고른 값을 저장.
3. **메뉴:** 메뉴 버튼 클릭 → `aria-expanded`와 `active` 클래스 전환 → 메뉴 링크 선택 시 메뉴를 닫고 `aria-expanded=false`로 변경.
4. **스크롤:** 60px 초과면 헤더에 `scrolled`, 300px 초과면 위로 가기 버튼에 `visible` 클래스를 적용. IntersectionObserver는 섹션이 화면에 20% 보이면 reveal 클래스를 적용합니다.
5. **GitHub:** fetch 시작 → 로딩 표시 → 응답 성공이면 포크를 제외해 `STATE`에 저장 → `map()`으로 카드 생성 → 언어 선택 때 `filter()`로 표시 대상을 정함. 요청 실패면 오류 또는 요청 제한 메시지와 재시도를 보이고, 배열이 비면 빈 상태를 보여 줍니다.
6. **폼:** blur/submit에서 검사 → 오류가 있으면 각 필드 아래 문구 표시 → 유효하면 전송 중 상태 → Formspree 성공/실패에 따라 상태 문구 갱신.

#### 반응형 및 모바일 퍼스트

- 기본 CSS는 좁은 화면에서 읽기 쉬운 한 열 배치와 접힌 메뉴를 먼저 정합니다.
- 769px부터 About 영역을 사진과 글의 열로 배치하고, 카드의 열 구성을 넓은 화면에 맞춥니다.
- 1025px부터 햄버거 버튼을 감추고 전체 가로 내비게이션을 표시합니다.
- 작은 화면에 필요한 한 열 배치를 기본으로 두고 화면이 넓을 때만 열과 가로 메뉴 규칙을 더합니다. 작은 화면 첫 렌더에서 데스크톱용 배치를 적용한 뒤 되돌리는 대신 필요한 배치만 바로 적용해 초기 레이아웃 계산을 단순하게 유지합니다.

### 평가 보완 완료

평가에서 지적한 실시간 폼 검증과 `STATE` 사용을 코드에 반영했습니다. README와 이 학습 노트에 반응형 화면 차이, 테마 복원, 인터랙션 순서, GitHub 상태·재시도, 이벤트 연결 이유, CSS/Flexbox/Grid 사용, 모바일 퍼스트 선택 이유를 추가로 정리했습니다.
