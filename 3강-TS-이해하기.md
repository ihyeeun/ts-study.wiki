## 1강) 타입스크립트 이해하기
자바스크립트를 사용했을 때보다 더 안정적이고 좋은 코드를 만들어내기 위해서.

## 2강) 타입은 집합이다.
집합은 동일한 속성들을 모아놓은 것.

### 타입 호환성
어떤 타입을 다른 타입으로 취급해도 괜찮은지 판단하는 것.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0f922a08-d86a-4c4b-bfa6-1180c97f3bc1" />

[출처](https://ts.winterlood.com/9610eed7-2b66-4645-9181-483243a2089a)

## 3강) 타입 계층도와 함께 기본타입 살펴보기
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/26512c04-c604-4e07-a626-23adf58bfe7b" />

기본 타입과의 호환성<br />
-> 특정 타입을 다른 타입으로 취급해도 괜찮은지 판단하는 것.<br />
집합의 관계로 생각하면 쉬움.<br />
하위에 있는 건 상위에 있는거를 넣어도 괜찮지만<br />
상위에 있는거를 하위에 할당하려고 하면 에러 발생한다.<br />

## 4강) 객체 타입의 호환성
어떤 객체 타입을 다른 객체타입으로 취급해도 괜찮은가?<br />
TS는 프로퍼티를 기준으로 타입을 정의하는 구조적 타입 시스템을 따른다.<br />
타입 이름이 중요한 게 아니라 "속성 구조가 맞는가?"만 따진다.<br />
조건이 적은 타입들이 슈퍼타입이 된다.<br />
```ts
type Animal = {
	name: string;
	color: string;
};

type Dog = {
	name: string;
	color: string;
	breed: string;
};
```
이 예시에서 프로퍼티로 [name, color] 를 가지고 있다면 이는 `Animal`객체로 볼 것.<br />
Dog 타입은 프로퍼티로 breed까지 가지고 있어야 Dog 가 되는 것.<br />

서브 타입 객체를 넣으려고 한다면 <br />
객체 리터럴을 이용하는게 아니라 변수에 저장해놨다가 변수로 넘겨줘야한다.<br />

## 5강) 대수타입
-> 여러개의 타입을 합성해서 새롭게 만들어낸 타입
### 1. 합집합
```ts
type Dog = {
	name: string;
	color: string;
};

type Person = {
	name: string;
	language: string;
};

type Union1 = Dog | Person;

let union1: Union1 = {
	name: "",
	color: "",
};

let union2: Union1 = {
	name: "",
	language: "",
};

let union3: Union1 = {
	// 세가지 프로퍼티를 다 가지는 객체 생성.
	name: "",
	color: "",
	language: "",
};

let union4: Union1 = { //에러발생
	name: "",
}
```
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/12ceee09-bba2-4e73-ae41-f14210e53a3d" />

그림으로 표현하면 위와같이 표현할 수 있다.<br />
Dog과 Person이 `name` 프로퍼티를 공통으로 가지고 있긴하지만 누군가의 슈퍼타입, 서브타입이 아닌 개별적인 타입.<br />

#### 2. 교집합
기본 타입을 가지고 교집합을 만들면 대부분 공집합을 의미한다.<br />
겹치는 부분이 많이 없기 때문. (number 와 string의 교집합이 없듯이)<br />
그래서 객체 타입에서 교집합을 많이 사용한다.<br />
```ts
type Intersection = Dog & Person;

let intersection: Intersection = {
	// 아래와 같이 모든 속성을 다 가지고 있어야 에러나지 않는다.
	name: "",
	color: "",
	language: "",
};
```

## 6강) 타입 추론
### 1. 변수 선언
일반적인 변수 선언의 경우 초기값을 기준으로 타입이 잘 추론된다.

### 2. 기본값이 설정된 매개변수
기본값이 설정된 매개변수의 타입은 기본값을 기준으로 추론된다.
```ts
function func(message = "hello") {
	return "hello2"
}
```
여기서 매개변수에 `message`만 넣어놨다면 타입추론 할 수 없음.

### 3. 암시적으로 `any`타입으로 추론
변수를 선언할 때 초기값을 생략하면 암시적인 any 타입으로 추론.<br />
그리고 이 변수에 값을 할당하면 그 다음 라인부터 any 타입이 해당 값의 타입으로 변화.<br />

### 4. const 상수의 추론
`const`로 선언된 상수는 초기화 때 설정한 값을 변경할 수 없기에 가장 좁은 타입(리터럴 타입)으로 추론된다.<br />
```ts
const num = 10;
// num: number로 추론되는게 아닌 num: 10
// 10 Number Literal로 추론.
```

### 5. 타입 넓히기
범용적으로 변수를 사용할 수 있도록 조금 더 넓은 타입으로 추론하는 과정.<br />
`const` 처럼 리터럴 타입으로 좁히기보다는<br />
`let` 을 사용하여 타입 넓히기를 할 수 있다고 알아두기.<br />

## 7강) 타입 단언(type assertion)
`as Type` 이런 식으로 변수 뒤에 붙이면 앞 값을 뒤에 있는 타입으로 간주하라고 알려주는 것이다.<br />
의미 : "컴파일러야, 이 값을 이 Type으로 취급해도 된다고 내가 책임질게."<br />
이렇게 되기에 초과 프로퍼티 검사 같은 안전장치가 비켜나는 것. 검사를 우회하는 것이다.<br />

그래서 안전한 문법은 아니다.
### Non Null 단언
어떤 값이 `null/undefined` 가 아니라고 TS 컴파일러에게 단언하는 상황.<br />
ex) `const len: number = post.author!.length;`<br />
author는 값이 안올수도 있어서 undefined가 올 수 있는 값의 상황에서<br />
개발자가 이 값은 무조건 있으니까 컴파일러에게 검사하지말고 눈 감으라고 하는 상황!<br />

원래같으면 <br />
`const len2: number | undefined = post.author?.length;`<br />
이런 식으로 undefined가 올 수 있는 상황이라고 다 알려줘야 검사도 통과한다.<br />

## 8강) 타입 좁히기
### 1. 조건문을 이용해서 타입을 보장
```ts
if (typeof value === "number") {
	console.log(value.toFixed());
}
```
이렇게 조건문을 함께 사용하여 타입을 좁히는 표현을 "**타입 가드**"라고 부른다.

### 2. instanceof 타입 가드
내장 클래스 타입을 보장할 수 있는 타입 가드를 만들 수 있음.<br />
'왼쪽에 있는 value라는 값이 오른쪽에 있는 객체' 이느냐를 묻는 메서드이다.<br />
하지만 우측항에는 type이 들어오면 안된다.<br />
우측 class의 instance인지를 확인하는 연산자이기에 우측에 type이 들어오면 에러 발생한다.<br />

### 3. in 타입 가드
직접 만든 타입과 함께 사용하려면 다음과 같이 in 연산자를 이용해야 한다.<br />
하지만 null이 오면 안되기에 null 이 아니라는 것도 명시해줘야한다!<br />

## 9강) 서로소 유니온 타입
교집합이 없는 타입들<br />
서로소 관계에 있는 타입들을 모아 만든 유니온 타입.<br />
```ts
// 비동기 작업의 결과를 처리하는 객체
type LoadingTask = {
	state: "LOADING";
};

type FailedTask = {
	state: "FAILED";
	error: {
		message: string;
	};
};
  
type SuccessTask = {
	state: "SUCCESS";
	response: {
		data: string;
	};
};

type AsyncTask = LoadingTask | FailedTask | SuccessTask;
// 이렇게 타입을 명확히 나누고 아래처럼 사용하면 타입 좁히기도 가능해짐.

function processResult(task: AsyncTask) {
	switch (task.state) {
		case "LOADING": {
			console.log("로딩 중");
			break;
		}
		case "FAILED": {
			console.log(`에러 발생 : ${task.error.message}`);
			//(parameter) task: FailedTask
			break;
		}
		case "SUCCESS": {
			console.log(`성공 : ${task.response.data}`);
			//(parameter) task: SuccessTask
			break;
		}
	}
}
```
이렇게 선택적 프로퍼티를 사용하는 것보다는 상태에 따라서 타입을 잘게 쪼개서<br />
서로소 유니온 타입을 만들어서 사용하면 **직관적이면서 안전하게** 타입을 좁혀서 사용할 수 있다.