How to do it
1. 공식 레포를 vscode에서 연다. (2020-11-04 오후 11:00기준 올라가있는 버전이랑 같아야함)    
   같은 버전이 아니거나 다른 eslint setup 작업을 진행했다면 새로 git clone하기     
   (yarn이나 yarn install은 아직 하지 않은 상태로 2번 진행)    
2. frontend 디렉토리로 이동    
   `cd frontend`    
3. eslint 설치    
   `yarn add eslint –dev`    
4. eslint setting을 해준다.    
   `yarn run eslint -–init`    
5. 들어가서 설정을 원하는대로 해준다.    
   (이러면 .eslintrc.js가 frontend파일 아래에 생겨야 함)    
6. 나머지 애들 깔아준다.    
   `npm I –D eslint-config-prettier eslint-plugin-prettier prettier`    
7. `.eslintrc.js` 연다.    
   아래 설정대로 extends, plugins, rules에다가 추가해주고 저장 (기존 꺼를 지우라는게 아니라 아래 적힌 것들을 추가!)    
   ```
   {    
      env: {    
        jest: true, //for testing    
      },    
      extends: [    
         "plugin:prettier/recommended"    
      ],    
      plugins: ["prettier"], //react아마 이미 있을텐데 그 뒤에 추가해주기    
      settings: {   //나도 얘는 없어서 추가했다.    
        react: {    
          version: "detect",    
        },    
      },    
      rules: {    
        "prettier/prettier": "error",    
        "react/jsx-filename-extension": [1, { "extensions": [".js"] }], // allow jsx syntax in js files    
      }    
    }    
    ```
    참고) rules: eslint에 적용할 규칙들을 적어놓은 것!    
         앞으로 필요에 따라 eslint의 rules를 많이 변경하게 될거라 중요한 필드이므로 추가한 것들의 의미 알아야 함!    
         - prettier/prettier: "error"로 설정함으로써 show Prettier errors as errors.    
         - react/jsx-filename-extension: js 파일들에서 jsx문법 쓸 수 있게 허용해 줌.    


8. settings.json열어서 아래처럼 수정하고 저장    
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