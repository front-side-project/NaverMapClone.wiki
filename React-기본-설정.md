# 작성 중...
# 목차

## 1. [프로젝트 구성](#프로젝트-구성)
## 2. [eslint prettier설정](#eslint-prettier설정)
## 3. [storybook설정](#storybook설정)

# 프로젝트 구성

create-react-app의 Typescript template를 사용했다.

```bash
npx create-react-app react-app --template typescript
```

셋업 후 App.tsx에서 다음과 같은 에러가 발생했다.

```bash
Could not find a declaration file for module 'react'....
```

react와 react-dom에 대한 types를 설치해줘서 해결했다.

```bash
yarn add @types/react @types/react-dom
```

# eslint prettier설정

(출처: https://velog.io/@kmlee95/React-Typescript-eslint-prettier%EC%84%A4%EC%A0%95)

필요한 패키지들을 설치해준다.

```bash
yarn add eslint prettier -dev 
yarn add @typescript-eslint/eslint-plugin @typescript-eslint/parser -dev 
yarn add eslint-config-airbnb -dev 
yarn add eslint-config-prettier eslint-plugin-prettier -dev 
```

- `@typescript-eslint/eslint-plugin`: TypeScript관련 lint설정 플러그인
- `@typescript-eslint/parser`: Typescript 파싱용 플러그인
- `eslint-config-airbnb`: airbnb 코드 컨벤션 플러그인
- `eslint-config-prettier`: prettier와 출돌을 일으키는 eslint 비활성화
- `eslint-plugin-prettier`: prettier에서 인식하는 오류를 Eslint오류로 출력

## .eslintrc.js
```javascript
module.exports = {
  parser: '@typescript-eslint/parser',
  plugins: ['@typescript-eslint', 'prettier'],
  extends: [
    'airbnb',
    'plugin:import/errors',
    'plugin:import/warnings',
    'plugin:prettier/recommended',
    'plugin:@typescript-eslint/recommended',
    'prettier/@typescript-eslint',
  ],
  rules: {
    'linebreak-style': 0,
    'import/prefer-default-export': 0,
    'prettier/prettier': 0,
    'import/extensions': 0,
    'no-use-before-define': 0,
    'import/no-unresolved': 0,
    'import/no-extraneous-dependencies': 0, // 테스트 또는 개발환경을 구성하는 파일에서는 devDependency 사용을 허용
    'no-shadow': 0,
    'react/prop-types': 0,
    'react/jsx-filename-extension': [2, { extensions: ['.js', '.jsx', '.ts', '.tsx'] }],
    'jsx-a11y/no-noninteractive-element-interactions': 0,
  },
};
```

## .prettierrc
```javascript
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 120,
  "arrowParens": "always"
}
```

## vscode 설정

format on save 기능을 활성화 하기 위해서는 다음 설정을 vscode의 setting.json에 추가해줘야 한다.

```json
{
 ...
    "editor.formatOnSave": true,
    "[typescriptreact]": {
        "editor.defaultFormatter": "esbenp.prettier-vscode"
    },
 ...
}
```

# storybook설정