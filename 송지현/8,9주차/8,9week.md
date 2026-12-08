
# 26. Promise와 async/await

## 26-1. 비동기 처리와 Promise

비동기 처리는 **작업이 완료될 때까지 전체 프로그램을 멈추지 않고 다른 작업을 수행하는 방식**이다.

`Promise`는 비동기 작업의 성공 또는 실패 결과를 나타내는 객체이다.

```ts
const promise = new Promise<string>((resolve, reject) => {
  const success = true;

  if (success) {
    resolve("작업 성공");
  } else {
    reject("작업 실패");
  }
});
```

- `resolve()` : 비동기 작업 성공
- `reject()` : 비동기 작업 실패
- `.then()` : 성공 결과 처리
- `.catch()` : 오류 처리
- `.finally()` : 성공·실패와 관계없이 실행

## 26-2. async와 await

`async/await`는 Promise 기반 비동기 코드를 **동기 코드처럼 순서대로 작성**할 수 있게 하는 문법이다.

```ts
async function getData(): Promise<string> {
  const result = await Promise.resolve("Hello");
  return result;
}

getData().then(console.log);
```

- `async` : 함수가 항상 Promise를 반환하도록 함
- `await` : Promise의 결과가 나올 때까지 해당 비동기 함수의 실행을 일시 중단
- `await`는 일반적으로 `async` 함수 내부에서 사용
- 전체 프로그램의 실행을 막는 것은 아님

## 26-3. 예외 처리

`try...catch`를 사용하여 비동기 작업의 오류를 처리한다.

```ts
async function loadData() {
  try {
    const result = await Promise.resolve("Success");
    console.log(result);
  } catch (error) {
    console.error(error);
  }
}
```

여러 비동기 작업을 함께 실행할 때는 `Promise.all()`을 사용할 수 있다.

```ts
const results = await Promise.all([
  Promise.resolve(10),
  Promise.resolve(20)
]);

console.log(results); // [10, 20]
```

---

# 27. 자바스크립트의 모듈

## 27-1. 모듈(Module)이란?

모듈은 코드를 기능별 파일로 분리하여 **재사용성과 유지보수성을 높이는 구조**이다.

대표적인 모듈 시스템은 다음과 같다.

| 구분 | CommonJS | ES Modules |
|---|---|---|
| 내보내기 | `module.exports` | `export` |
| 가져오기 | `require()` | `import` |
| 특징 | 전통적인 Node.js 모듈 방식 | JavaScript 표준 모듈 방식 |

## 27-2. ES Modules의 export와 import

### Named Export

여러 함수나 변수를 이름으로 내보내고 가져온다.

```ts
// math.ts
export const add = (a: number, b: number) => a + b;
export const multiply = (a: number, b: number) => a * b;
```

```ts
// index.ts
import { add, multiply } from "./math";
```

### Default Export

파일에서 하나의 기본 내보내기를 지정할 수 있다.

```ts
// greet.ts
export default function greet(name: string) {
  return `Hello, ${name}`;
}
```

```ts
// index.ts
import greet from "./greet";
```

- Named Export : `{ }`를 사용하여 가져옴
- Default Export : `{ }` 없이 가져옴
- 한 모듈에서 Default Export는 하나만 가능

## 27-3. 동적 import와 모듈 캐싱

`import()`는 모듈이 필요한 시점에 동적으로 불러오는 기능이다.

```ts
async function loadMath() {
  const math = await import("./math");
  console.log(math.add(1, 2));
}
```

- 정적 `import` : 모듈 의존성을 미리 선언
- 동적 `import()` : 실행 중 필요한 시점에 모듈 로드
- 모듈은 일반적으로 한 번 평가된 뒤 캐싱되어 재사용됨
- ES Modules에서는 지원 환경에 따라 최상위 `await` 사용 가능

---

# 28. 네임스페이스와 모듈

## 28-1. 네임스페이스(Namespace)

네임스페이스는 **관련된 변수, 함수, 클래스 등을 하나의 이름 아래 묶는 기능**이다.

```ts
namespace MyApp {
  export const appName = "MyApp";

  export function greet(name: string): string {
    return `Hello, ${name}`;
  }
}

console.log(MyApp.appName);
console.log(MyApp.greet("Alice"));
```

- 이름 충돌과 전역 공간 오염 방지
- `export`가 붙은 요소만 외부에서 접근 가능
- 네임스페이스 중첩도 가능

```ts
namespace Company {
  export namespace HR {
    export class Employee {}
  }
}

const emp = new Company.HR.Employee();
```

실무에서는 네임스페이스보다 **파일 단위 모듈**을 주로 사용한다.

## 28-2. TypeScript 모듈

각 파일은 독립된 스코프를 가지며 `export`와 `import`로 코드를 공유한다.

```ts
// user.ts
export interface User {
  id: number;
  name: string;
}

export function isAdmin(user: User): boolean {
  return user.name === "Admin";
}
```

```ts
// index.ts
import { isAdmin } from "./user";
import type { User } from "./user";
```

- `export` : 외부에서 사용할 요소 내보내기
- `import` : 다른 모듈의 요소 가져오기
- `import type` : 타입 정보만 가져오기

## 28-3. 제네릭과 모듈의 활용

제네릭 클래스나 유틸리티 타입도 모듈로 분리할 수 있다.

```ts
// repository.ts
export class Repository<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  getAll(): T[] {
    return this.items;
  }
}
```

```ts
// index.ts
import { Repository } from "./repository";

const repo = new Repository<string>();
repo.add("TypeScript");
```

복잡한 타입을 별도 파일로 분리하면 여러 곳에서 재사용할 수 있다.

---

# 29. tsconfig 설정

## 29-1. tsconfig.json이란?

`tsconfig.json`은 **TypeScript 컴파일러의 동작 방식을 설정하는 파일**이다.

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "CommonJS",
    "strict": true,
    "rootDir": "src",
    "outDir": "dist"
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
```

## 29-2. 주요 컴파일러 옵션

| 옵션 | 기능 |
|---|---|
| `target` | 변환할 JavaScript 버전 |
| `module` | 사용할 모듈 시스템 |
| `moduleResolution` | 모듈 경로 탐색 방식 |
| `strict` | 엄격한 타입 검사 활성화 |
| `rootDir` | 원본 TypeScript 파일의 기준 디렉터리 |
| `outDir` | 컴파일 결과 파일의 출력 디렉터리 |
| `include` | 컴파일 대상 지정 |
| `exclude` | 컴파일 대상에서 제외할 경로 |

### strict 옵션

```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

`strict`는 엄격한 타입 검사 기능을 활성화한다.

대표적으로 다음과 같은 오류를 검사할 수 있다.

- 매개변수의 암묵적인 `any`
- `null` 또는 `undefined`일 수 있는 값에 대한 잘못된 접근
- 함수 타입 간의 호환성 문제

프로젝트 초기부터 활성화하는 것이 권장된다.

## 29-3. 경로 별칭(Paths)

길고 복잡한 import 경로를 간단하게 작성할 수 있다.

```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "paths": {
      "@utils/*": ["utils/*"]
    }
  }
}
```

```ts
import { add } from "@utils/math";
```

`paths`는 TypeScript의 모듈 경로 해석에 사용되며, 실행 환경이나 번들러에도 별도 경로 설정이 필요할 수 있다.

## 29-4. 기타 주요 옵션

| 옵션 | 기능 |
|---|---|
| `esModuleInterop` | CommonJS와 ES Module 간 가져오기 호환성 개선 |
| `resolveJsonModule` | JSON 파일을 모듈로 가져오기 |
| `forceConsistentCasingInFileNames` | 파일명의 대소문자 일관성 검사 |
| `skipLibCheck` | 선언 파일의 타입 검사 생략 |
| `noEmit` | JavaScript 결과 파일 생성 없이 타입 검사 |
| `incremental` | 이전 빌드 정보를 활용한 증분 컴파일 |
| `composite` | 프로젝트 참조 등에 필요한 빌드 설정 활성화 |

---

# 30. 타입 정의 파일과 @types

## 30-1. 타입 정의 파일(.d.ts)

`.d.ts`는 JavaScript 코드의 **타입 정보를 선언하는 파일**이다.

TypeScript로 작성되지 않은 외부 라이브러리에도 타입 검사를 적용할 수 있게 해준다.

```ts
// lib.d.ts
export function greet(name: string): string;

export function sum(a: number, b: number): number;

export interface Config {
  appName: string;
  version: string;
}
```

- 실제 함수 구현 없이 타입 정보만 작성
- 함수, 변수, 클래스, 인터페이스 등의 타입 선언 가능
- 개발 환경에서 타입 검사와 자동 완성 지원

## 30-2. 선언 파일에서 함수 오버로딩

하나의 함수에 여러 호출 형태를 선언할 수 있다.

```ts
// lib.d.ts
export function combine(a: number, b: number): number;
export function combine(a: string, b: string): string;
```

```ts
combine(1, 2);     // ✅
combine("a", "b"); // ✅
combine(1, "b");   // ❌
```

## 30-3. 전역 타입 선언

`declare global`을 사용하면 기존 전역 객체의 타입을 확장할 수 있다.

```ts
// global.d.ts
declare global {
  interface Window {
    myAppName: string;
  }
}

export {};
```

```ts
window.myAppName = "SuperApp";
```

주의할 점은 **타입 선언이 실제 변수나 함수를 생성하는 것은 아니라는 것**이다.

## 30-4. @types 패키지

`@types`는 JavaScript 라이브러리의 타입 정의를 제공하는 패키지이다.

```bash
npm install lodash
npm install -D @types/lodash
```

```ts
import _ from "lodash";

console.log(_.capitalize("hello"));
```

라이브러리에 자체 타입 정의가 포함되어 있다면 별도의 `@types` 설치가 필요하지 않을 수 있다.

---

# 31. React에서 TypeScript 사용

## 31-1. 타입 정의

React에서도 `interface`와 `type`을 활용하여 데이터 구조를 정의한다.

```ts
// types/todos.ts
export type TodoStatus = "active" | "completed";

export interface Todo {
  id: number;
  title: string;
  status: TodoStatus;
}

export type Filter = "all" | "active" | "completed";
```

타입을 별도 파일로 분리하면 컴포넌트와 훅에서 재사용할 수 있다.

## 31-2. useState와 제네릭

`useState<T>`를 사용하면 상태의 타입을 명시할 수 있다.

```tsx
import { useState } from "react";
import type { Todo, Filter } from "./types/todos";

const [todos, setTodos] = useState<Todo[]>([]);
const [filter, setFilter] = useState<Filter>("all");
```

- `Todo[]` : Todo 객체의 배열
- `Filter` : 지정된 문자열만 상태 값으로 허용
- `setTodos` : 상태를 타입에 맞게 변경

## 31-3. 컴포넌트 Props 타입

컴포넌트가 전달받는 값과 함수의 타입을 정의한다.

```tsx
interface Props {
  todos: Todo[];
  onToggle: (id: number) => void;
}

function TodoList({ todos, onToggle }: Props) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id} onClick={() => onToggle(todo.id)}>
          {todo.title}
        </li>
      ))}
    </ul>
  );
}
```

- `Props` : 컴포넌트가 받을 속성 정의
- `onToggle` : 숫자 매개변수를 받고 반환값이 없는 함수
- 잘못된 Props 전달을 컴파일 단계에서 검사

## 31-4. 커스텀 훅과 제네릭 함수

커스텀 훅으로 상태 관리 로직을 분리할 수 있다.

```tsx
function useTodos() {
  const [todos, setTodos] = useState<Todo[]>([]);

  const addTodo = (title: string) => {
    const newTodo: Todo = {
      id: Date.now(),
      title,
      status: "active"
    };

    setTodos(prev => [...prev, newTodo]);
  };

  return { todos, addTodo };
}
```

제네릭을 사용하면 배열 필터링 함수도 재사용할 수 있다.

```ts
function filterBy<T>(
  items: T[],
  predicate: (item: T) => boolean
): T[] {
  return items.filter(predicate);
} 
```
..