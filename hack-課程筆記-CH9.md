Typical programming tasks<br>
procedural programming //aprogram comnputes 1+..+n <br>
Object-oriented programming //a class representing bank accounbts (物件取向) <br>
Abstract data type representation //fractions (分數) <br>
Data structure representation  //linked lists (鍵連) <br>
<br>
procedural programming <br>
Jack program : a collection of one or more classes <br>
Jack class : a collection of one or more subroutines (子程式) <br>
Execution order : execute a Jack program , Main.main()starts (執行序) <br>
Jack subroutine : method , constructor , function <br>
standard library : 8 supplied classes : Math , string , Array , output ,  keyboard , screen , memory , sys<br>
<br>
Jack syntax <br>
Reserved words : class , constructor , method , function //program components <br>
int , boolean , char , void //primitive types <br>
var , static , field  //variable declarction <br>
let , do , if , else , while , return //statements <br>
ture , false , null //constant values <br>
this //object reference <br>
constants : integer constants //except negative integers <br>
string : ("") <br>
Boolean : true or false <br>
Identifers : (A-Z,a-z) letter ,digits (0-9) (辨識) <br>
<br>
data types : <br>
primitive types : int (-32768..32767) (二進位 16bit)<br>
boolean : 0 ,-1 true or false <br>
char : unicode character <br>
Abstract data types : string , Array <br>
Application-specific types : user-defined ; <br>
<br>
Jack subroutine calls : subroutineName(arg0,arg1..)<br>
consider the function : function  int sqrt(int n) <br>
consider the method : method Matrix plus (Matrix other); (a,plus(b))//b為宣告過數 <br>
<br>
In Jack language : let x = 0 ; do reduce( ); (算式無優先序) <br>
預設data types : int , boolean ,char <br>
Array X ,-> X = Array.new ();<br>