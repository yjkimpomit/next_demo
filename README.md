# next_demo
넥스트 프레임워크 샘플

1️⃣ Node.js 설치
node -v
npm -v

2️⃣ Next.js 프로젝트 생성
npx create-next-app@latest next_demo

✔ TypeScript 사용? → Yes
✔ ESLint 사용? → Yes
Would you like to use React Compiler? No
✔ Tailwind CSS 사용? → No
✔ src 폴더 사용? → Yes
✔ App Router 사용? → Yes
✔ Import alias 사용? → Yes

3️⃣ 프로젝트 실행
cd my-app
npm run dev

http://localhost:3000

실무에서 많이 쓰는 추가 설치
npm install axios
npm install zustand
npm install react-query

//////////////////////////////////////////

1️⃣ 폴더 생성
mkdir -p src/{ui,layout,sections,styles,lib,hooks,types}
mkdir -p src/ui/{Button,Card,Input,Modal}
mkdir -p src/layout/{Header,Sidebar,Footer}
mkdir -p src/sections/{DashboardSection,ProfileSection}

2️⃣ 기본 파일 생성
touch src/styles/{variables.css,typography.css,reset.css}
touch src/lib/{api.ts,utils.ts}
touch src/hooks/useFetch.ts
touch src/types/index.ts

3️⃣ UI 컴포넌트 파일 생성
touch src/ui/Button/{Button.tsx,Button.module.css}
touch src/ui/Card/{Card.tsx,Card.module.css}
touch src/ui/Input/{Input.tsx,Input.module.css}
touch src/ui/Modal/{Modal.tsx,Modal.module.css}

4️⃣ Layout 컴포넌트
touch src/layout/Header/{Header.tsx,Header.module.css}
touch src/layout/Sidebar/{Sidebar.tsx,Sidebar.module.css}
touch src/layout/Footer/{Footer.tsx,Footer.module.css}

5️⃣ Section 컴포넌트
touch src/sections/DashboardSection/{DashboardSection.tsx,DashboardSection.module.css}
touch src/sections/ProfileSection/{ProfileSection.tsx,ProfileSection.module.css}

/////////////////////////////////////

1️⃣ 프로젝트 루트에서 실행
cd my-next-app

2️⃣ 초기 구조 생성 스크립트
mkdir -p src/{app,ui,layout,sections,styles,lib,hooks,types} \
src/ui/{Button,Card,Input,Modal} \
src/layout/{Header,Sidebar,Footer} \
src/sections/{DashboardSection,ProfileSection} && \
touch src/app/{layout.tsx,page.tsx,globals.css} && \
touch src/styles/{variables.css,typography.css,reset.css} && \
touch src/lib/{api.ts,utils.ts} && \
touch src/hooks/useFetch.ts && \
touch src/types/index.ts && \
touch src/ui/Button/{Button.tsx,Button.module.css} && \
touch src/ui/Card/{Card.tsx,Card.module.css} && \
touch src/ui/Input/{Input.tsx,Input.module.css} && \
touch src/ui/Modal/{Modal.tsx,Modal.module.css} && \
touch src/layout/Header/{Header.tsx,Header.module.css} && \
touch src/layout/Sidebar/{Sidebar.tsx,Sidebar.module.css} && \
touch src/layout/Footer/{Footer.tsx,Footer.module.css} && \
touch src/sections/DashboardSection/{DashboardSection.tsx,DashboardSection.module.css} && \
touch src/sections/ProfileSection/{ProfileSection.tsx,ProfileSection.module.css}

3️⃣ 생성되는 구조
src
 ├ app
 │   ├ layout.tsx
 │   ├ page.tsx
 │   └ globals.css
 │
 ├ ui
 │   ├ Button
 │   ├ Card
 │   ├ Input
 │   └ Modal
 │
 ├ layout
 │   ├ Header
 │   ├ Sidebar
 │   └ Footer
 │
 ├ sections
 │   ├ DashboardSection
 │   └ ProfileSection
 │
 ├ styles
 │   ├ variables.css
 │   ├ typography.css
 │   └ reset.css
 │
 ├ lib
 ├ hooks
 └ types

 4️⃣ 매우 실무적인 추가 세팅 (추천)
 tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}

//사용예: import Header from "@/layout/Header/Header"
