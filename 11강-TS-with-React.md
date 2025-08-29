## 1강) 타입스크립트와 리액트
### 1. 리액트앱 설치하기
`npx create-react-app .`<br />
-> 이 점을 찍는 의미는 새로운 폴더를 생성하지말고 `section11` 폴더 아래에 <br />
react 앱을 바로 생성하라는 의미.<br />

여기서 설치된 파일에서 필요없는 파일들은 제거 하였음.<br />
```
App.test.js
logo.svg
reportWebVitals.js
setupTests.js
```
### 2. 타입스크립트 설치하기
타입선언 패키지를 설치해야한다.<br />
`npm i @types/node @types/react @types/react-dom @types/jest`<br />

이 상태에서 아래와 같이 `tsconfig.json` 파일을 설정<br />
```json
{
	"compilerOptions": {
		"target": "ES5",
		"module": "CommonJS",
		"strict": true,
		"allowJs": true
	},
	"include": ["src"]
}
```
이렇게 하면 에러가 발생한다.<br />
`'/Users/ihyeeun/Desktop/ihyeeun/Study/onebite-typescript/section11/src/index.js' 파일은 입력 파일을 덮어쓰므로 쓸 수 없습니다.ts`<br />
이렇게 나오는데 이 이유는 <br />
> `App.js`와 `index.js`파일을 열어보면 기본적으로 `jsx`문법을 사용하고 있다.<br />
> 타입 스크립트는 기본적으로 이런 `js`확장자의 파일로부터 `jsx`문법을 해석할 수 없기 때문.<br />
> 그래서 `jsx` 이런 문법들을 사용하는 파일의 확장자를 `.jsx`로 바꿔줘야한다.<br />
> <br />
> 근데 여기서 지피티한테 물어본 결과<br />
> `outDir`을 설정하지 않고 `src`폴더 안에서 바로 컴파일 하면 `index.ts -> index.js`를 만들 때 같은 위치에 js 파일이 생겨버리고 그거를 **덮어쓰려고 하다가 에러 발생**.<br />
> 그래서 `tsconfig.json`에서 `dist`폴더를 지정하면 된다고 하긴 하는데 ..<br />
> 아니면 `src/index.js`파일을 삭제하던가라고 하ㄴㅔ욤 !<br />

그리고 `allowJS: true`로 해놨는데<br />
이는 JS 파일도 TS 컴파일 대상에 포함시키겠다는 의미이다.<br />
기본적으로 TS컴파일러(`tsc`)는 `.ts`, `.tsx` 파일만 처리한다.<br />
하지만 이 설정을 해놓으면 `.js`, `.jsx`파일도 소스코드로 취급한다.<br />

### 3. `.jsx` 확장자로 되어있는 파일을 TS 파일로 바꾸기
지금 현재 `tsc`가 JS까지 컴파일 하도록 `allowJS`옵션을 켜놨기에 에러가 발생하고 있지 않음.<br />
이제 이 파일들을 TS파일로 바꿔서 타입검사를 수행하도록 바꿔줄 것.<br />

한번에 다 바꾸면 에러가 많이 나서 하나씩 변경해보겠음!<br />
지금은 `index.jsx -> index.tsx`로 바꾸고 발생하는 에러를 하나씩 고칠 것.<br />
> [!warning]
> 지금 현재 import 문에서 에러가 발생하고 있는데 <br />
> `모듈 '"/Users/ihyeeun/Desktop/ihyeeun/Study/onebite-typescript/section11/node_modules/@types/react-dom/client"'에는 기본 내보내기가 없습니다.ts(1192)` 라고 나온다.<br />
> 이는 lib를 들어가보면 `export default`가 아닌 `export`만 하고 있는데<br />
> 기본 import를 하고 있기에 발생하는 에러이다.<br />

이를 해결하기 위해서 `tsconfig.json`에 `"esModuleInterop": true`를 추가하면 된다.<br />
`esModuleInterop`은 default로 내보낸 값이 없는 모듈에서도 값을 불러올 수 있도록 허용하는 옵션이다.<br />

외부 라이브러리, 외부 패키지를 설치하고 불러올 때 디폴트로 내보낸 값이 없는 패키지가 있을 수 있기에 보통 이 옵션을 키고 개발한다.<br />

> [!warning]
두번째로 jsx 문법 자체에서 오류가 발생하고 있음.<br />
이는 tsc가 기본적으로 jsx 문법을 해석할 수 없기 때문이다.<br />
이 부분도 `"jsx": "react-jsx"`옵션을 추가하여 해석할 수 있게 만들어줘야한다.<br />

> [!warning]
> 세번째로 `const root = ReactDOM.createRoot(document.getElementById("root"));` 여기서 에러 발생.<br />
> 이 이유는 `createRoot`메서드는 `null`타입의 값을 인수로 받지 않는데,<br />
> `document.getElementById()`가 `HTMLElement`이거나 `null`일 수도 있기에 에러 발생.<br />
> 그래서 `NonNull`단언을 사용하거나, `as HTMLElement` 라고 타입을 단언 해주면 된다.<br />

이렇게 JS 프로젝트를 TS 프로젝트로 마이그레이션 한 것을 배움 !<br />

## 2강) 상태관리와 Props
간단한 실습과 같이 알아볼 것!<br />
`const [text, setText] = useState("");`<br />
이렇게 설정해놓으면 text는 초기 타입이 string으로 잡히게 된다.<br />
만약 초기값을 무엇을 넣을지 몰라서 빈값을 넣으면 초기 타입은 `undefined`로 잡히게 된다.<br />
그래서 초기값을 못넣으면 타입이라도 설정해야한다.<br />
`const [text, setText] = useState<string>();`<br />

### `ReactNode`와 `ReactElement`의 차이점
children을 반환해서 자식 컴포넌트에서 받을 때 어떤 것으로 받는 것이 좋을까? 에서 출발한 궁금증.<br />

나는 프로젝트를 하다보면 `children: React.ReactNode`로 받았었는데<br />
강의를 수강하면서 `ReactElement`로 받는 것을 보고 어떤 차이점이 있는지 궁금해졌다 !<br />

일단 둘 다 **리액트에서 렌더링 가능한 것**으로 관련이 있지만, 범위와 의미가 다르다.<br />

결론은<br />
**children을 받을 때** => `ReactNode`<br />
	이유는 문자열, 숫자, 엘리먼트, 배열 다 가능해야하니까<br />
**JSX 하나만 받을 때** => `ReactElement`<br />
	`title = { <Title/> }` 이렇게 element를 하나만 받게 제한하고 싶을 때<br />
#### 1. ReactElement
**정의** : <br />
`JSX`문법을 작성했을 때 `React.createElement()`가 반환하는 객체의 타입.<br />
구체적인 리액트의 element 객체를 의미.<br />
**JSX만 표현**<br />

**특징** : <br />
타입 `{type, props, key}`를 가진 객체.<br />
리액트가 실제 DOM을 만들기 전에 내부에서 사용하는 구조체.<br />
즉, JSX 한 조각 이라고 생각하면 된다. "하나의 JSX element 만 받고 싶을 때"<br />
```tsx
const element: React.ReactElement = <div>Hello</div>;
// element는 React.createElement("div", null, "Hello")의 결과
```

#### 2. ReactNode
**정의 :**<br />
리액트에서 렌더링 가능한 모든 것을 표현하는 유니온 타입.<br />
`ReactElement`도 포함.<br />

**구성 요소 :**
```tsx
type ReactNode =
	| ReactElement
	| string
	| number
	| bigint
	| Iterable<ReactNode>
	| ReactPortal
	| boolean
	| null
	| undefined
	| DO_NOT_USE_OR_YOU_WILL_BE_FIRED_EXPERIMENTAL_REACT_NODES[
		keyof DO_NOT_USE_OR_YOU_WILL_BE_FIRED_EXPERIMENTAL_REACT_NODES
	]
	| Promise<AwaitedReactNode>;
```

## 5강) 외부 라이브러리 사용하기
TS는 코드를 실행하기 전에 Type 검사기능을 수행하는데<br />
라이브러리들의 코드도 타입 검사를 수행한다.<br />

lodash : <br />
만약 TS마크가 안 붙어 있고, DT 마크가 붙어있다면 그 마크를 클릭해서 TS 가 있는지 확인해야한다.<br />

## 6강) TS 템플릿 소개
`npx create-react-app . --template typescript`<br />

이렇게 명령어를 입력하면 처음부터 TS 프로젝트로 시작할 것이라면 위 명령어를 입력하면 된다.<br />

리액트는 다양한 이벤트에 대해 미리 정의된 타입을 제공한다.<br />
이를 사용하면 이벤트 객체의 구조와 속성을 정확히 알 수 있어 타입 안전성을 확보할 수 있다.<br />