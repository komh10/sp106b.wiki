Tokenizer : removing white space -> construct a token list ->Language -specific<br> 
classifications  : keyword , symbol ,identifier ,intergerconstant , stringconstant <br>
<br>
Parsing : text can be in an expression in a Natural language/programming  language<br>
<br>
Jack grammar : key word -> class , constructor , function ...<br>
symbol:+-*/()...<br>
intergerConstrant : 0..32767(16bit) <br>
stringconstrant : ("") <br>
indentifier : 識別碼 , (A-Z) , (a-z) letter (0-9).. <br>
<br>
program strutrue : <br>
class : 'class' className '{'classVarDec * subroutineDec* '}'<br>
classVarDec : ('static'|'field') type varName(','VarName)*;'<br>
type : 'int' | 'char' ('boolean'|className)<br>
subroutineDec : ('constructor'|'funtion'|'method')('void'|type)<br>
parameterList : ((typeVarName)(','typeVarName)*)?<br>
subroutineBody : '{'varDec*statments'}'<br>
VarDec : 'var'type VarName(','varName)*';'<br>
className/subroutineName/VarName : identifier <br>
<br>
statements : statement* <br>
statement : let / if / while / do /return statement  <br>
let statement : 'let' VarName ('['expression']')?'='expression';' <br>
if statement : 'if' '('expression')''{'statements'}'('else''{'statements'}')?<br>
while statement : 'while' '('expression')''{'statements'}'<br>
do statement : 'do'subroutine call ';' <br>
Return statement : 'return' expression?';' <br>
![](https://github.com/komh10/sp106b/blob/master/picture/CH10.png) 