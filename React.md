## 개발 환경 설정
* Node.js : Javascript Runtime
* Yarn : 패키지 매니저
* VS Code : 에디터
* Git : 형상 관리
* 기타 : codesandbox.io -> 웹브라우저에서 edit

## React의 필요성?
* 사용자의 인터렉션에 의한 변경들을 DOM을 직접 컨트롤하여 반영해야 함.
  - 인터렉션이 많은 웹페이지인 경우에 DOM 조작이 더 복잡하고 유지보수가 어려워짐
* Backbone, Angular 등은 이런 문제를 해결하기 위해 Data 변경에 따른 DOM 조작을 간소화
* React는 더 나아가 어떤 DOM 조작을 할 지 신경쓰지 않을 수 있도록 아예 다 새로 그리는 방식으로 발전시킴
  - Virtual DOM으로 전체를 다시 그리는 성능에 대한 보완도 함.

## React Docs
* [reactjs docs](https://reactjs.org/docs/getting-started.html)

## [JSX](https://reactjs.org/docs/introducing-jsx.html)
* HTML 형태로 입력하지만 javascript 로 변환되어 처리 됨 (https://babeljs.io/ 에서 테스트 가능)
* 컴포넌트 내부 DOM 트리 구조를 하나의 부모 Element로 리턴해야 함.
* [Fragment](https://reactjs.org/docs/fragments.html)<br>
  : 불필요한 div로 감싸지 않고 Fragment로 처리 가능<br>
  : <React.Fragment></React.Fragment> 또는 <> </><br>
   ```javascript
   render() {
     return (
       <React.Fragment>
         <ChildA />
         <ChildB />
         <ChildC />
       </React.Fragment>
     );
   }
   ```
* JSX 내에 { } 로 자바스크립트 표현식 사용 가능.
  * if문은 사용 불가능. 삼항 연산자로 처리하거나 외부에서 처리해서 전달
* style 적용
  * 문자열 형태로 적용불가. 
      ```javascript
      render() {
        const style = {
          backgroundColor: 'gray',
          border: '1px solid black'
        }
        return (
          <div>
            <div style={style}></div>
          </div>
        );
      }
      ```
  * css 파일 import 해서도 적용 가능
      ```javascript
      import './App.css';
      ```
* class 대신 className 사용
  * class가 Javascript에 존재하는 키워드이기 때문
* JSX에서는 HTML 태그를 항상 닫아주어야 함.
  * Virtual DOM 트리 구조 생성 이슈
* 주석
  * Element 밖에서는 { /* */ } 로 자바스크립트 표현식과 같이 사용
    ```javascript
    return (
       <div>
          { /* 주석 가능 */ }
       </div>
    );
    ```
  * self-closed Element 에서는 태그 안에서 // 또는 /* */ 와 같이 주석 처리 가능.
    ```javascript
    return (
        <div
           // 주석 가능
           /* 주석 가능 */
        />
    );
    ```

## [Component](https://reactjs.org/docs/components-and-props.html)
* functional component
  * ES6의 Class를 사용하지 않고 function 형태로 정의한 Component
  * Compoent의 Life Cycle API 및 state 관리를 위해서는 Class로 정의해야 함.
  * 단순 props 전달만 받는 간단한 Component 작성 시 사용. 
    * React 16.8 version 부터는 functional Component도 state 관리가 가능해짐.
      * [react hooks의 useState](https://reactjs.org/docs/hooks-state.html) 사용
      ```
        import React, { useState } from 'react';

        function Counter () {
            const numberState = useState(0);
            const number = numberState[0];
            const setNumber = numberState[1];

            const onIncrease = () => {
                setNumber(prevNumber => prevNumber + 1); // 함수형 업데이트도 가능
            }

            const onDecrease = () => {
                setNumber (number - 1);
            }

            return (
                <div>
                    <h1>{number}</h1>
                    <button onClick={onIncrease}>+1</button>
                    <button onClick={onDecrease}>-1</button>
                </div>
            )
        }

        export default Counter;
      ```
* props
  * 문자열 이외의 값 전달 시에는 { } 로 감싸서 전달해야 함.
  * [functional component](https://velopert.com/2994) 를 사용하는 경우에는<br>
    props를 구조분해 하는 경우 {} 로 분해하여 전달하여 props. 으로 참조하지 않고 바로 참조 가능<br>
    ```javascript
    function TestComponent() {
       return <div>{props.name} {props.desc}</div>
    }
    function TestComponent({name, desc}) {
       return <div>{name} {desc}</div>
    }
    ```
  * props.children 은 Compoent 사이의 값을 의미
    ```javascript
    function App() {
      return (
        <Wrapper>
          <Hello/>  -> children
        </Wrapper>
      );
    }
    function Wrapper ({children}) {
        return <div>{children}</div>
    }
    ```
  * ES6 stage-2 의 transform-class-properties 문법으로 default 초기화 가능
    ```
    class TestComponent extends Component {
       static defaultProps = {
          name: 'default name'
       }
       ...
    }
    ```
  * [propTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)
    * number, string 뿐 아니라 oneOf, arrayOf, shape등 디테일하게 가능

* [state](https://reactjs.org/docs/state-and-lifecycle.html)
  * this.setState
    ```
    this.setState({
       수정할 필드 이름: 값, 
       ...
    })
    ```
  * 초기 state 정의
    * constructor 에서도 가능하나 transform-class-properties 문법으로도 가능.
      ```
      class Test extends Component {
         state = {
            test: 0
         }
         ...
      }
      ```
  * state 값 업데이트 시 직접 접근으로 하는 경우 컴포넌트 리렌더링이 트리거링 되지 않으므로 주의
    * this.forceUpdate() 로 강제 리렌더링은 가능하나 비효율적

* [ref](https://reactjs.org/docs/refs-and-the-dom.html)
  * DOM에 참조해야 할 일이 있을때 사용
  * functional component에서는 [useRef](https://reactjs.org/docs/hooks-reference.html#useref)를 사용해야 함.
  * 리렌더링에 연관 없는 값을 관리하고 싶을때에도 사용경 설정
* Node.js : Javascript Runtime
* Yarn : 패키지 매니저
* VS Code : 에디터
* Git : 형상 관리
* 기타 : codesandbox.io -> 웹브라우저에서 edit

## React의 필요성?
* 사용자의 인터렉션에 의한 변경들을 DOM을 직접 컨트롤하여 반영해야 함.
  - 인터렉션이 많은 웹페이지인 경우에 DOM 조작이 더 복잡하고 유지보수가 어려워짐
* Backbone, Angular 등은 이런 문제를 해결하기 위해 Data 변경에 따른 DOM 조작을 간소화
* React는 더 나아가 어떤 DOM 조작을 할 지 신경쓰지 않을 수 있도록 아예 다 새로 그리는 방식으로 발전시킴
  - Virtual DOM으로 전체를 다시 그리는 성능에 대한 보완도 함.

## React Docs
* [reactjs docs](https://reactjs.org/docs/getting-started.html)

## [JSX](https://reactjs.org/docs/introducing-jsx.html)
* HTML 형태로 입력하지만 javascript 로 변환되어 처리 됨 (https://babeljs.io/ 에서 테스트 가능)
* 컴포넌트 내부 DOM 트리 구조를 하나의 부모 Element로 리턴해야 함.
* [Fragment](https://reactjs.org/docs/fragments.html)<br>
  : 불필요한 div로 감싸지 않고 Fragment로 처리 가능<br>
  : <React.Fragment></React.Fragment> 또는 <> </><br>
   ```javascript
   render() {
     return (
       <React.Fragment>
         <ChildA />
         <ChildB />
         <ChildC />
       </React.Fragment>
     );
   }
   ```
* JSX 내에 { } 로 자바스크립트 표현식 사용 가능.
  * if문은 사용 불가능. 삼항 연산자로 처리하거나 외부에서 처리해서 전달
* style 적용
  * 문자열 형태로 적용불가. 
      ```javascript
      render() {
        const style = {
          backgroundColor: 'gray',
          border: '1px solid black'
        }
        return (
          <div>
            <div style={style}></div>
          </div>
        );
      }
      ```
  * css 파일 import 해서도 적용 가능
      ```javascript
      import './App.css';
      ```
* class 대신 className 사용
  * class가 Javascript에 존재하는 키워드이기 때문
* JSX에서는 HTML 태그를 항상 닫아주어야 함.
  * Virtual DOM 트리 구조 생성 이슈
* 주석
  * Element 밖에서는 { /* */ } 로 자바스크립트 표현식과 같이 사용
    ```javascript
    return (
       <div>
          { /* 주석 가능 */ }
       </div>
    );
    ```
  * self-closed Element 에서는 태그 안에서 // 또는 /* */ 와 같이 주석 처리 가능.
    ```javascript
    return (
        <div
           // 주석 가능
           /* 주석 가능 */
        />
    );
    ```

## [Component](https://reactjs.org/docs/components-and-props.html)
* functional component
  * ES6의 Class를 사용하지 않고 function 형태로 정의한 Component
  * Compoent의 Life Cycle API 및 state 관리를 위해서는 Class로 정의해야 함.
  * 단순 props 전달만 받는 간단한 Component 작성 시 사용. 
    * React 16.8 version 부터는 functional Component도 state 관리가 가능해짐.
      * [react hooks의 useState](https://reactjs.org/docs/hooks-state.html) 사용
      ```
        import React, { useState } from 'react';

        function Counter () {
            const numberState = useState(0);
            const number = numberState[0];
            const setNumber = numberState[1];

            const onIncrease = () => {
                setNumber(prevNumber => prevNumber + 1); // 함수형 업데이트도 가능
            }

            const onDecrease = () => {
                setNumber (number - 1);
            }

            return (
                <div>
                    <h1>{number}</h1>
                    <button onClick={onIncrease}>+1</button>
                    <button onClick={onDecrease}>-1</button>
                </div>
            )
        }

        export default Counter;
      ```
* props
  * 문자열 이외의 값 전달 시에는 { } 로 감싸서 전달해야 함.
  * [functional component](https://velopert.com/2994) 를 사용하는 경우에는<br>
    props를 구조분해 하는 경우 {} 로 분해하여 전달하여 props. 으로 참조하지 않고 바로 참조 가능<br>
    ```javascript
    function TestComponent() {
       return <div>{props.name} {props.desc}</div>
    }
    function TestComponent({name, desc}) {
       return <div>{name} {desc}</div>
    }
    ```
  * props.children 은 Compoent 사이의 값을 의미
    ```javascript
    function App() {
      return (
        <Wrapper>
          <Hello/>  -> children
        </Wrapper>
      );
    }
    function Wrapper ({children}) {
        return <div>{children}</div>
    }
    ```
  * ES6 stage-2 의 transform-class-properties 문법으로 default 초기화 가능
    ```
    class TestComponent extends Component {
       static defaultProps = {
          name: 'default name'
       }
       ...
    }
    ```
  * [propTypes](https://reactjs.org/docs/typechecking-with-proptypes.html)
    * number, string 뿐 아니라 oneOf, arrayOf, shape등 디테일하게 가능

* [state](https://reactjs.org/docs/state-and-lifecycle.html)
  * this.setState
    ```
    this.setState({
       수정할 필드 이름: 값, 
       ...
    })
    ```
  * 초기 state 정의
    * constructor 에서도 가능하나 transform-class-properties 문법으로도 가능.
      ```
      class Test extends Component {
         state = {
            test: 0
         }
         ...
      }
      ```
  * state 값 업데이트 시 직접 접근으로 하는 경우 컴포넌트 리렌더링이 트리거링 되지 않으므로 주의
    * this.forceUpdate() 로 강제 리렌더링은 가능하나 비효율적
  * array 렌더링
    * array 렌더링은 리렌더링을 트리거링 하기 위해서는 array의 불변성을 유지하면서 변경을 해주어야 함.
      * 기존 array는 변경하지 않고 새 array에 값을 반영하여 처리
        ```javascript
        const testArrays = [1, 2, 3];
        [...testArrays, 4] 또는 testArrays.concat(4); 로 새로 생성된 값을 State로 세팅.
        ```
      * object도 마찬가지이다.
    * array 렌더링 시에는 리렌더링 효율을 위해 key를 꼭 지정해주어야 함.
      ```javascript
      import React from 'react';

      function User({user}) {
          return (
              <div>
                  <b>{user.username}</b> <span>({user.email})</span>
              </div>
          )
      }

      function UserList() {
          const users=[
              {
                  id:1,
                  username: 'test1',
                  email: 'test1@naver.com'
              },
              {
                  id:2,
                  username: 'test2',
                  email: 'test2@naver.com'
              }
          ]

          return (
              <div>
                  {
                      users.map(
                          user => (<User user={user} key={user.id}/>)
                      )
                  } 
              </div>
          )
      }

      export default UserList;
      ```

* [ref](https://reactjs.org/docs/refs-and-the-dom.html)
  * DOM에 참조해야 할 일이 있을때 사용
  * functional component에서는 [useRef](https://reactjs.org/docs/hooks-reference.html#useref)를 사용해야 함.
  * 리렌더링에 연관 없는 계속해서 유지되는 값을 관리하고 싶을때에도 사용할 수 있음.

## [Event](https://reactjs.org/docs/events.html)
* 이벤트 사용 시 주의 사항
  * 이름은 camelCase로 작성
  * 이벤트 설정 시 함수 형태로 전달
  * DOM 요소에만 이벤트 설정 가능
* 이벤트 바인딩 방식 1 - Element에 직접 설정
  ```javascript
  renturn () {
     ...
     <input onChange={
          (e) => {
               console.log(e)
           }
       }
     />
     ...
  }
  ```
* 이벤트 바인딩 방식 2 - 메서드 정의하여 설정
  ```javascript
  class Test extends Component {
     ..
     constructor(props) {
         super(props);
         this.handleChange = this.handleChange.bind(this);
     }

     handleChange(e) {
        console.log(e)
     }
     renturn () {
        ...
        <input onChange={this.handleChange}/>
        ...
     }
  }
  ```
* 이벤트 바인딩 방식 3 - Property Initializer Syntax 사용
  * this 참조를 편하게 할 수 있음.
  ```javascript
  class Test extends Component {
     ..
     handleChange = (e) => {
        // this 참조 가능
        console.log(e)
     }
     renturn () {
        ...
        <input onChange={this.handleChange}/>
        ...
     }
  }  
  ```