source code ----Assembler--->Target code <br>
A instruction : value=0 //二進位<br>
C instruction : value=1 //對表<br>
symbols :  <br>
user-defined //RAM address 16<br>
pre-defined //R0-R15<br>
sp:R0,LCL:R1,ARG:R2,This:R3,That:R4<br>
<br>
build symbol  table : <br>
step1 : pre-defined smybols R0-15<br>
step2 : go through code and add user-defined label symbols<br>
(from 0 -> if lane5 =End ,put End 5)<br>
step3 : go again code ,handle all user-dedined variable symbols.<br>
*@i -> put i in RAM16 ,Address from RAM16 .<br>
<br>
software modeules : <br>
parser->constructor(input file)->has more Commands(if yes)-> go back to constructor<br>
(if no)-> command type code ->hack assembly language ->binary code (dest= comp;jump)<br>
<br>
symbol table ->constructor(creates new empty symbol tables)-> add Entry-> contains->get address<br>