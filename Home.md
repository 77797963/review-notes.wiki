# 函数
函数实际上是对象，每个函数都是Function类型的实例 ，而且都与其他引用类型一样具有属性和方法。由于函数是一个对象，因此函数名实际上也是一个指向函数的对象的指针，不会与某个函数绑定，所以函数可以有多个名字。

## 函数定义方式
### 函数申明
function sum(num1,num2){
  return num1+num2;
}
### 函数表达式
var sum=function(num1,num2){
  return num1+num2;
};//函数末尾有个分号，就像声明其他变量时一样
函数声明与函数表达式的区别：解析器在向执行环境中加载数据时，对函数声明和函数表达式并非一视同仁。解析器会率先读取函数声明，并使其在执行任何代码之前可用，至于函数表达式，则必须等到解析器执行到它所在的代码行，才会真正被解释执行。
alert(sum(10,10));//10
function sum(num1,num2){
  return num1+num2;	
}
alert(sum(10,10));//sum is not a function
var sum=function(num1,num2){
  return num1+num2;	
};


## js没有函数重载

函数重载是允许在同一范围中声明几个功能类似的同名函数，但是这些同名函数的形式参数（指参数的个数、类型或者顺序）必须不同，也就是说用同一个运算符完成不同的运算功能。这就是重载函数。重载函数常用来实现功能类似而所处理的数据类型不同的问题。

function addSomeNumber(num){
 return num+100;
}
function addSomeNumber(num){
 return num+200;
}
var result=addSomeNumber(100);//300
创建第二个函数时，实际上是覆盖了引用第一个函数的变量addSomeNumber

## 函数内部对象
在函数内部，有两个特殊的对象：arguments和this。
arguments是一个类数组，包含着传入函数中的所有参数，这个对象有一个叫**callee**的属性，该属性是一个指针，指向拥有这个arguments对象的函数
function factorial(num){
    if(num<=1){
        return 1;
    }else{
        return num*factorial(num-1)
    }
}
定义阶乘函数一般都要用到递归算法，这个函数的执行与函数名紧紧耦合在一起，如果名字变了以后，内容就无法执行，可以像下边这样使用arguments.callee
function factorial(num){
    if(num<=1){
        return 1;
    }else{
        return num*arguments.callee(num-1)
    }
}

this引用的是函数据以执行的环境对象，或者也可以说是this值（当在页面全局作用域中调用函数时，this对象引用的就是window
window.color='red';
var o={color:'blue'};
function sayColor(){
    alert(this.color);
}
sayColor();//red
o.sayColor=sayColor;
o.sayColor();//blue
alert( o.sayColor === sayColor);//true
一定要牢记，函数的名字仅仅是一个包含指针的变量而已，因此，即使是在不同的环境中执行，全局的sayColor()函数与o.sayColor()指向的仍然是同一个函数

ECMAScript5也规范化了另一个函数对象的属性**caller**.这个属性中保存着调用当前函数的函数的引用，如果在全局作用域中调用当前函数，它的值为null
function outer(){
    inner();
}
function inner(){
    alert(inner.caller);//弹出outer函数的源代码
    alert(arguments.callee.caller);//弹出outer函数的源代码
}
outer();

## 函数属性和方法
属性：length:表示函数希望接收的命名参数的个数
function sayName(name){}
function sum(num1,num2){}
function sayHi(){}
alert(sayName.length);//1
alert(sum.length);//2
alert(sayHi.length);//0
属性：prototype:对于ECMAScript中的引用类型而言，prototype是保存它们所有实例 方法的真正所在。换句话说，诸如toString(),valueOf()等方法实际上都是保存在prototype名下，只不过是通过各自对象的实例访问罢了。

每个函数都包含两个非继承而来的方法：apply(),call().这两个方法用途都是在特定的作用域中调用函数，实际上等于设置函数体内的this对象的值。
apply()方法接收两个参数：一个是在其中运行函数的作用域 ，另一个是参数数组。其中第二个参数可以是Array的实例，也可以是arguments对象。
call():第一个参数是函数作用域 ，剩下的是逐个列举的要传递的参数。

每个函数继承的toLocaleString(),toString(),valueOf()都返回函数代码，但因浏览器差异，返回的代码存在差异，所以无法根本这些返回的结果来实现任何功能，不过，这些信息在调试代码的时候倒是很有用。


**数据sort()方法时候的比较函数**
***

