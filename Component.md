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
│        ├── components     # 상세페이지 파일 및 CSS 파일
│        ├── App.js
│        ├── App.css
│        ├── index.js
│        └── package.json
│
└.gitignore   # gitignore를 이용해서 node_modules가 repository에 포함되지 않도록 하세요
```