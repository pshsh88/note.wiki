## HTML
* [Html Entity List](https://www.freeformatter.com/html-entities.html)
* [W3C Validator](https://validator.w3.org/)

## CSS
* Selector
  * https://www.w3schools.com/cssref/css_selectors.asp
  * https://code.tutsplus.com/ko/tutorials/the-30-css-selectors-you-must-memorize--net-16048
* CSS 선언 방식
  * inline
    ```html
    <div style="color: red;">test2</div>
    ```
  * embedded
    ```html
    <head>
        <style>
            div {
                color: red;
            }
        </style>
    </head>
    <body>
        <div>test1</div>
        <div>test2</div>
    </body>
    ```
  * link
    ```html
    <head>
        <link rel="stylesheet" href="/css/test.css">
    </head>
    <body>
        <div>test1</div>
        <div>test2</div>
    </body>
    ```
   * block/inline element
     * block
       - DIV, H1, P, ..
       - 사용 가능한 최대 너비로 지정됨
       - 크기 지정 가능
       - width:100%; height:0; 로 시작
       - 수직으로 쌓임
       - margin, padding 위,아래,좌,우 사용 가능
     * inline
       - SPAN, IMG
       - 필요한만큼의 너비 사용
       - 크기 지정 불가
       - width:0; height:0; 로 시작
       - 수평으로 쌓임
       - margin, padding 위, 아래는 사용 불가

## 유용한 Tip
* 이모지 관련
  * [이모지 버전 히스토리](https://unicode.org/emoji/charts/emoji-versions.html)
  * [이모지 입력 테스트](https://www.iemoji.com/)