| program   flow commands   |        | 
| :-------------: |:-------------:| 
| label           | declaration      |
| goto            | label            |
| if-goto         | label            |
<br>

| function calling comnmands   |        | 
| :-------------: |:-------------:| 
| function        | declaration         |
| call            | a function          |
| return          | from a function     |
<br>
label C //label declaration (宣告label)<br>
goto C //無條件跳到 宣告過的label C <br>
if-goto C //如果不為0跳到宣告的label C ,pop stack 最新一層,如果不為0跳到label C <br>
<br>
subroutines <br>
can be extended at will bt user-defined commands (subroutines/functions/method)<br>
primitive command and user-defined commands have same look-and fell (介面)<br>
<br>
calling code : 負責stack上的運算，且回傳運算結果回stack上<br>
<br>
function commands : <br>
function gnVars //starts a function call g , and it has nVars local varibles <br>
call g nArgs //invoke function g ,has pushed nArgs arguments onto the stack<br>(呼叫function g,並且上頭有nArgs邏輯式在stack上)<br>
 