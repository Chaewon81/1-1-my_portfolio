# Portfolio Direction and Implementation Plan

## 1. Product direction

**Positioning:** Engineering + Technical Sales + AI & Digital Transformation.

The site will present an established engineering-based technical sales career alongside ongoing software and AI learning. English is the default language, with a Korean switch. The implementation remains plain HTML, CSS, and JavaScript.

**Scope decision:** The portfolio owner chose the four bonus areas: project-language filtering, a Hero typing effect, actual email sending, and system color-scheme detection. The contact form is connected to Formspree endpoint `mzegjvyl`.

## 2. Current project baseline

Keep the existing project and files:

```text
my-portfolio/
├── index.html
├── css/style.css
├── js/script.js
├── images/profile.jpg
└── study.md
```

The page now has professional Hero/About copy, seven-item navigation, Experience and Career Highlights, four Expertise groups, four curated project cards, AI & Digital, and a GitHub container nested under Projects. It has EN/KR switching with saved language, responsive section/card styling, dark mode with saved preference and system detection, and a section reveal observer. It also retains the form, mobile navigation, smooth scrolling, scroll-to-top, and scroll-state header.

Current status: the GitHub username is configured as `Chaewon81`, and `README.md` is present. The Formspree AJAX flow is connected to endpoint `mzegjvyl`; the owner supplied a screenshot confirming a submission. The local project is connected to the supplied repository and published through GitHub Pages at `https://chaewon81.github.io/1-1-my_portfolio/`. The site returned HTTP 200 during the deployment check.

## 3. Target information architecture

Use seven primary navigation items. Keep Career Highlights inside Experience as a subsection so the navigation stays manageable.

| Order | Section | ID | Purpose |
|---|---|---|---|
| 1 | Hero | `home` | Name, professional identity, concise value statement, calls to action |
| 2 | About Me | `about` | Bilingual career summary and profile image |
| 3 | Experience | `experience` | Career areas and anonymized career highlights |
| 4 | Expertise | `expertise` | Four skill groups with proficiency status |
| 5 | Projects | `projects` | Four curated work/learning case studies |
| 6 | AI & Digital | `ai-digital` | AI Codyssey, automation learning, analytics, Heatlink idea |
| 7 | GitHub | `github` | Repositories loaded from the GitHub API |
| 8 | Contact | `contact` | Email/GitHub links and clearly described form behavior |

Hero is the page top, not a navigation item. Career Highlights are a subsection of Experience, not a separate top-level menu item.

## 4. Bilingual content draft

English is the default. Korean is a direct translation, not a separate content strategy. The following wording is a first draft based on information supplied for this portfolio. Review it before publication, especially descriptions of project outcomes.

### Hero

| English | 한국어 |
|---|---|
| Engineering Meets Technology | 엔지니어링과 기술의 만남 |
| Experience. Innovation. Growth. | 경험, 혁신, 성장 |
| Engineering-based Technical Sales Professional | 엔지니어링 기반 기술영업 전문가 |
| Bridging engineering expertise and business solutions through technology, data, and continuous learning. | 엔지니어링 전문성과 비즈니스 솔루션을 기술, 데이터, 지속적인 학습으로 연결합니다. |
| 20 Years of Experience | 20년 경력 |
| AI & Digital Transformation | AI 및 디지털 전환 |
| Explore My Experience / View Projects | 경력 보기 / 프로젝트 보기 |

### About Me

**English**

> I am an engineering-based technical sales professional with approximately 20 years of experience in the Oil & Gas, Petrochemical, Chemical, and Power industries.
>
> Throughout my career, I have been involved in the project lifecycle, from technical inquiries and engineering reviews to quotations, commercial negotiations, order acquisition, project coordination, and after-sales support.
>
> My professional experience includes Air Cooled Heat Exchangers (ACHE), industrial equipment, package systems, and cryogenic high-pressure equipment.
>
> I believe effective technical sales requires engineering knowledge as well as the ability to understand customer needs, solve problems, coordinate stakeholders, and create business value.
>
> I am currently expanding my capabilities in AI, software development, and digital transformation to explore better ways to work and solve real-world business problems.

**한국어**

> 저는 오일·가스, 석유화학, 화학, 발전 산업에서 약 20년간 경험을 쌓은 엔지니어링 기반 기술영업 전문가입니다.
>
> 기술 문의와 엔지니어링 검토부터 견적, 상업 협상, 수주, 프로젝트 조정, 사후 기술 지원까지 프로젝트 전 과정에 참여해 왔습니다.
>
> 주요 경험 분야는 공랭식 열교환기(ACHE), 산업설비, 패키지 시스템, 극저온 고압 장비입니다.
>
> 효과적인 기술영업에는 엔지니어링 지식뿐 아니라 고객 요구를 파악하고, 문제를 해결하며, 이해관계자를 조율하고, 비즈니스 가치를 만드는 역량이 필요하다고 생각합니다.
>
> 현재 AI, 소프트웨어 개발, 디지털 전환 역량을 넓히며 실제 비즈니스 문제를 해결하는 더 나은 방법을 탐색하고 있습니다.

### Experience and Career Highlights

Create three experience groups. Keep employer and customer names out unless they are explicitly approved for public use.

| Group | English summary | 한국어 요약 |
|---|---|---|
| Industrial Equipment Technical Sales | Oil & Gas, Petrochemical, Chemical, and Power; ACHE and industrial equipment; RFQ, specification review, technical/commercial proposals, quotations, negotiation, EPC and end-user communication | 오일·가스, 석유화학, 화학, 발전 산업; ACHE 및 산업설비; RFQ, 사양 검토, 기술·상업 제안, 견적, 협상, EPC 및 최종 고객 협의 |
| Engineering & Project Coordination | Equipment specification review, basic design and heat-transfer calculations, technical clarification, delivery coordination, after-sales and technical issue resolution | 장비 사양 검토, 기본 설계 및 열전달 계산, 기술 질의 대응, 납기 조율, 사후 지원 및 기술 이슈 해결 |
| Cryogenic & Hydrogen Technology | Liquefied hydrogen and cryogenic high-pressure equipment; P&ID and HAZOP review; investment/purchasing review; vaporizer development and patent-related work | 액화수소 및 극저온 고압 장비; P&ID·HAZOP 검토; 투자·구매 검토; 기화기 개발 및 특허 관련 업무 |

Career Highlights can use short, anonymized case cards for:

1. Duqm project delivery response.
2. Technical discussions with China-based EPCs and end users.
3. AFC technical review for a compressor package.
4. Hydrogen equipment investment review.
5. Cryogenic high-pressure vaporizer development and patent-related work.

For each card, write **Context → Role → Action → Outcome/Learning**. No dates, quantitative results, customer identifiers, PO numbers, pricing, drawings, or internal cost data are included until the owner approves a safe, accurate summary. Where an outcome has not been supplied, leave it as a prompt to complete; do not invent one.

### Expertise

Separate established expertise from current learning.

| Category | Professional / experience | Learning / exploring |
|---|---|---|
| Engineering | ACHE, heat exchangers, ASME, API 661, P&ID, HAZOP review | — |
| Technical Sales | RFQ, technical proposals, quotations, negotiation, EPC/end-user interface | — |
| Project Management | Project coordination, delivery coordination, technical clarification, after-sales issue coordination | — |
| Digital Skills | Excel, engineering documentation | Learning: Python, HTML, CSS, JavaScript. Exploring: Power BI, AI automation, data analytics. |

Confirm the exact proficiency labels with the portfolio owner before publishing. Do not present learning topics as professional mastery.

### Projects

Each curated card uses **Overview → Objective → My Role → Challenge → Solution → Result or Learning → Tools**. Use the `Professional Experience`, `Work Improvement`, or `Learning Project` label so visitors can distinguish completed work from planned or learning work.

| Project | Initial content direction | Status wording |
|---|---|---|
| Industrial Equipment Project Experience | Anonymized example of technical review, proposal, stakeholder coordination, and project execution in industrial equipment | Professional Experience |
| Hydrogen Technology | Cryogenic/high-pressure equipment review, investment/purchasing assessment, or development work | Professional Experience; confirm which example is safe to describe |
| Sales Data Analytics | Monthly sales, customer shipment volume, or small-order analysis and reporting | Work Improvement / Learning until a real, publishable artifact is confirmed |
| Business Process Automation | Python/AI workflow, email-draft assistance, or repetitive task improvement | Learning Project unless a finished, shareable tool exists |

For every project, use generalized data. Do not publish customer names, purchase orders, prices, drawings, proprietary specifications, or internal cost data. Add a result only when it is accurate and cleared for public sharing.

### AI & Digital

Show current learning separately from completed deliverables:

- AI Codyssey: learning activity and outcomes that can be demonstrated in the repository.
- Python and AI-assisted email drafting: learning or prototype status until a usable artifact exists.
- Sales data analytics/dashboard: planned or in progress until a publishable sample is confirmed.
- Heatlink: idea and planning experience; describe as a concept unless a working product exists.

### GitHub and Contact

- GitHub section: fetch public repositories from `https://api.github.com/users/{username}/repos`; show repository name, description, language, and link. Include loading, success, error, and empty states.
- Contact: publish only an approved email and public links. Use Formspree to send submitted messages and show truthful loading, success, and error states.

## 5. File-by-file implementation plan

| File | Planned changes |
|---|---|
| `index.html` | Keep the document shell and existing interaction IDs. Update navigation, replace placeholder copy, add Experience/Career Highlights, reorganize Skills as Expertise, add Projects and AI & Digital, add GitHub container/state message, and mark translatable content with `data-i18n` keys. Keep semantic sections and image `alt`. |
| `css/style.css` | Consolidate the duplicate `nav` rule; establish shared colors, type scale, spacing, cards, and section styles; add dark theme variable overrides; refine breakpoints, focus states, animations, and reduced-motion behavior. |
| `js/script.js` | Preserve the working menu/form/scroll interactions; add language dictionaries and switching; persist language and theme; add Intersection Observer; fetch and render GitHub repos with all four states. Keep functions separate by feature. |
| `study.md` | Continue beginner-friendly explanations of each change and the reason for each pattern. |
| `README.md` | Add project purpose, technologies, local usage, GitHub Pages URL, and screenshots after deployment. |

## 6. Language switching design

Use one content key per translatable element and a JavaScript dictionary for `en` and `ko`:

```html
<h1 data-i18n="hero.title">Engineering Meets Technology</h1>
```

Implementation requirements:

1. Store English and Korean strings in a `translations` object in `script.js`.
2. On language change, update all `[data-i18n]` elements with `textContent`.
3. Update `<html lang="en">` or `<html lang="ko">` with the chosen language.
4. Save the language under a specific `localStorage` key and restore it on page load.
5. Provide clear EN and KR buttons with an accessible current-selection state.
6. Keep user-provided form input intact when switching languages; translate labels, errors, and status text.

## 7. Phased handoff

### Phase 1 — Content and structure

- Confirm the bilingual About copy.
- Confirm experience group labels and the safe public description for each Career Highlight.
- Confirm which projects are completed artifacts and which are learning/planned items.
- Confirm skill levels and approved contact/GitHub details.
- Then update the HTML section structure and content keys.

### Phase 2 — Visual design

- Apply a consistent type, spacing, and color system.
- Improve Hero, Experience, Highlights, Expertise, and project cards.
- Refine desktop, tablet, and mobile layouts.
- Add the dark theme styles and visible keyboard focus.

### Phase 3 — JavaScript features

- Bilingual switch and persistence.
- Dark mode and persistence.
- Section reveal animation with `IntersectionObserver`.
- GitHub API fetch and loading/success/error/empty rendering.

### Phase 4 — Browser review

- Review desktop and mobile layouts.
- Review language/theme persistence after reload.
- Review API success, empty, and failure UI.
- Check that form messaging does not imply email was sent.
- Review the browser console and confidential-content boundaries.

### Phase 5 — Delivery

- Add README, screenshots, and repository URL.
- Publish with GitHub Pages and record the live URL.

## 8. Decisions and facts to confirm before publication

1. Approved public contact email (optional). GitHub username `Chaewon81` and repository `1-1-my_portfolio` have been supplied and configured.
2. Whether the stated 20-year experience and all listed technology areas are accurate as worded.
3. A safe, anonymous Context/Role/Action/Outcome summary for each Career Highlight.
4. Which analytics/automation examples are working artifacts versus concepts or learning exercises.
5. Whether “Power BI” should be labeled Exploring or Learning.
6. Any project result or metric that is both accurate and safe to publish.
7. The local project was pushed to the supplied GitHub repository; GitHub Pages is enabled from `main` at the repository root.

Until confirmed, keep these items as prompts or use the non-quantified drafts above.

## 9. Mission 1-1 requirement audit

| Requirement | Status | Remaining work |
|---|---|---|
| Plain HTML, CSS, and JavaScript; required folder structure | Implemented | Keep relative paths intact when publishing. |
| Semantic sections, navigation, image alternative text, form labels | Implemented | Review in a browser. |
| Bilingual content and saved language preference | Implemented; 140 distinct HTML translation keys have Korean dictionary entries | Review switching and persisted preference in a browser. |
| CSS variables, responsive grid/flex layouts, two breakpoints, mobile menu | Implemented | Review desktop, tablet, and phone widths in a browser. |
| Dark mode, saved manual preference, and system preference detection | Implemented | Review contrast and saved/system behavior in a browser. |
| Hover/focus states, reduced-motion handling, IntersectionObserver reveal at 0.2 threshold | Implemented | Review keyboard focus and motion in a browser. |
| Required JavaScript events and state updates | Implemented across menu, language, theme, form, GitHub API/filter, and scroll UI | Review the interactions in a browser. |
| GitHub API via fetch/async/await, repository cards, loading/success/error/empty/rate-limit states, retry | Implemented; username configured as `Chaewon81` | Review live API behavior in a browser. |
| Bonus: filter repositories by language | Implemented | Review generated filter options in a browser. |
| Bonus: Hero typing effect | Implemented with reduced-motion support and translated text | Review in a browser. |
| Bonus: real email sending | Formspree submission is confirmed in the supplied screenshot; endpoint `mzegjvyl` is connected | Keep the recipient confirmation screenshot privacy-redacted. |
| Bonus: follow system color scheme | Implemented and respects a saved manual choice | Review on a device with both system settings. |
| README with project summary and setup details | Implemented | Add deployed URL and screenshots after publishing. |
| GitHub Pages deployment | Published at `https://chaewon81.github.io/1-1-my_portfolio/` | Confirm the link remains reachable after future updates. |
| Confidentiality and factual accuracy | Draft avoids customer-specific identifiers and invented metrics | Owner should review public wording and approve contact email before publishing. |

### Remaining inputs and delivery steps

1. Keep the Formspree confirmation screenshot privacy-redacted and review future submissions.
2. Public email address, if the email link should be visible.
3. Browser review and screenshots.
4. Keep the live site URL documented as `https://chaewon81.github.io/1-1-my_portfolio/` and review future changes there.






