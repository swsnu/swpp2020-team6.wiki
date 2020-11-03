# Indentation

```
prettier indent: 4
editor indent: 4
```

# Naming

```
클래스: 대문자로 시작, camel case 
클래스 파일명(.js, .css)는 대문자로 시작, camel case
클래스 파일 제외한 파일명는 소문자로 시작하는 camel case
함수: 소문자로 시작하는 camel case
상수: 전부 대문자, 언더바로 구분. 
변수: 소문자. 언더바로 구분.  
```

# JSX: BEM

1. selector는 전부 소문자로 작성, '-'로 구분.

2. child element 없는 JSX component 콜할 때는 self-closing tag를 씁니다.

> < TodoList />

# Comment

1. 클래스 위에 헤더 코멘트 달아야 합니다.
2. 본인이 볼 목적으로 todo를 적을 때만 코드 옆에 적습니다.

> class Article { // TODO:

1. 나머지 경우에는 코드 위에 적습니다.

> /* 주석 */
>
> function() => { 이렇게 }

# Curly Bracket

if (condition) { code; }

# Trailing Comma

Use it all the time

