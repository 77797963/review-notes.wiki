函数参数的默认值

参数变量是默认声明的，不能用let或者const再次声明
function foo(x = 5) {
  let x = 1; // error
  const x = 2; // error
}
使用参数默认值时，函数不能有同名参数
// 不报错
function foo(x, x, y) {
  // ...
}

// 报错
function foo(x, x, y = 1) {
  // ...
}

参数默认值不是传值的，而是每次都重新计算默认值表达式的值
let x = 99;
function foo(p = x + 1) {
  console.log(p);
}

foo() // 100

x = 100;
foo() // 101