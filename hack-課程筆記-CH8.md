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
return //teminate execution and return control to the caller<br>(使運算式停止,並跳回caller)<br>
<br>
every VM function has a private set of 5 memory segments <br>(local , argument , this ,that , pointer ) <br>
<br>
call-and-return programming <br>
push the necessary argument , call the callee , wait for it return<br>
before it return , must push a return value<br>
*caller's net effect : the arguments were replaced by the return value <br>
<br>
invoke the function using the command call g nArgs // call g nArgs
<br>
After g return :<br>
the argument pushed before the call disappeared from stack ,<br> and return value appears at the top  of the stack<br>

![](https://github.com/komh10/sp106b/blob/master/picture/CH8-1.png)<br>
in VM implementation : when function f call function g<br>
<br>
save the return address within f's code <br>->save the virtual segment off <br>
->分配並且歸0 g所需數量的loacl veriables<br> -> set local and argument<br>
segment pointer of g <br>-> transfer control to g<br>
when g shot down and return f : <br>
clear g's arguments from the stack<br> -> restore the virtual segment of f<br>
->Transfer control back to f<br>