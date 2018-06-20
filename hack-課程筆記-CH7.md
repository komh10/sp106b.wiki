high-Level programs -> executable code <br>
compilation models : direct : n*m translators ,2-tier : n+m translators <br>
2-tier : first -> depends on source language --from Assembler-->Target code<br>
second -> depends on Target code <br>
<br>
Intermediate code //between 2 compilation stages <br>
<br>
Vm model : 16 bit -integer value (-32768..32767),boolean value (0,-1,for true or false),<br>pointer (memory address)<br>
![](https://github.com/komh10/sp106b/blob/master/picture/CH7-1.png)<br>
LIFO data structure (後出先進) <br>
arithmetic expressions (算術) <br>
vm code : Z=(2-x)-(y+5) // x refer to static 0 ,y to 1, z to 2 <br>
push 2 -> push x -> sub //(2-x)<br>
push y -> push 5 -> add //(y+5)<br>
sub -> pop Z //(2-x)-(y+5) = Z <br>
Boolean expressions (布林) <br>
VM code : (x<7) or (y=8) //x refers to static 0 , y to 1 <br>
push x -> push 7 -> lt (false) //(x<7) <br>
push y -> push 8 -> eq (ture) //(y=8) <br>
or (ture) //(x<7) or (y=8)<br>
Arithmetic and boolean commands :<br>
<br>  

| command        | Return value         | 
| :-------------: |:-------------:| 
| add          | x+y            |
| sub          | x-y            |
| neg          | -y             |
| eq           | true if x=y    |
| gt           | true if X>Y    |
| lt           | ture if x<y    | 
| and          | X and y        |
| or           | x or Y         |
| not          | Not y          |
<br>
class level : <br>
Static variables (static) <br>
Private varialbes (this) <br>
method level : <br> 
Local variables (loacl) <br>
Argument variables (argument)<br>
mapped by compiler on four memory<br>
<br>
memory segments : 8separte <br>
static , this , local , argument<br>
that , constant , pointer , temp <br>
<br>
Vm commands : pop/push memory segment idex // idex 為非負整數<br>
<br>
function functionSymbol //function宣告<br>
label labelSymbol //label 宣告<br>
if-goto labelSymbol //pop x, if x=true, jump out the command after label symbol<br>
<br> 
heap : local ,argument ,this ,that //RAM 2048 -<br>
static : RAM [16..255]<br>
stack : RAM [256..2047] <br>
constant : virtual segment <br>
