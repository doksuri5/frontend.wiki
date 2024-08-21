### type vs interface

- 객체 정의  : interface
- 컴포넌트 Props : type

### 함수

- `함수 표현식` 기준
- 함수 선언문 `components` , `page`
    - 컴포넌트 생성 시에는 스니펫 사용 (스니펫 공유 필요)

### 파일명/ 포맷

- tsx가 없을 경우 `.ts` 확장자를 사용합니다.
- 기본적으로 목적에 맞게 [Next.js file Convention](https://nextjs.org/docs/app/api-reference/file-conventions) 을 지킵니다.
- Next 폴더명은 app router 의 url path 가 되므로 [restful url](https://medium.com/tech-pentasecurity/restful-api-%EB%84%A4%EC%9D%B4%EB%B0%8D-7c81bdb9da63) 규칙에 맞게 `kebab case` 로 짓습니다.


***

- 한 파일 당 최대 `300줄` 넘지 않게 작성합니다.
- 타입은 최대한 `any`가 없도록 작성합니다.
- 최대한 누가 봐도 알아볼 수 있는 `명시적인 변수와 함수명` 짓습니다.
- **함수 내 선언 순서** (ex. useState, useEffect, 함수 등)
    - 내부 import > 외부 import > 내부 함수
    - 내부 import는 보편적으로 store를 의미
    - 외부에서 import 해온 것을 먼저 사용합니다. (ex. useState, useEffect, useRef 등)
    - 그 후, 내부에서 선언한 함수를 차례로 작성합니다.
    
    ```tsx
    // 예시이며, import 구문은 생략합니다.
    
    const TestComponents: React.FC = () => {
      const countStore = useContext(CountStore);
      const [number, setNumber] = useState<number>(0);
      const divRef = useRef<any>(null);
      const handleClick = (e: any) => {
        console.log(e);
      };
      // ...이하 생략
    };
    ```
    

- **eslint-plugin-import를 이용해 import 순서 지정**
    - import 순서는 아래와 같으며, 순서 마다 개행(enter)합니다.
        1. 패키지, 라이브러리
        2. layout, api, utils
        3. container, components, 내부 폴더의 컴포넌트
        4. 나머지 (ex. 이미지, store, styled, types)
        5. 최대한 같은 카테고리 끼리 묶는 것을 권장하지만, 컴포넌트 구조에 따라 import 순서를 바꾸는 것이 더 알아보기 쉽다면 유동적으로 순서를 바꾸어도 괜찮습니다.
    ```tsx
    // 패키지, 라이브러리 
    import Reactfrom "react";
    import Routerfrom "next/router";
    import styled, { css }from "styled-components";

    // layout,api,utils
    import themefrom "layout/theme";
    import*as AuthAPIfrom "api/Auth";
    import { StorageSetToken }from "utils/Storage";

    // container, components 
    import MainContainerfrom "container/Main";
    import Layoutfrom "components/layout";
    import HomeIconfrom "./HomeIcon";
    import SearchProductsfrom "./fragment/SearchProducts";

    import CountStorefrom "stores/Count";
    import { Button, Icon }from "./Social.styled";
    ```