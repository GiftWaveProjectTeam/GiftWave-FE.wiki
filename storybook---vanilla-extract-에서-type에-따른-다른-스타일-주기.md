## 문제 
vanilla-extract은 className을 기준으로 style을 줄 수 있다. 
Storybook에서 size를 "small" | "medium" | "large" 3가지 기준으로 잡고 
![image](https://github.com/GiftWaveProjectTeam/GiftWave-FE/assets/124577334/7f5f525e-f5b5-4735-bbe0-86ca69ffe4b2)
다음 예시와 같이, size type에 따라 크기를 다르게 나타낼려면, vanilla-extract에서는 어떻게 나타내야 될까? 가 고민이었다.

Button.stories.ts 에서 이렇게 args에 타입을 입력하면, 해당 요소가 보이게 하고 싶었다. 
```tsx
export const Small: Story = {
  args: {
    size: "small",
    label: "Button",
  },
};

```

## 시도 및 고민 
### 1. className을 여러개 준다. 
```tsx
   className={['storybook-button', `storybook-button--${size}`, mode].join(' ')}
```
 Button 예시처럼 시도해보려 했다.
```tsx
   className={[base, className].join(' ')}
```
다음과 같이 진행했을 때는 작동하지 않았다. base는 기본 골격이었고, className은 props로 받은 size type이었다.

<br/>
<br/>

### 2. 공식문서 뒤져보기 

공식문서 중에, styleVariants 라는 메서드가 눈에 띄었다. 
설명에 의하면 "이는 구성 요소 소품을 스타일에 매핑하는 데 유용합니다. 예를 들면 다음과 같습니다."라는 말을 확인할 수 있었고,
나가 원하는 방식과 유사해보였다. 


Button.css.ts
```tsx
import { style, styleVariants } from "@vanilla-extract/css";

const base = style({
  fontWeight: 700,
  border: 0,
  borderRadius: "10px",
  display: "inline-block",
  lineHeight: 1,
});

export const sizeVariants = styleVariants({
  small: [
    base,
    {
      fontSize: "12px",
      padding: "10px 16px",
    },
  ],
  medium: [
    base,
    {
      fontSize: "14px",
      padding: "10px 20px",
    },
  ],
  large: [
    base,
    {
      fontSize: "16px",
      padding: "12px 24px",
      width: "350px",
    },
  ],
});

```

Button.tsx

```tsx
import { ReactNode } from "react";
import { sizeVariants } from "./Button.css";

interface ButtonProps {
  size: "small" | "medium" | "large";
  label?: string;
  type?: "button" | "reset" | "submit" | undefined;
  backgroundColor?: string;
}

export default function Button({
  size,
  label,
  backgroundColor,
  type,
  ...props
}: ButtonProps) {
  return (
    <button
      type={type}
      {...props}
      className={sizeVariants[size]}
      style={{ backgroundColor: `${backgroundColor}` }}
    >
      {label}
    </button>
  );
}

```
다음과적이 적용후 확인해본 결과, 내가원하는정보를 확인할 수 있었다.

## 정리
기능에 대한 단서는 공식문서에서 확인하는것이 가장 좋고 빠른거같다. 특히 vanilla-extract 같은 
사전 정보가 많이 없는 라이브러리 같은 경우, 공식문서 및 github에서 에러와 문제에 대한 해결방법이 잘나와 있다. 

