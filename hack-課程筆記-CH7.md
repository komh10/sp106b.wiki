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
