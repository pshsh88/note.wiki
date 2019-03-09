## 개발 환경 설정
- Node.js : Javascript Runtime
- Yarn : 패키지 매니저
- VS Code : 에디터
- Git : 형상 관리

## JSX
- 컴포넌트 내부 DOM 트리 구조를 하나의 부모 Element로 리턴해야 함.
- [Fragment](https://reactjs.org/docs/fragments.html)
  : 불필요한 div로 감싸지 않고 Fragment로 처리 가능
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
 - JSX 내에 { } 로 자바스크립트 표현식 사용 가능