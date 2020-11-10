/<br />
├── /server<br />
│   ├── README.md    # 16-applix-server README.md 파일<br />
│   ├── /public      # React앱을 빌드한 파일<br />
│   ├── index.js     # node.js로 작성된 웹 서버 진입점<br />
│   ├── ...          # 기타 여러분들이 필요에 따라 만드는 파일들<br />
│   └── package.json<br />
│<br />
├── /client<br />
│   ├── README.md    # 16-applix-client README.md 파일<br />
│   ├── /build       # React앱을 빌드한 파일<br />
│   ├── /public      # create-react-app이 만들어낸 파일, yarn/npm start로 실행할 시에 쓰입니다<br />
│   └── /src         # React 컴포넌트가 들어가는 폴더<br />
│        ├── pages<br />       # 서브 분기 파일<br />
│        ├── components<br />  # 상세페이지 파일 및 CSS 파일<br />
│        ├── App.js<br />
│        ├── App.css<br />
│        ├── index.js<br />
│        └── package.json<br />
│<br />
└.gitignore   # gitignore를 이용해서 node_modules가 repository에 포함되지 않도록 하세요<br />