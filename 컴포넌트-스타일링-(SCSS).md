# 컴포넌트 스타일링 (SCSS)
yarn add를 통해 sass를 설치했다. 빌드할때 자동으로 `npm install`이 실행되므로 따로 설치해줄건 없음. scss파일의 위치는 frontend/src/components/scss에 위치한다.

색상은 다음 링크를 참조하고자 한다. https://www.color-hex.com/

## Color.scss
모든 색상은 여기에 작성한다. 그러므로 새로 작성하는 scss 파일에서 색상을 사용하기 위해 상단에 `@import "Color";`를 통해 임포트한다. 변수를 만들때는 이름 앞에 $을 붙이면 된다.