# Back-end

* node.js
* database : MySQL 5.7.31

# Front-end

* react

* css : `SCSS`

* webpack & babel 설정

  ```
  
  ```

# VS Code Extension Setting

* **Prettier**

  * prettier code formatter 설치

  * prettier code formatter 설정

    ```
    
    ```

* **ESLint**

  * eslint 설치

  * eslint 설정

```
.eslintrc.js
module.exports = {
  plugins: ["prettier"],
  extends: ["airbnb-base", "plugin:prettier/recommended"],
  parserOptions: {
    ecmaVersion: 7, // ECMAScript 버전 설정
  },
  env: {
    es6: true,
    browser: true, // 브라우저에서 사용하는 document 같은 객체를 사용할 수 있게 합니다.
    node: true, // node에서 console 같은 전역변수를 사용할 수 있게 합니다.
  },
  rules: {
    "prettier/prettier": "error",
    "no-var"            :"warn",
    "no-unused-vars"    :"off"
  },
};
```

* **Code Spell Checker**

  * Code Spell Checker 설치
  * 오타를 방지하는 플러그인

