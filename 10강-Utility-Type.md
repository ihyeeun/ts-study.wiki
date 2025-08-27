## 1강) 유틸리티 타입
유틸리티 타입이란 TS가 자체적으로 제공하는 특수한 타입들.<br/>
예를 들어 제네릭, 맵드, 조건부 타입 등 자주 사용되는 유용한 타입들을 모아 놓은 것을 의미.<br/>
실제로 TS 공식문서에서 정의해놓은 타입 [TS_Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)<br/>

## 2강) Partial, Required, Readonly
### 1. `Partial<T>`
특정 객체 타입의 모든 프로퍼티를 선택적 프로퍼티로 바꿔주는 타입.
```ts
interface Post {
  title: string;
  tags: string[];
  content: string;
  thumbnailURL?: string;
}

const draft: Post = { // ❌ tags 프로퍼티가 없음
  title: "제목은 나중에 짓자...",
  content: "초안...",
};
```
여기서 `draft` 타입에 `const draft: Partial<Post>` 이렇게 해준다면<br/>
Post의 모든 프로퍼티가 선택적 프로퍼티로 변환된다.<br/>

### 2. `Required<T>`
특정 객체 타입의 모든 프로퍼티를 필수 프로퍼티로 바꿔주는 타입.<br/>
실제 라이브러리 코드는 아래처럼 작성되어 있음.<br/>
```ts
type Required<T> = {
	[key in keyof T]-?: T[key];
	// 물음표를 빼겠다라는 의미. 선택 연산자를 제거하겠다는 의미
};
```

### 3. `Readonly<T>`
특정 객체 타입에서 모든 프로퍼티를 읽기 전용 프로퍼티로 만들어주는 타입.
```typescript
const readonlyPost: Readonly<Post> = {
  title: "보호된 게시글입니다.",
  tags: [],
  content: "",
};

readonlyPost.content = '해킹당함'; // ❌
```

## 3강) Record, Pick, Omit
### 1. `Pick<T,K>`
객체 타입으로부터 특정 프로퍼티만 골라내는 타입.
```typescript
const legacyPost: Pick<Post, "title" | "content"> = {
  title: "",
  content: "",
};
```
### 2. `Omit<T,K>`
객체 타입으로부터 특정 프로퍼티를 제거하는 타입.
```ts
const noTitlePost: Omit<Post, "title"> = {
  content: "",
  tags: [],
  thumbnailURL: "",
};
```
### 3. `Record<K,V>`
중복 코드를 줄이기 위해 나옴.
`K` : 유니온 타입
`V` : value로 들어갈 값을 받음.
```ts
type Thumbnail = {
  large: {
    url: string;
  };
  medium: {
    url: string;
  };
  small: {
    url: string;
  };
};

type Thumbnail = Record<"large" | "medium" | "small", { url: string }>;
```

## 4강) Exclude, Extract, ReturnType
### 1. `Exclude<T, U>`
`T`에서 `U`를 제거하는 타입
```ts
type A = Exclude<string | boolean, string>;
// boolean
```
### 2. `Extract<T,K>`
`T`로부터 `U`를 추출하는 타입
```ts
type B = Extract<string | boolean, boolean>;
// boolean
```
### 3. `ReturnType<T>`
함수의 반환값 타입을 추출하는 타입.
```typescript
function funcA() {
  return "hello";
}

type ReturnA = ReturnType<typeof funcA>;
// string
```