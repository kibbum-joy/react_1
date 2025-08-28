# Getting Started with Create React App

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.\
You may also see any lint errors in the console.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can't go back!**

If you aren't satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you're on your own.

You don't have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn't feel obligated to use this feature. However we understand that this tool wouldn't be useful if you couldn't customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: [https://facebook.github.io/create-react-app/docs/code-splitting](https://facebook.github.io/create-react-app/docs/code-splitting)

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)



★ REACT 설치하기

-https://ko.legacy.reactjs.org/ : 시작할 때 참조하는 react 라이브러리 사이트입니다.

npx create-react-app my-app
cd my-app
npm start
-https://ko.legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app : react시작하기 >> 새로운 React 앱 만들기 >> 추천 툴체인 >> Create React App
 선택한 폴더에 바로 만들고 싶으면 : npx create-react-app .

-https://nodejs.org/ko/download : Node.js 다운로드(v20.19.4(LTS))를 선택해서 다운로드 하기
-Node.js 다운로드 확인하기 : 윈도우버튼 옆 검색버튼 클릭 >> cdm켜기 >>  명령프롬프트 프로그램 선택
C:\Users\302-6>npm -v
10.8.2
C:\Users\302-6>npx -v
10.8.2

: 버전 확인
npm : 패키지를 설치하고 관리하는 명령어(자주쓰는 명령어를 다운받아서 쓸 때 사용)
npx : 패키지를 임시로 실행하는 도구(명령어를 다운받지않고 온라인상에서 실행)

-create-react-app 설치하기: vs-code에서 Terminal – New Terminal >> npm install –g create-react-app 입력
-npx create-react-app my-app 입력 >> cd my-app 입력 >> npm start 입력
*create-react-app 안될때는 : Node.js 다운로드(v20.19.4(LTS))를 확인 >> 제어판 >> 프로그램 삭제 >> Node.js 더블클릭 후 삭제 및 재부팅*

-pubilc 폴더 : 웹 애플리케이션의 루트 폴더입니다. html파일, img파일, 파비콘 파일 등과 같은 리소스 파일을 가지고 있는 폴더입니다.

-node_modules 폴더 : 프로젝트에서 사용하는 외부 라이브러리와 모듈이 들어있는 저장소입니다.
*node_modules 삭제 : 용량이 너무 커서 이동시킬 때 불편함.*
>> npm i 입력 >> npm start 입력 : 인터넷이 되는 곳에서는 node_modules 폴더 삭제해도 실행 가능하게 하는 명령어.

-src 폴더 : 모든 소스코드를 포함하고있는 폴더. 여기서 모든 작업을 함.

-App.js : 리액트 어플리케이션의 최상위 컴포넌트인 “App” 컴퍼넌트를 정의 한 파일입니다.

-package.json : 프로젝트의 이름, 버전, 필요한 패키지들, 스크립트 등의 정보를 저장한 파일입니다.
