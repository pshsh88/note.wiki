#### const, let
* const는 불변 상수 선언, let은 변수 선언에 사용
* 기존의 var는 function scope 이나, let과 const는 block scope 이다.

#### Array function
* this 참조의 차이가 있기 때문에 기존 function 을 대체할 수는 없음
  * 일반 함수는 자신이 종속된 객체를 this로 가리키며, 화살표 함수는 자신이 종속된 인스턴스를 가리킴.
    ``` javascript
    function Test1() {
        this.a = 'A';
        return {
           a: 'AA',
           b: function() {
              console.log(this.a);
           }
        }
    }
    const test1 = new Test1();
    test1.b(); // AA

    function Test2() {
        this.a = 'A';
        return {
           a: 'AA',
           b: () => {
              console.log(this.a);
           }
        }
    }

    const test1 = new Test2();
    test1.b(); // A
    ```
