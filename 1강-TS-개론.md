# 250816
나만의 학습 노트 만들기 <br />
출처 정도만 짤막하게 링크 남기기<br />

## 2강) 개발환경 준비하기
node.js랑 vs code를 설치해야하는데<br />
이때 node.js는 LTS 버전을 설치해야한다.<br />
이때 LTS란? <br />
Long Term Support 라고 해서 장기적으로 지원되는 버전이라는 뜻.<br />

이때 node 랑 npm 이 잘 설치되었는지 확인하기 위해서 아래와 같은 명령어를 입력한다.
> `node -v`<br />
> `npm -v`

## 3강) 타입스크립트 소개
왜 탄생했는가에 대해 이해하면 좋음.<br />
타입 관련 기능을 추가한 언어이다.<br />

자바스크립트라는 언어는 웹에서만 사용하는 언어이고,<br />
유연한 문법 체계를 가지고 있는 대신에 오류나 에러에 취약함.<br />

근데 이때 Node.js가 나오는데<br />
이는 자바스크립트의 런타임(실행 환경)으로 어디서든 실행할 수 있도록 해주는 도구.<br />
그래서 웹브라우저에서만 사용하던 자바스크립트 언어를 어디서든 실행시켜 주는 도구인 것임. 즉, 무슨 프로그램이던 자바스크립트를 이용해서 만들 수 있었던 것.<br />

그래서 복잡한 상황이나 대규모 같은 프로젝트에 사용이 많이 되다보니까<br />
더 안정적으로 자바스크립트를 사용하기 위해 안전장치를 타입으로 추가한 것이 타입스크립트가 되는 것.<br />

## 4강) 자바스크립트의 단점과 타입 스크립트
**타입 시스템**<br />
1. 정적 타입 시스템
코드 실행 이전에 모든 변수의 타입을 고정적으로 결정하여 엄격한 시스템<br />
`C`, `JAVA`

2. 동적 타입 시스템
코드를 실행하고 나서 그때마다 유동적으로 변수의 타입을 결정하는 자유롭고 유연한 시스템<br />
`Python`, `javaScript`

자바스크립트는 변수의 타입을 하나로만 고정되지 않고, 담긴 변수에 따라서 타입이 변경되게 된다.<br />
JS의 오류가 발생할 코드는 실행은 되지만 비정상적으로 종료가 되어버린다.<br />

정적 타입 시스템은 에디터상에서 빨간 줄로 잘못 작성한 것을 알려주는 것임.<br />
그래서 의도치 않게 실수해도 바로 알아낼 수 있어서 좋은 점.<br />

TS는 동적타입 시스템과 정적타입 시스템을 결합한 독특한 타입 시스템을 사용한다.<br />
변수 타입을 **자동으로 추론하는 기능**이 있어서 일일히 타입을 선언하지 않아도 괜찮은 것이였음.<br />
그래서 점진적 타입 시스템이라는 것이다.<br />

## 5강) 타입스크립트의 동작 원리
컴파일이 컴퓨터가 이해하기 쉬운 형태로 변환하는것<br />
즉, 프로그래밍 언어(JS)를 기계어(바이트코드)로 변환하는 것<br />

근데 여기서 중간에 추상 문법 트리(AST)라는 과정을 거친다.<br />
실행에 관계없는 요소들은 전부 제거하고 트리 형태의 자료구조에 코드를 쪼개서 저장해놓은 형태.<br />

하지만 TS는 <br />
TS -> AST -> 타입 검사<br />
└> 검사 실패시 컴파일 종료<br />
└> 검사 성공시 AST 를 JS 코드로 수정 -> AST -> 바이트 코드 -> 실행<br />

여기서 또 컴파일시에는 타입과 관련된 거는 삭제되고 JS 로 실행되게 된다.

## 6강) Hello TS World
일단 
`npm init` 을 이용해서 package.json 을 디폴트 셋팅을 해준다.

그 다음으로
`npm i @types/node` 를 이용해서 기본 설치 받고, <br />
`sudo npm install typescript -g` 을 이용해서 전역으로 타입스크립트 컴파일러를 설치 받는다.

```
 Ihyeeun onebite-typescript/section1  tsc src/index.ts
 Ihyeeun onebite-typescript/section1  node src/index.js
 Hello, World! 
```
여기서 첫번째 명령어는 ts를 js로 컴파일하는 명령어라서 실행시키면 <br />
.js 확장자로 된 파일이 생성된다.<br />

두번째 명령어는 실제 js를 실행시키는 문법.<br />
하고 나면 js 코드가 실행됨을 확인할 수 있다.<br />

## 8강)
TS는 컴파일러 옵션을 직접 설정할 수 있는 장점이 있음.<br />
`tsc --init`을 이용해서 tsconfig.json 이라는 파일에 설정할 수 있으며<br />
Node.js 패키지 단위로 설정된다.<br />
자동 생성도구를 이용하여 기본 옵션이 설정된 컴파일러 옵션 파일을 자동 생성한다.<br />

하지만 거의 모든 옵션이 주석 처리가 되어있어서 실제 적용되고 있는 옵션은 몇개 안된다.<br />

1. tsc 컴파일할 파일의 범위와 인덱스 위치를 입력해주기 위함.
2. `include`를 이용하면 거기 안에 있는 .ts 파일은 모두 컴파일하는 것임.
3. `target` 옵션 : 컴파일 결과 생성되는 자바스크립트 코드의 버전을 설정하는 target 옵션
4. 모듈 시스템 설정
5. `outDir` 옵션 : 컴파일 결과 생성될 자바스크립트 코드의 위치를 결정 하는 것임.
6. `strict` 옵션 : 엄격한 타입 검사를 의미한다. <br />
매개변수 같은 타입도 타입을 지정해줘야한다.<br />
매개변수의 타입은 프로그래머가 직접 지정하도록 권장한다.<br />
TS는 함수 매개변수의 타입을 자동 추론할 수 없기 때문.<br />
7. `moduleDetection` 옵션 : 로컬 모듈로 취급되도록 만들어준다.<br />
TS의 모든 파일은 기본적으로 전역파일(모듈)로 취급된다.<br />
그래서 동일한 이름의 변수를 선언하면 오류가 발생한다.<br />
이럴 때에는 각 파일에 모듈 시스템 키워드(export, import)를 최소 하나 이상 사용해 해당 파일을 전역 모듈이 아닌 로컬 모듈로 취급되도록 만들어야 한다.<br />
이를 자동화 하는 옵션이다.<br />
옵션을 `force`로 설정하면 모든 TS파일이 로컬 모듈로 취급된다.<br />
8. `skipLibCheck` : 타입 정의파일의 타입 검사를 생략하는 옵션. `.d.ts`<br />
타입 정의 파일은 라이브러리에서 사용하는데 가끔 타입 정의 파일에서 타입 오류가 발생하는 일이 있을 수 있음.<br />
그래서 true로 설정하여 불필요한 타입정의 파일의 타입 검사를 생략하도록 설정.<br />

### 모듈과 모듈 시스템
여러개의 파일로 이루어진 패키지에서 각각의 파일이 다른 파일을 불러와 사용하는 모듈 시스템에 대해 알아보자.

#### 모듈이란? 
독립적으로 존재하는 프로그램의 일부로 재사용이 가능한 것들을 말한다.<br />
자바스크립트에서는 독립된 하나의 파일을 '**모듈**'이라고 부른다.<br />
대개 특정 정보를 담은 하나의 객체거나 특정 목적을 지닌 복수의 함수를 구성하는 경우가 많다.<br />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/a3bfaa3a-314c-43fd-baa2-de7afbdd3345" />

자바스크립트에는 다양한 모듈 시스템이 있지만<br />
리액트에서 사용하는 ES 모듈 시스템에 대해 설명.<br />

### ES 모듈 시스템
ECMAScript 모듈 시스템의 약자로, ESM 이라고도 한다.<br />

Node.js는 기본적으로 ESM이 아닌 CJS(CommonJS modules) 모듈 시스템을 이용한다.<br />
그래서 ESM 모듈 시스템을 사용하려면, package.json에서 설정을 변경해야한다.<br />
```json
// package.json
{
	...,
	"type": "module",
}
```
이렇게 `"type": "moudule"`을 추가해야<br />
Node.js 패키지는 모듈 시스템으로 ESM을 사용하게 된다.<br />

#### 개별 내보내기
모듈이 필요한 이유는 특정 파일의 값이나 함수를 다른 파일에서 공유하기 위함.<br />
특정 값이나 함수를 다른 파일에서 공유하려면, 먼저 해당파일에서 내보내기(export) 공유 설정 작업이 선행되어야한다.<br />
```ts
export const PI = 3.141592;

export function getArea(radius) {
  return PI * radius * radius;
}

export function getCircumference(radius) {
  return 2 * PI * radius;
}
// 한 개의 상수와 두 개의 함수를 내보내기
```

혹은 한 번에 여러 값을 내보낼 때는 export 를 다음과 같이 사용.
```ts
const PI = 3.141592;

function getArea(radius) {
  return PI * radius * radius;
}

function getCircumference(radius) {
  return 2 * PI * radius;
}

export { PI, getArea, getCircumference }; 
```

#### 개별 불러오기
ESM은 import 문으로 모듈에서 값을 불러온다.<br />
import문을 이용해서 index.js 에서 위 파일에서 내보낸 값을 불러온다.<br />
```ts
import { PI, getArea, getCircumference } from "./circle.js";

console.log(PI, getArea(1), getCircumference(1)); ①
```

#### 전부 불러오기
ESM에서는 불러올 값이 많다면,<br />
`import * as A from B` 형식으로 모듈이 내보낸 값을 한 번에 불러올 수 있음.<br />
```ts
import * as circle from "./circle.js"; ①

console.log(circle.PI, circle.getArea(1), circle.getCircumference(1)); ②

// 출력 : 3.141592 3.141592 6.283184
//① 모듈 circle.js가 내보낸 값을 모두 불러와 변수 circle에 프로퍼티로 저장.
//② circle.PI와 같이 점 표기법으로 특정 모듈에 접근.
```

#### 기본값으로 내보내기
ESM에서는 export 키워드 다음에 default를 붙여 모듈의 기본값으로 내보낼 수 있음.<br />
이는 다른 모듈이 이 값을 불러올 때 다른 이름을 붙여도 상관없음.<br />
```ts
export default 10; // 모듈의 기본값

// ---

import name from './some-moudules.js'; //자유롭게 이름을 지정해서 불러 옴.
```
default를 사용하지 않고, export로 내보낸 값은 중괄호로 보낸 이름과 동일한 이름으로 불러와야 한다.<br />
하지만 이렇게 기본값으로 내보내면 자유롭게 이름을 지정해서 불러올 수 있다.<br />
```js
const PI = 3.141592;

function getArea(radius) {
  return PI * radius * radius;
}

function getCircumference(radius) {
  return 2 * PI * radius;
}
 
export default { ①
  PI,
  getArea,
  getCircumference,
};
```
```js
import circle from "./circle.js"; ①

console.log(circle.PI, circle.getArea(1), circle.getCircumference(1));

// 출력 : 3.141592 3.141592 6.283184
```

다만 기본값으로 내보내지 않은 모듈에서 값을 불러오면 오류가 발생한다.<br />
#### SyntaxError란?
자바스크립트 엔진이 코드를 해석하는 단계에서 문법을 이해하지 못할 때 나는 에러.<br />
즉, 코드가 **실행되기 전**(런타임 로직 돌기 전)에 터지는 경우.<br />

##### 언제 어디서 잘 터지나
- JS/TS 코드 파싱시
- `JSON.parse()` : JSON 문법이 정확하지 않으면
- 정규식 생성에서 잘못된 패턴인 경우
- 생성자처럼 문자열 코드를 실행할 때