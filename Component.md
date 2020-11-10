/<br />
├── /server<br />
│   ├── /public      # React앱을 빌드한 파일<br />
│   ├── index.js     # node.js로 작성된 웹 서버 진입점<br />
│   ├── ...          # 기타 여러분들이 필요에 따라 만드는 파일들<br />
│   └── package.json<br />
│<br />
├── /client<br />
│   ├── README.md    # create-react-app이 만들어낸 파일<br />
│   ├── /build       # React앱을 빌드한 파일<br />
│   ├── /public      # create-react-app이 만들어낸 파일, yarn start로 실행할 시에 쓰입니다<br />
│   └── /src         # React 컴포넌트가 들어가는 폴더<br />
│        ├── App.js<br />
│        ├── App.css<br />
│        ├── index.js<br />
│        ├── index.css<br />
│        ├── ...<br />
│        └── package.json<br />
│<br />
└.gitignore   # gitignore를 이용해서 node_modules가 repository에 포함되지 않도록 하세요<br />