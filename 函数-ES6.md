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

## rest参数 形式（...变量名），rest参数搭配的变量是一个组数，rest参数之后不能有其它参数，只能是最后一个参数，函数的length属性不包括rest参数
(function(a) {}).length  // 1
(function(...a) {}).length  // 0
(function(a, ...b) {}).length  // 1


