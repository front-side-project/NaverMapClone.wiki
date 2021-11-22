# 목차

## 1. [프로젝트 구성](#프로젝트-구성)
## 2. [eslint prettier설정](#eslint-prettier설정)
## 3. [storybook설정](#storybook설정)
## 4. [Alias설정](#Alias설정)

# 프로젝트 구성

create-react-app의 Typescript template를 사용했다.

```bash
npx create-react-app react-app --template typescript
```

# eslint prettier설정

(출처: https://velog.io/@kmlee95/React-Typescript-eslint-prettier%EC%84%A4%EC%A0%95)

필요한 패키지들을 설치해준다.

```bash
yarn add eslint@7.11.0 prettier --dev 
yarn add @typescript-eslint/eslint-plugin @typescript-eslint/parser --dev 
yarn add eslint-config-airbnb --dev 
yarn add eslint-config-prettier eslint-plugin-prettier --dev
```


- `@typescript-eslint/eslint-plugin`: TypeScript관련 lint설정 플러그인
- `@typescript-eslint/parser`: Typescript 파싱용 플러그인
- `eslint-config-airbnb`: airbnb 코드 컨벤션 플러그인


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

루트 디렉토리에서 다음 명령어를 입력해준다.

```bash
npx sb init
```

## 문제점

create-react-app으로 설치되는 react-scripts에서는 babel-loader 8.1.0버전을 사용한다.

그러나 storybook init으로 설치하는 babel-loader는 8.2.2버전이다.

버전을 맞춰주기 위해 node_modules의 babel-loader를 삭제한 후 새로 설치해 준다.

```bash
yarn add babel-loader@8.1.0
```

다음 명령어로 storybook을 실행시킬 수 있다.

http://localhost:6006에 열린다.

```bash
yarn storybook
```

# Alias설정
(출처: https://tigger.dev/entry/React-CRA-Typescript-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-Module-Alias-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0)

## craco를 활용한 alias설정

tsconfig.json에 직접 path를 설정하면 컴파일 도중에 설정이 초기화 되는 이슈가 있어 craco라는 라이브러리를 활용해서 셋업해야합니다.

필요한 라이브러리를 설치합니다.

```bash
yarn add @craco/craco
yarn add craco-alias --dev
```

루트 디렉토리에 tsconfig.paths.json파일을 만들어 줍니다.

## tsconfig.paths.json
```json
{
  "compilerOptions":{
     "baseUrl":".",
     "paths":{
        "@src/*":[
           "src/*"
        ],
        "@components/*":[
           "src/components/*"
        ]
     }
  }
}
```

다음으로 craco.config.js파일을 만들어 줍니다. 

tsconfig에 tsconfig.paths.json과 craco-alias라이브러리를 세팅해줍니다.

## craco.config.js
```javascript
// eslint-disable-next-line @typescript-eslint/no-var-requires
const CracoAlias = require('craco-alias'); 

module.exports = { 
  plugins: [ 
    { 
      plugin: CracoAlias, 
      options: { 
        source: 'tsconfig', 
        baseUrl: '.', 
        tsConfigPath: 'tsconfig.paths.json', 
        debug: false, 
      }, 
    }, 
  ], 
}
```

위에 만들어준 파일들을 tsconfig.json에 추가해줍니다.

extends와 include에 추가해줬습니다.
## tsconfig.json
```json
{
  "extends": "./tsconfig.paths.json",
  "compilerOptions": {
    "target": "es5",
    "lib": [
      "dom",
      "dom.iterable",
      "esnext"
    ],
    "allowJs": true,
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "noFallthroughCasesInSwitch": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": [
    "src",
    "craco.config.js"
  ]
}

```

마지막으로 package.json에 있는 scripts를 react-scripts에서 craco로 수정해줍니다.
## package.json
```json
...
  "scripts": {
    "start": "craco start",
    "build": "craco build",
    "test": "craco test",
    "eject": "react-scripts eject",
  },
...
```

## storybook alias설정
(출처: https://bugtypekr.tistory.com/84)

tsconfig-paths-webpack-plugin을 설치해 준다.

```bash
yarn add tsconfig-paths-webpack-plugin --dev
```

.storybook/main.js에 TsconfigPathsPlugin을 추가해준다.

```javascript
const TsconfigPathsPlugin  = require('tsconfig-paths-webpack-plugin')

module.exports = {
  "stories": [
    '../src/**/*.stories.mdx',
    '../src/**/*.stories.@(js|jsx|ts|tsx)',
    '../src/**/**/*.stories.@(js|jsx|ts|tsx)',
  ],
  "addons": [
    "@storybook/addon-links",
    "@storybook/addon-essentials",
    "@storybook/preset-create-react-app"
  ],
  webpackFinal: async (config) => {
    config.resolve.plugins.push(new TsconfigPathsPlugin({}));
    return config;
  },
}
```
# 셋업 후 버전 체크
react-script와 yarn add로 설치한 패키지가 버전이 달라서 실행이 안될수도 있습니다.

해당 경우에 버전을 맞춰서 설정해야 합니다.

https://velog.io/@qhgus/React-ESLint-prettier-%EC%84%B8%ED%8C%85-%ED%9B%84-%EC%97%90%EB%9F%ACcontext.getPhysicalFilename-is-not-a-function

# eslint 설정 오류
설정 후 다음과 같은 오류가 생긴다면 eslint를 upgrade해줘야 한다.

```
npm upgrade -R eslint
```

https://velog.io/@qhgus/React-ESLint-prettier-%EC%84%B8%ED%8C%85-%ED%9B%84-%EC%97%90%EB%9F%ACcontext.getPhysicalFilename-is-not-a-function

위 과정에서 오류가 나면 

`react-script: 4.0.3`기준으로 아래와 같이 라이브러리 버전을 맞춘 후 `node-modules`와 `yarn.lock`을 삭제 후 다시 설치 한다.

```
  "devDependencies": {
    "@typescript-eslint/eslint-plugin": "^5.3.1",
    "@typescript-eslint/parser": "^5.3.1",
    "craco-alias": "^3.0.1",
    "eslint": "7.11.0",
    "eslint-config-airbnb": "^19.0.0",
    "eslint-config-prettier": "^8.3.0",
    "eslint-plugin-prettier": "^4.0.0",
    "prettier": "^2.4.1"
  }
```


# lint-staged
커밋 전 eslint를 확인하는 lint-staged를 설정한다.

```
npx mrm lint-staged
```

https://velog.io/@do_dadu/husky-lint-staged%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90-sub-ESLint-%EC%9E%90%EB%8F%99%ED%99%94%ED%95%98%EA%B8%B0