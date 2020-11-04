
How to do it
(다들 vscode에 prettier랑 eslint 플러그인 install했다고 가정하겠음. 안했으면 가서 하기)

1. 공식 레포를 vscode에서 연다. (2020-11-04 오후 11:00기준 올라가있는 버전이랑 같아야함)    
   같은 버전이 아니거나 다른 eslint setup 작업을 진행했다면 새로 git clone하기   

2. frontend 디렉토리로 이동    
   `cd frontend`    

3. package.json열어서 react랑 react-dom 버전 16.13.1로 바꿔주기    

4. yarn install

5. eslint 설치    
   `yarn add eslint –dev`    

6. eslint setting을 해준다.    
   `yarn run eslint -–init` (실습 시간때 했던 setting 그대로 사용)    
   (이 설정 단계가 끝나면 .eslintrc.js가 생성될 거다)

7. `.eslintrc.js` 연다.    
   아래 설정대로 extends, plugins, rules에다가 추가해주고 저장 (기존 꺼를 지우라는게 아니라 아래 적힌 것들을 추가!)    
   ```
   {    
      env: {    
        jest: true, // for testing    
      },    
  "extends": [
      "prettier"
  ],
      plugins: ["prettier"], //react아마 이미 있을텐데 그 뒤에 추가해주기        
      rules: {    
        "react/jsx-filename-extension": [1, { "extensions": [".js"] }], // allow jsx syntax in js files    
      }    
    }    
    ```
    참고) rules: eslint에 적용할 규칙들을 적어놓은 것!    
         앞으로 필요에 따라 eslint의 rules를 많이 변경하게 될거라 중요한 필드이므로 추가한 것들의 의미 알아야 함!    
         - react/jsx-filename-extension: js 파일들에서 jsx문법 쓸 수 있게 허용해 줌.    

8. frontend 디렉토리에다가 `.prettierrc.json`만들어주기
```
{
  "singleQuote": false,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80
}
```
현재 설정된 규칙들 설명    
- 문자열을 사용 할 때에는 " 를 사용합니다.    
- 코드는 ; 로 끝나야합니다.    
- 탭 대신에 스페이스를 사용합니다.    
- 들여쓰기 크기는 2칸입니다.    
- 객체나 배열을 작성 할 때, 원소 혹은 key-value 의 맨 뒤에있는 것에도 쉼표를 붙입니다.    
- 한 줄이 80칸이 넘지 않도록 합니다.    

9. 충돌방지: eslint-config-prettier 적용하기    
   `yarn add eslint-config-prettier`

10. eslintrc.js에 반영해주기    
```
{
  //...
  "extends": [
      "prettier"
  ],
}
```

10. settings.json열어서 아래처럼 수정하고 저장    
   settings.js가 안 보이면 아래 링크 참고    
   (나도 안 보여서 view> command palette > Open Workspace Settings(JSON) 하니까 settigns.json 생성됐다.)    
   `{    
       "editor.formatOnSave": true,    
    }`    

[settings.js가 안 보여요](https://stackoverflow.com/questions/55434687/vscode-settings-json-is-missing#:~:text=json%20.,settings%20and%20make%20some%20changes.&text=Just%20press%20CTRL%20%2B%20SHIFT%20%2B%20P,the%20file%20in%20your%20workspace.)    
    
9. 잘 되는지 확인하기 (frontend directory에서)    
`./node_modules/.bin/eslint src`    
(이렇게 하면 frontend/src 디렉토리 하위 파일들 모두 검사해줌)    
에러 뜨는 파일들 들어가서 crtl+s (save)    
제대로 수정되는 것 확인되면 다른 에러뜬 파일들 들어가서 해주기!    

10. 다시 아래 명령어 해보면 완료 :)    
`./node_modules/.bin/eslint src`


참고한 링크) [eslint prettier integration](https://medium.com/better-programming/integrating-prettier-and-eslint-with-vs-code-1d2f6fb53bc9)
달라진 점
1. prettierrc.js를 따로 설정해주지 않았음.
2. 돌려보니까 react version이 없다는 warning message나와서 아래 방식으로 해결.(add "settings" in eslitrc.js)
[eslint-plugin-react : react version warning](https://github.com/yannickcr/eslint-plugin-react/issues/2157)