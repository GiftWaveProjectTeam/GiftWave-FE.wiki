230623

## 문제
![다운로드 (3)](https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124547871/18bcb0fb-bf41-405f-bc87-adde79d8a6d0)

vanilla-extract-css로 스타일링을 하기로 해서 테스트를 위해 적용시켜보았는데, compile에러가 떴다.

## 시도

```
Error: You forgot to add 'mini-css-extract-plugin'
```

따라서 에러메세지에서 언급된 패키지파일을 설치하면 문제를 해결할 수 있었지만, 추가적인 설치가 있어야한다는 것이 납득이 안됐다.

바닐라 익스트랙 [공식문서](https://vanilla-extract.style/documentation/integrations/next/)상에서 next.js에 적용하는 방법은, 

```
yarn add -D @vanilla-extract/next-plugin
```

으로 상기 에러메세지의 `mini-css-extract-plugin` 의 설치가 꼭 필요한지에 대한 의문이 생겼다. 추가적인 플러그인의 설치가 필요했다면 공식문서상에 언급이 되어있었을텐데, 아마 프로젝트 구조의 다른 부분에서 문제가 생겨 해당 에러메세지가 나오게 되었다고 생각했다.

## 해결 및 알게된 점

따라서 [vanilla-extract의 github issue](https://github.com/vanilla-extract-css/vanilla-extract/issues/1101)를 살펴보던 중 비슷한 에러 메세지를 보게되었다.

프로젝트 폴더 구조

![다운로드 (2)](https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124547871/793f2627-6891-48a3-9320-4b9df24dfcd2)


next 13 부터는 create next app 으로 프로젝트 파일 생성시 app directory가 자동으로 생성된다.

그러나 프로젝트 폴더/파일 구조를 짜면서 app 디렉토리를 삭제하고, 이전의 구조로 만들다 보니, app directory가 존재하지 않아서 발생하는 문제라고 생각했다.

따라서 next 설정파일을 다음과 같이 변경해주었다.

next.config.js
```tsx
const { createVanillaExtractPlugin } = require("@vanilla-extract/next-plugin");
const withVanillaExtract = createVanillaExtractPlugin();

/** @type {import('next').NextConfig} */
const nextConfig = {
  experimental: {
    appDir: false,
  },
};

module.exports = withVanillaExtract(nextConfig);
```

appDir를 false로 설정해줌으로써, app 이라는 directory가 없음을 컴퓨터에게 알려주었고, 해당에러를 해결할 수 있었다.