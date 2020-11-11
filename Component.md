```
/
├── /server
│   ├── README.md    # 16-applix-server README.md 파일
│   ├── /public      # React앱을 빌드한 파일
│   ├── index.js     # node.js로 작성된 웹 서버 진입점
│   ├── ...          # 기타 여러분들이 필요에 따라 만드는 파일들
│   └── package.json
│<br />
├── /client<br />
│   ├── README.md    # 16-applix-client README.md 파일
│   ├── /build       # React앱을 빌드한 파일
│   ├── /public      # create-react-app이 만들어낸 파일, yarn/npm start로 실행할 시에 쓰입니다
│   └── /src         # React 컴포넌트가 들어가는 폴더
│        ├── pages          # 서브 분기 파일
│        │    ├── Main.js   # 웹페이지 메인(HOME)
│        │    ├── Login.js  # 로그인 페이지
│        │    └── error.css # 유효성검사 관련 error css 파일
│        ├── components           # 상세페이지 파일 및 CSS 파일
│        │    ├── Nav.js & css          # 메뉴 파일
│        │    ├── Logininput.js & css   # 로그인 input 폼
│        │    ├── Logout.js & css       # 로그아웃 페이지(모달)
│        ├── App.js
│        ├── App.css
│        ├── index.js
│        └── package.json
│
└.gitignore   # node_modules, env 등 포함되지 않게 설정요망
```