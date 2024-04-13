# 📸 : PhotoBooth-app WIKI
___

<h2> 1. 표기법 및 규칙 </h2>

### 기본 표기법 정리
- 카멜 케이스(camelCase): 폴더명, js 파일, 변수명, 함수명
- 파스칼 케이스(PascalCase): vue 파일명, vue 코드내 컴포넌트 선언(ex: \<PascalCase />)
- 케밥 케이스(Kebab-case): 클래스명

### 클래스명 정의
케밥 케이스(Kebab-case)로 표기합니다.

각 페이지의 최상단 div에는 해당하는 페이지를 포괄하는 클래스명으로 기재합니다.

페이지명-page / 컴포넌트명-comp / 레이아웃명-layout
\<div class="notice-page">...</div> // 페이지 클래스

\<div class="notice-item-comp">...</div> // 컴포넌트 클래스

\<div class="default-layout">...</div> // 레이아웃 클래스 
클래스 작성 시 아래의 규칙을 따르고 있습니다.

기능-wrapper(무형) / 기능-box(유형) / 기능-btn 형태로 감싸줍니다.  
해당 영역이 사용하는 기능을 명확히 알 수 있도록 표기합니다.  
>      <div class="input-wrapper"> // 무형의 형태를 단순히 감싸야 할 때 사용(포괄적)  
>          <div class="input-box" id="name"> // 유형의 형태를 감싸야 할 때 사용  
>             <button class="submit-btn">전송</button> // 해당 영역에 대한 기능을 명확히 표기  

 
### 변수, 함수 정의
카멜 케이스(camelCase)로 표기합니다.  
변수명, 함수명 작명시 기능이나 역할이 유추될 수 있도록 정의합니다. (ex: onClickSubmit());  
함수의 경우 주석은 필수이며 변수명이 헷갈릴 수 있다면 주석을 추가합니다. (ex: /** 설명 **/)  
props, emit  
  - 템플릿 내에 표기: 케밥 케이스  

  - 컴포넌트 내에 표기: 카멜 케이스  

api url 목록, 기타 자주쓰는 함수는 util 폴더 아래에 js 파일에 공통화하여 다함께 사용할 수 있도록 관리합니다.  

### 기타
- script import 순서  
1. node_modules
2. 컴포넌트
3. 변수 또는 함수(외부)

- 이미지 파일 경로  
  - public/asstes 하위 경로

___
<h3> 2. 설계</h3>

[프로토타입 : figma](https://www.figma.com/file/hKOzJr7OiM453PgYdrblSK/PhotoBooth-Project?type=design&node-id=0%3A1&mode=design&t=HlQnOkUNve36JOoV-1)
