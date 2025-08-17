## 1강) 기본 타입
tsconfig에서 moduleDetection 을 force로 설정해놨기 때문에<br/>
tsc로 컴파일 하면 생성된 js 파일에서 기본적으로 `export {};` 이 구문이 들어가게 된다.<br/>
이 이유는 개별 모듈로 취급하기 위해서임.<br/>

여기서 이제 js를 노드로 컴파일 실행하는 것.

### 모듈 복습
#### 1. CommonJS
- Node.js 가 쓰던 원래 방식 (`require` 와 `module.exports` 문법을 사용)
```js
// a.js
const fs = require("fs"); // 불러오기
module.exports = { name: "철수" }; // 내보내기

// b.js
const a = require("./a");
console.log(a.name); // 철수
```
브라우저 표준 모듈 개념이 없어서 node.js가 자체적으로 만든 것.

#### 2. ES Modules
- 자바스크립트의 표준 모듈 시스템
- `package.json`에 `"type":"module"`을 넣으면 ESM Mode.
```js
// a.js
export const name = "혜은";

// b.js
import { name } from "./a.js";
console.log(name); // 혜은
```

## 2강) 원시타입(Primitive Type)
원시타입이란 동시에 한 개의 값만 저장할 수 있는 타입들을 말한다.
> 예를 들면,<br/>
> 원시타입이 아닌 배열이나 객체 같은 비 원시타입은 동시에 여러 개의 값들을 저장할 수 있음.<br/>
> number, string, boolean 같은 원시 타입은 딱 하나의 값만 저장할 수 있다.

원시타입은 여러 타입들 중 가장 기본이 되는 타입이다.

### number type
> `NaN`<br/>
> JS에서 number type에 포함되는 특별한 값<br/>
> 숫자가 될 수 없는 연산 결과일 때 생기는 값.<br/>
> 숫자 연산을 시도했지만 결과가 숫자로 정의될 수 없을 때 나오는 값.<br/>
```js
console.log(0 / 0);         // NaN   (0을 0으로 나눌 수 없음)
console.log(Math.sqrt(-1)); // NaN   (음수 제곱근은 실수에서 없음)
console.log(Number("abc")); // NaN   ("abc"는 숫자로 변환 불가)
```

### null 값을 다른 타입의 변수에 할당하기
아직 값이 정해지지 않은 상태에서는 변수에 null을 임시로 넣어두고는 했었음.<br/>
하지만 TS에서는 null이 아닌 타입의 변수인 경우 오류가 발생하게 된다.<br/>

하지만 변수의 임시값으로 null을 활용하고 싶은 상황에는<br/>
tsconfig.json에서 `strickNullChecks` 의 엄격한 null 검사 옵션을 `false`로 설정하면 된다.<br/>

이 옵션은 TS에서 null 값을 null 타입 이외의 타입 변수에 할당하는 것을 허락할지 여부를 결정하는 옵션임.<br/>
기본값은 true이기에 이 옵션을 끄면 null값을 자유롭게 할당이 가능함.<br/>

**하지만 이 옵션은 안전한 TS 코드를 작성하는 측면에서는 큰 도움이 되지 않기에 지우는 것이 좋다.**<br/>

### 리터럴(값) 타입 
딱 하나의 값만 포함하는 타입인 것.<br/>
값 자체가 타입이 되는 경우<br/>
예를 들어 변수의 타입을 값으로 정의하는 것.<br/>
`let numA: 10 = 10;`<br/>
이렇게 타입을 숫자 10으로 설정했기에, 이제 numA에는 10 이외의 값을 저장할 수 없게 된다.<br/>

## 3강) 배열과 튜플
### 튜플
JS에는 없는 TS에만 있는 특수한 타입으로<br/>
길이와 타입이 고정된 배열을 의미한다.<br/>

하지만 TS 코드를 컴파일하면 튜플은 JS의 배열로 변환되는 것을 확인할 수 있다.<br/>
결국 튜플은 배열이라는 의미.<br/>
그래서 배열 메서드인 push나 pop을 이용하여 고정된 길이를 무시하고 요소를 추가하거나 삭제할 수 있어서 이런 연산할 때에는 각별히 주의하는 것이 좋다.<br/>

## 4강) 타입 별칭과 인덱스 시그니처
객체 타입을 유연하게 정의할 수 있도록 돕는 특수한 문법.
```ts
type CountryCodes = {
	[key: string]: string;
}
```
이렇게 이 객체 타입에는 key: string 이고, value가 string 타입인 모든 프로퍼티를 포함된다라는 의미이다.<br/>
굳이 `Korea: string` 이렇게 일일이 타입을 직접 명시할 필요가 없음.<br/>

만약 여기서 반드시 포함해야하는 프로퍼티가 있다면 직접 명시해주면 된다.<br/>
단, 추가적인 프로퍼티를 정의할때에는 index signature의 value 타입과<br/>
직접 추가한 프로퍼티의 value 타입이 호환되거나 일치해야 한다.<br/>
서로 호환되지 않는 타입으로 설정하면 오류가 발생한다. (number <-> string)<br/>

## 5강) 열거형 타입(Enumerable Type)
여러가지 값들에 각각 이름을 부여해 열거해두고 사용하는 타입<br/>
JS에는 없고, TS에만 있는 문법
```ts
// enum 타입
enum Role {
	USER, // 0
	ADMIN, // 1
	GUEST, // 2
}

const user1 = {
	name: "이정환",
	role: Role.USER, // 0
};

const user2 = {
	name: "이정환",
	role: Role.ADMIN, // 1
};

const user3 = {
	name: "이정환",
	role: Role.GUEST, // 2
};

// JS로 변환하면 아래와 같이 됨
// const user1 = {
// name: "이정환",
// role: 0, //이렇게 숫자로 자동 변환된다. (위에서부터 0,1,2, ...)
// };

//enum 은 컴파일해도 사라지지 않고 값이 남아있다.
//컴파일 결과 객체로 변환 되는 것을 확인할 수 있다.
```

```js
var Role;
(function (Role) {
    Role[Role["ADMIN"] = 0] = "ADMIN";
    Role[Role["USER"] = 1] = "USER";
    Role[Role["GUEST"] = 2] = "GUEST";
})(Role || (Role = {}));
var Language;
(function (Language) {
    Language["korean"] = "ko";
    Language["english"] = "en";
    Language["japanese"] = "jp";
})(Language || (Language = {}));
const user1 = {
```

## 6강) any와 unknown
### unknown 타입
이 변수는 어떤 타입의 값이든 다 저장할 수 있다.<br/>
하지만 반대로 어떤 타입의 변수에도 할당할 수 없다.<br/>
또한 어떤 연산에도 참여할 수 없으며, 메서드도 사용할 수 없다.

쉽게 정리하면 오직 값을 **저장하는 행위**밖에 할 수 없게 된다.<br/>

만약 `unknown` 타입의 값을 `number`타입의 값처럼 취급하고 곱셈연산을 수행하게 하고 싶다면
조건문 같은 걸 이용해서 보장해줘야한다.

특정 타입임을 보장할 수 있게 되면 해당 값의 타입이 자동으로 바뀐다.<br/>
이러한 것을 **타입 좁히기**라고 한다.

특정 변수가 당장 어떤 값을 받게 될 지 모른다면 any타입으로 정의하기 보다는<br/>
unknown 타입을 이용하는 것이 훨씬 안전한 선택이 될 것.

왜냐하면 any를 사용하게 되면 타입검사를 안하고,<br/>
런타임 에러가 발생할 확률이 높아지기 때문에.<br/>
(이렇게 되면 TS를 사용하는 것이 무용지물.)

## 7강) void와 never
### void 타입
 void 타입의 변수에는 undefined 이외의 다른 타입의 값은 담을 수 없음.
 ```ts
let a: void;
a = undefined;
```

### never 타입
불가능을 의미하는 타입으로<br/>
함수가 어떠한 값도 반환할 수 없는 상황일 때 해당 함수의 반환값 타입을 정의할 때 사용한다.

아래 예시처럼 무한루프를 돌기에 아무런 값도 반환할 수 없음.<br/>
그래서 무언가를 반환한다는 것 자체가 '불가능'하다.<br/>
이럴때 불가능한 값의 타입을 정의할 때 never타입을 사용한다.

무한루프 외에도 의도적으로 오류를 발생시키는 함수도 never타입으로 반환값 타입을 정의
```ts
function func4(): never {
	throw new Error();
}
```
한마디로 정상적으로 끝나지 않는 코드의 반환 타입이라고 보면 된다.

사실은 대부분의 경우 TS가 알아서 never를 추론한다.<br/>
컴파일 단계에서 실수를 잡기 위해, 코드를 읽는 사람에게 의도 표현하기 위해서 직접 명시해서 사용한다.

(1) 컴파일 단계에서 실수 잡기<br/>
(2) 코드를 읽는 사람에게 의도 표현<br/>
"여기는 무조건 에러를 던지는 함수", "여기는 절대 실행되면 안됨."<br/>

```ts
type Shape = "circle" | "square";

function draw(shape: Shape) {
  if (shape === "circle") {
    console.log("원을 그린다");
  } else if (shape === "square") {
    console.log("사각형을 그린다");
  } else {
    // ❗ 여기
    const impossible: never = shape;
    // 임파서블이라는 변수는 이미 never타입으로 어떤 값도 들어올 수 없는데
    // 여기에 shape을 할당하려고 하니 컴파일러에게 강제로 확인시키는 장치인 것.
  }
}
```
여기서 shape는 circle과 square 만 올 수 있음.<br/>
그래서 else는 논리적으로 절대 실행될 수 없는 영역이다.<br/>
근데 만약 여기까지 코드가 실행된다면, **타입정의가 잘못됐거나 버그가 있는 것을 의미.**<br/>

추후에 shape에 triangle을 추가했는데 draw에서 triangle 처리를 빼먹었다면,<br/>
else가 실행되어버린다.<br/>

그러면 `const impossible: never = shape;` 덕분에 컴파일 단계에서 에러를 띄워주게 된다.

즉, 이 코드는<br/>
"이상한 값(빠뜨린 타입)이 들어오면 컴파일러가 바로 알려주도록 강제로 체크하는 장치"

내가 이해한 방식은 **정상적으로 작동이 되어야하는 코드에서,<br/>
만약 논리적으로 실행이 될 수 없는 코드에서 실행된다면 타입 불일치 에러를 내라는 안전장치** 인 듯.