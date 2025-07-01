해당 강의
```
섹션16: 자바스크립트 판단내리기
```
# ✏ if
if 문은 지정한 조건이 참인 경우 명령문(statement)을 실행합니다. 
조건은 소괄호 안에, 참인 경우 실행될 명령문은 중괄호 안에 작성합니다.
```js
  if (a > 0) {
    console.log("positive");
  } else {
    console.log("NOT positive");
  }
```
## else-if
앞선 if문에 작성한 조건이 거짓일 경우 중에서, else if의 조건이 참인 경우 명령문을 실행합니다.
## else
앞선 if문의 조건이 참인 경우 명령문이 실행된다면, 그 외의 나머지(즉, if문의 조건이 거짓인 경우)의 경우 명령문을 실행합니다.
## 참고
다음과 같이 if, else if, else 구문을 사용하여 명령문을 실행할 수 있습니다.
```
    if (조건1)
       명령문1
    else if (조건2)
       명령문2
    else if (조건3)
       명령문3
    ...
    else
       명령문N
```
위의 구문의 조건3까지는 아래와 같은 내용입니다.
```
    if (조건1)
       명령문1
    else
       if (조건2)
          명령문2
       else
          if (조건3)
    ...
```
# ✏ 논리연산자
논리 연산자를 사용하면 양쪽 값의 참과 거짓을 판별하여 또다른 참 또는 거짓 값을 판별할 수 있습니다.
## AND
'그리고' 라는 의미의 연산자. 기호는 `&&`
모두 참일 때만 결과가 참이다.
## OR
'또는' 이라는 의미의 연산자. 기호는 `||`
하나라도 참이면 결과가 참이며 모두 거짓인 경우에만 결과가 거짓이다.
## NOT
해당 조건의 반대, 즉 '아님'을 나타내는 의미의 연산자. 기호는 `!`
예를 들어 조건 A의 반대, 즉 A가 아님을 나타내려면 NOT A로 나타낸다. 표현은 `!A`

# ✏ Switch문
하나의 값을 여러케이스와 비교해서 처리할수 있는 조건문입니다. <br>
각 case문 마다 순차적으로 실행되다가 case가 일치하는 경우 break문으로 빠져나갑니다.  <br>
break를 쓰지않으면 조건에 맞는 case 다음에 있는 case도 같이 출력되어버리므로 주의 해야합니다. <br>
케이스 어디에도 조건이 일치하지 않는경우 default절이 실행됩니다.
 ```js
switch(day){ 
case 1: 
 console.log("monday") 
break;
case 2:
 console.log("tuesday")
break; 
default: 
console.log("i dont know")  
}
```
# ✏ truthy, falsy
truthy와 falsy는 조건문에서 true처럼 평가될지, false처럼 평가될지를 의미합니다.
다음값 들은 모두 falsy 입니다.
false,0,-0,0n,"",null,undefind

truthy값은 아래와 같습니다.
빈문자열이 아닌것 (ex:"hi"),0이아닌 숫자,{},[],function()

