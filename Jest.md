## 테스트의 종류
  - 단위 테스트
    - 개별 메서드, 클래스를 테스트 하는 방식
  - 서비스 테스트(통합 테스트)
    - 단위 테스트의 모듈들을 통합하는 과정에서 발생할 수 있는 오류를 검증하는 테스트
    - 통합 테스트는 다른 의존성이 많이 발생하고, 통합 테스트를 유지보수 하는 것이 개발 속도를 늦출 수 있음.
  - UI 테스트(인수 테스트)
    - 사용자의 요구사항을 만족하는지에 대한 테스트 (실제 사용자 입장에서의 동작 테스트)
  - 참고<br>
    ![테스트 피라미드](http://www.testingreferences.com/pyramids/Bagmar2012.jpg)

## Jest 란?
  - 페이스북에서 만든 테스트 프레임워크
  - [jestjs.io](https://jestjs.io)

## Jest와 다른 테스트 프레임워크의 비교
  - Jest가 제공하는 기능
    - Javascript와 Node 모듈에 대한 강력한 [Mock 기능](https://jestjs.io/docs/en/mock-functions.html)으로 코드를 쉽게 격리하여 단위 테스트할 수 있음
    - Mocha등의 다른 테스트 프레임워크에 비해 테스트를 시작하기 위한 설정이 비교적 적은편
    - 테스트를 샌드박스에서 동시 실행하여 더 빠르게 실행 가능
    - 페이스북이 만든 자바스크립트 정적 타입 검사기인 Flow를 이용하여 정적 분석 수행 가능
    - Jasmine의 Assertion을 지원하여 모듈성, 구성 가능성, 적응성 등을 제공
  - Jest나 Jasmine, Mocha 등 최신 테스트 프레임워크는 큰 차이는 없으니 테스트 하고자 하는데에 더 적합한<br>
    필요한 기능이 있는 테스트 프레임워크를 선택하면 될듯 함.

## [Jest 사용 설정](https://jestjs.io/docs/en/getting-started)
  - package.json에 jest 의존성 추가
  - test를 jest로 실행
  - [Jest Configuration](https://jestjs.io/docs/en/configuration)
    - 기본적으로 __test__ 디렉터리 하위의 Script들을 테스트 함. 

## Jest를 이용한 단위 테스트
  - 단위 테스트 작성을 위한 [expect](https://jestjs.io/docs/en/expect)
  - [codesandbox 샘플](https://codesandbox.io/s/n9m2w9q8x0?from-embed)
  - 테스트 결과
    ```
        > jest@1.0.0 test C:\dev\react\react-quickly-master\ch16\jest
        > jest

        FAIL  __tests__\generate-password.test.js
        ● method generatePassword › fail test

            expect(received).toMatch(expected)

            Expected value to match:
            "ffff"
            Received:
            "t8mebl9c"

            at Object.<anonymous> (__tests__/generate-password.test.js:14:22)
                at new Promise (<anonymous>)
            at process._tickCallback (internal/process/next_tick.js:68:7)

        method generatePassword
            √ returns a generated password of lower-case characters and numbers with the length of 8 (2ms)
            × fail test (1ms)

        Test Suites: 1 failed, 1 total
        Tests:       1 failed, 1 passed, 2 total
        Snapshots:   0 total
        Time:        1.332s
        Ran all test suites.
        npm ERR! Test failed.  See above for more details.
    ```

## UI 테스트
  - [TestUtils](https://reactjs.org/docs/test-utils.html)
    - React 가상 DOM을 이용하여 jsdom으로 구현한 브라우저와 유사한<br>
      자바스크립트 테스트 환경을 통해 가상 DOM에 접근하여 테스트하는 방식
      ```javascript
      describe('HelloWorld', ()=>{
        const TestUtils = require('react-dom/test-utils')
        const React = require('react')

        it('has props', (done)=>{

          class HelloWorld extends React.Component {
            render() {
              return <div>{this.props.children}</div>
            }
          }
          let hello = TestUtils.renderIntoDocument(<HelloWorld>Hello Node!</HelloWorld>)
          expect(hello.props).toBeDefined()
          console.log('my hello props:', hello.props) // my div: Hello Node!

          done()
        })
      })
      ```
  - [Snapshot 테스트](https://jestjs.io/docs/en/snapshot-testing)
    - 테스트 수행 시 Snapshot을 만들어두고 다음번 테스트를 수행할 때에 Snapshot과 비교하여 테스트
    - 만약 변경된 사항이 반영되어야 하는 내용이면 snapshot을 업데이트 할 수 있도록 업데이트 옵션을 추가하여 test를 수행해야 함.
    - Snapshot 테스트는 다양한 라이브러리를 통해 가능
      - [Enzyme](https://airbnb.io/enzyme/)
        : airbnb에서 만든 오픈소스 테스트 유틸
      - [react-testing-library](https://testing-library.com/docs/react-testing-library/intro)
      - [react-test-renderer](https://ko.reactjs.org/docs/test-renderer.html)
    - [react-testing-libray를 사용한 샘플](https://codesandbox.io/s/7km6jpxjwq)
      - MyComponent.js
      ```javascript
      import React from "react";

      export const MyComponent = () => <div>This is a cffustom component</div>;

      export default MyComponent;
      ```
      - MyComponent.test.js
      ```javascript
      import React from "react";
      import { render } from "react-testing-library";

      import MyComponent from "./MyComponent";

      describe("MyComponent", () => {
        it("should render without crashing", () => {
          render(<MyComponent />);
        });

        it("should match the snapshot", () => {
          const { container } = render(<MyComponent />);

          expect(container.firstChild).toMatchSnapshot();
        });
      });

      ```
      - MyComponent.test.js.snap
      ```javascript
      // Jest Snapshot v1, https://goo.gl/fbAQLP

      exports[`MyComponent should match the snapshot 1`] = `
      <div>
        This is a cffustom component
      </div>
      `;
      ```
      - 테스트 결과 (Snapshot 생성 후 내용 변경이 된 경우)
      ```
        FAIL src/MyComponent.test.js
        MyComponent
            √ should render without crashing (19ms)
            × should match the snapshot (12ms)

        ● MyComponent › should match the snapshot

            expect(value).toMatchSnapshot()

            Received value does not match stored snapshot "MyComponent should match the snapshot 1".

            - Snapshot
            + Received

            <div>
            -   This is a custom component
            +   This is a cffustom component
            </div>

            12 |     const { container } = render(<MyComponent />);
            13 |
            > 14 |     expect(container.firstChild).toMatchSnapshot();
                |                                  ^
            15 |   });
            16 | });
            17 |

            at Object.toMatchSnapshot (src/MyComponent.test.js:14:34)

        › 1 snapshot failed.
        Snapshot Summary
        › 1 snapshot failed from 1 test suite. Inspect your code changes or re-run jest with `-u` to update them.

        Test Suites: 1 failed, 1 total
        Tests:       1 failed, 1 passed, 2 total
        Snapshots:   1 failed, 1 total
        Time:        2.778s
        Ran all test suites.

      ```