```
app
    |-- index.ts
    |-- store.ts
    |-- global.css
features
    |-- button
        |-- index.ts
        |-- types.ts
        |-- Button.tsx
        |-- Button.module.css
        |-- PrimaryButton.tsx
        |-- DangerButton.tsx
    |-- dialog
        |-- index.ts
        |-- slice.ts
        |-- Dialog.tsx
        |-- Dialog.module.css
    |-- layout
        |-- index.ts
        |-- Layout.tsx
        |-- Layout.module.css
modules
    |-- api
        |-- index.ts
        |-- instance.ts
pages
    |-- _app.tsx
    |-- example.tsx

```

### app

- 에플리케이션에 글로벌하게 적용이 필요한 스타일, 컴포넌트, 모듈 등을 적용

### app/index.ts

- [Nextjs App](https://nextjs.org/docs/advanced-features/custom-app) 컴포넌트를 제공
- 글로벌하게 적용이 필요한 컴포넌트가 있다면 이 곳에 import하여 적용

### app/store.ts

- 모든 reducer를 import하여 redux store를 제공
- redux 관련 type(RootState), custom hook(useRootState) 등 을 제공
- 향후 만약 코드가 추가되어 더 복잡해지게 되면 namespace화 하여 세분화

```
// e.g
app
    |-- store
        |-- index.ts
        |-- hooks.ts
        |-- types.ts

```

### features

- 단위 UI feature 별 컴포넌트, redux action, ts type등을 제공
- pages와 1:1 관계가 되지 않도록 작성. (feature의 범위가 너무 큰 경우 잘게 쪼갠다)

```tsx
/*
  BAD: feature가 page와 1:1 관계를 가지고 있어서 재사용성 가치가 없다.
*/

/* features/edit/Edit.tsx */
export default function Edit() {
  return ( 
    <>
      <input />
      <button />
    </>
  );
}

/* pages/edit/index.ts */
export default function EditPage() {
  return <Edit />;
}

/*
  GOOD: feature와 page가 N:1 관계를 가지고 있어 재사용이 가능하다.
*/

/* features/form/Input.tsx */
export default function Input () {
  return <input />;
}

/* features/button/Button.tsx */
export default function Button () {
  return <button />;
}

/* pages/edit/index.ts */
export default function EditPage() {
  return (
    <>
      <Input />
      <Button />
    <>
  );
}

```

### features/\<namespace\>

- namespace는 by type이 아닌 by feature로 명명
- kebab-case로 명명

### features/\<namespace\>/index.ts

- 해당 namespace에서 export할 요소들을 정의
- css, test file등 namespace 외부에 공개할 필요가 없는 것들은 제외
- export는 named export만을 사용

```ts
// features/button/index.ts
export { default as Button } from './Button';
export { default as PrimaryButton } from './PrimaryButton';
export { default as DangerButton } from './DangerButton';
export * from './types';

// pages/example.tsx
import { Button, ButtonType, PrimaryButton } from '~/features/button';

```

### features/\<namespace\>/Xxx.tsx

- 리액트 컴포넌트 정의
- 파일명과 컴포넌트명이 동일 (PascalCase)
- 컴포넌트는 함수형(function keyword)으로 작성
- 컴포넌트 prop type은 XxxProps으로 명명

```ts
type SomeComponentProps = PropsWithChildren<{
  someProp: string;
}>;

export default function SomeComponent({ someProp, children }: SomeComponentProps) {
  return <></>;
}
```

### features/\<namespace\>/Xxx.module.css

- 컴포넌트 css module

### features/\<namespace\>/Xxx.spec.css

- 컴포넌트 테스트 파일

### features/\<namespace\>/types.ts

- ts type 정의

### features/\<namespace\>/slice.ts

- 해당 feature에 글로벌 상태관리가 필요한 경우 redux state, action, reducer 정의
- 특별한 이유가 없다면 [redux-toolkit createSlice](https://redux-toolkit.js.org/api/createSlice) 사용하여 정의
- reducer → default export
- action creators → named export
- ❗️API request로 얻는 resource는 redux 대신 SWR로 관리한다.

### modules

- package wrapper, utility function, custom hooks 등을 제공

### modules/\<namespace\>

- namespace는 by type이 아닌 by feature로 명명
- kebab-case로 명명

### modules/\<namespace\>/index.ts

- 해당 namespace에서 export할 요소들을 정의

### pages/**/*

- features, modules 조합하여 화면 UI 및 로직 구성