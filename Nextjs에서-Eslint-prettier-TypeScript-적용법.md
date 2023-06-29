storybook과 jest에 대한 eslint를 설치하는 과정중 발견한 문제에 대해 공유하려고 한다. 

우선적으로 ESLint가 무엇인지 알아야한다. 

## ESLint란??

> ESLint는 구성 가능한 JavaScript 린터입니다. JavaScript 코드에서 문제를 찾고 수정하는 데 도움이 됩니다. 문제는 잠재적인 런타임 버그에서 모범 사례를 따르지 않거나 스타일 지정 문제에 이르기까지 무엇이든 될 수 있습니다.

-[[공식 홈페이지](https://eslint.org/docs/latest/use/core-concepts)](https://eslint.org/docs/latest/use/core-concepts)-
> 

## ESLint에서 플러그인이란?

> ESLint 플러그인은 일련의 ESLint 규칙, 구성, 프로세서 및 환경을 포함할 수 있는 npm 모듈입니다.
종종 플러그인에는 사용자 정의 규칙이 포함됩니다. 플러그인은 스타일 가이드를 적용하고 JavaScript
확장(예 : TypeScript), 라이브러리(예: react) 및 프레임워크 (Angular)를 지원하는 데 사용할 수 있습니다.

-[[공식 홈페이지](https://eslint.org/docs/latest/use/core-concepts)](https://eslint.org/docs/latest/use/core-concepts)-
> 

## 내가 생각하고 있는 ESLint란?

내가 사용하고 느낀 ESLint는 수학의 정석(교과서)이다. 수학을 배울때도, 문제를 푸식방식이 다양하다. 그렇기에 어떤식으로 풀어야 되는지 햇갈릴 수 있다. 그때 교과서처럼 이런식으로 풀어라 하고 정해놓은게 eslint 같다. 

나같은 초보 개발자에게는 너무나 고마운 기능 아닌가? 

내가 이상하게 코드를 작성하고 있으면, 옆에서 아니라고 얘기 해주고 더 나은 방식을 알려주는게 ESLint다. 

(가이드라인이라는 표현도 좋은듯!!)

## 발견한 문제 1.

<img width="862" alt="image" src="https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124577334/31f2ff58-9b20-4ad0-884d-a918e5514c5d">

나는 prettie를 확장프로그램에서 설치를 하면, .eslintrc.json에 

```jsx
{
  "env": {
    "browser": true,
    "es6": true,
    "node": true
  },

  "extends": [
    "next/core-web-vitals",
    "plugin:storybook/recommended",
    "plugin : prettier/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint", "prettier"],
  "parserOptions": {
    "project": "./tsconfig.json"
  },
  "rules": {
    //'React' must be in scopre when using JSX 에 대한 에러 해결
    "react/react-in-jsx-scope": "off",

    //ts파일에서 tsx구문 허용(Next.js)
    "react/jsx-filename-extension": [1, { "extensions": [".ts", "tsx"] }]
  }
}
```

다음과 같이 입력해도 사용이 가능할 줄 알았다.  하지만

eslintrc 또는 prettierrc 내에서 prettier를 사용하려면 해당 prettier 패키지를 프로젝트안에 설치해야 된다고 한다. 

# eslint-config-prettier

[[불필요하거나 Prettier](https://github.com/prettier/prettier)](https://github.com/prettier/prettier) 와 충돌할 수 있는 모든 규칙을 끕니다 .

이렇게 하면 Prettier를 사용할 때 스타일 선택을 방해하지 않고 좋아하는 공유 가능한 구성을 사용할 수 있습니다.

이 구성은 규칙 *만 해제* 하므로 다른 구성과 함께 사용하는 경우에만 의미가 있습니다.

위에서 설치한 [[Prettier와 ESlint를 통합](https://prettier.io/docs/en/integrating-with-linters.html)](https://prettier.io/docs/en/integrating-with-linters.html)하여 사용하는 과정에서 함께 설치해야할 플러그인이 있는데,

 `-config-`는 충돌을 야기할 수 있는 규칙을 끄고, `-plugin-`은 ESlint에 Prettier 규칙을 추가(확장)한다. 그 외에도 airbnb, react, next, typescript 전용 린트 등 플러그인들이 있다.

## 설치

```
npm i -D prettier

yarn add -D prettier
```

```jsx
npm i -D eslint eslint-config-prettier eslint-plugin-prettier

yarn add -D eslint eslint-config-prettier eslint-plugin-prettier
```

- `eslint-config-prettier`: Prettier와 충돌이 생길 수 있는 규칙을 끔.
- `eslint-plugin-prettier`: eslint에 Prettier 포맷터 규칙을 추가.

```
{
  "extends": [
    "some-other-config-you-use",
    "prettier"
  ]
}
```

이렇게 “prettier” 만 입력하면된다. ([[github 참고](https://github.com/prettier/eslint-config-prettier)](https://github.com/prettier/eslint-config-prettier))

## 두번째 문제 2

<img width="443" alt="image" src="https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124577334/6862af2c-acf2-4501-8cae-cfa095271dbd">

typescript를 같이 사용하기 위해서 `@typescript-eslint` 플러그인을 설치한다.

```
npm i -D @typescript-eslint/parser @typescript-eslint/eslint-plugin

# OR

yarn add -D @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

다음과 같이 설치를 마치고, eslintrc.json 으로 가서 아래와 같이 설정해주면된다. 

```jsx
{
  "env": {
    "browser": true,
    "es6": true,
    "node": true
  },

  "extends": [
    "next/core-web-vitals",
    "plugin:storybook/recommended",
    "plugin:prettier/recommended"
  ],
  "parser": "@typescript-eslint/parser",
  "plugins": ["@typescript-eslint", "prettier"],
  "parserOptions": {
    "project": "./tsconfig.json"
  },
  "rules": {
    //'React' must be in scopre when using JSX 에 대한 에러 해결
    "react/react-in-jsx-scope": "off",

    //ts파일에서 tsx구문 허용(Next.js)
    "react/jsx-filename-extension": [1, { "extensions": [".ts", "tsx"] }]
  }
}
```

## vscode/setting.json

---

에디터 설정으로 **기본 포맷터 설정**과 **저장시 포맷터 적용 옵션을 설정**할 수 있다.
프로젝트마다 다르게 설정될 수 있기 때문에, 나는 프로젝트 루트 경로에 .vscode를 만들고, setting.json 파일을 만들어 다음과같이 설정했다. 

```jsx
{
  "editor.codeActionsOnSave": { "source.fixAll.eslint": true },
  "eslint.workingDirectories": [
    {
      "mode": "auto"
    }
  ],
  "eslint.validate": [
    "react",
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ],
  "eslint.codeActionsOnSave.rules": null,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

<img width="853" alt="image" src="https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124577334/8d60db15-6a46-43bb-89c1-9da0fbe2eaf4">

다음과 같이 잘 작동하는 것을 확인할 수 있다.