
How to do it
(다들 vscode에 prettier랑 eslint 플러그인 install했다고 가정하겠음. 안했으면 가서 하기)

1. 공식 레포를 vscode에서 연다. (2020-11-04 오후 11:00기준 올라가있는 버전이랑 같아야함)    
   같은 버전이 아니거나 다른 eslint setup 작업을 진행했다면 새로 git clone하기   

2. frontend 디렉토리로 이동    
   `cd frontend`    

3. package.json열어서 react랑 react-dom 버전 16.13.1로 바꿔주기    

4. yarn install

5. eslint 설치    
   `yarn add eslint --dev`    

6. eslint setting을 해준다.    
   `yarn run eslint --init` (실습 시간때 했던 setting 그대로 사용)    
   (이 설정 단계가 끝나면 .eslintrc.js가 생성될 거다)

7. frontend 디렉토리에다가 `.prettierrc.json`만들어주기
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

8. 충돌방지: eslint-config-prettier 적용하기    
   `yarn add eslint-config-prettier`


9. `.eslintrc.js`열어서 아래 내용들 추가하고 저장하기
   일단 내 꺼 그대로 가져왔는데  <---- 된 애들만 추가해주면 된다.
```
module.exports = {
  env: {
    browser: true,
    es2021: true,
    node: true,
    jest: true, <----
  },
  extends: [
     "plugin:react/recommended", 
     "airbnb", 
     "prettier", <---- 
  ],
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 12,
    sourceType: "module",
  },
  plugins: ["react"],
  rules: {
    "react/jsx-filename-extension": [1, { extensions: [".js"] }],  <----
  },
};
```
    참고) rules: eslint에 적용할 규칙들을 적어놓은 것!    
         앞으로 필요에 따라 eslint의 rules를 많이 변경하게 될거라 중요한 필드이므로 추가한 것들의 의미 알아야 함!    
         - react/jsx-filename-extension: js 파일들에서 jsx문법 쓸 수 있게 허용해 줌.    


10. 저장하면 자동 적용되게
file > preferences > settings 들어가서 아래처럼 setting하기
![format on save](https://media.vlpt.us/post-images/velopert/c52ab3d0-d855-11e8-930f-2904a08c1758/image.png)
![auto fix on save](![eslint svae](https://user-images.githubusercontent.com/46814676/98140799-350ad080-1f09-11eb-936e-3c87aa01bdd0.JPG))


11. 잘 되는지 확인하기 (frontend directory에서)    
`./node_modules/.bin/eslint src`    
(이렇게 하면 frontend/src 디렉토리 하위 파일들 모두 검사해줌)    
에러 뜨는 파일들 들어가서 crtl+s (save)    
제대로 수정되는 것 확인되면 다른 에러뜬 파일들 들어가서 해주기!    
(참고: 얘네가 만능이 아니라 auto fix 모든것에 대해서 다 해주진 못할수도 있음. 그러면 설명을 읽고 우리가 손으로 고쳐주자.    
그리고 `'React' must be in scope when using JSX`같은 에러는 `import React from 'react';`없어서 문제돼서 그런거니까 이런 에러 뜨면 그 파일가서 `import React from 'react';` 맨 위에 추가해주기)    

12. 다시 아래 명령어 해서 깨끗하면 완료 :)    
`./node_modules/.bin/eslint src`


참고한 링크) [eslint prettier integration](https://velog.io/@velopert/eslint-and-prettier-in-react)     
달라진 점     
1. eslint-config-airbnb 까는 대신에 그냥 yarn run eslint --init에서 설정해줬음.    
2. 9번 작업을 package.json에서 하지 않고 따로 `.eslintrc.js`에서 했음. (둘다 상관없는데, 따로 분리하는게 우리 코드 관리 차원에서도 쉬울 것 같아서 `.eslintrc.js`에서 해줌)    
3. 10번 단계: auto fix on save는 depricated되어서 code action on save로 변경    