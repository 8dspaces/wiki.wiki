+ 简单对象和复杂对象（也被叫做复合对象或引用对象）
  null, undefined, "string", 10, true 和 false等原始值不是对象
  
  > 在针对字符串，数字和布尔值使用字面量值时，只有在该值被视为对象的情况下才会创建实际的复杂对象。
  > 也就是说在尝试使用与构造函数有关联的方法或索引属性（如 'foo'.length）之前一直使用的是原始数据类型。当这种情况发生时
  > JavaScript会在幕后为字面量值创建一个包装器对象
  
          var stra = new String("abc") //object 
          var strb = "abc" 
          var strc = String("abc")  

+ typeof 
  typeof null  //object 
  typeof undefined //undefined 
  
  String, Number, Boolean当做构造函数来使用时，typeof 结果是object 
  typeof testfun //function 

+ instanceof 
  instanceof 只适用于构造函数创建返回的复杂对象和实例
  'foo' instanceof String //返回false

+ 删除属性
  只有delete一种方式 `var foo = {'bar': 'bar'}; delete foo.bar;`
  将属性设置为undefined或null只能改变属性的值，而不会删除
+ 属性的查找 (继承与属性查找）
  会查找原型链
  所有对象实例都有一个属性，即秘密链接（也称为 __proto__ )至创建实例的构造函数。

+ 使用hasOwnProperty验证对象属性不是来自原型链
  typeof regObj  //function 

+ constructor 
  任何对象在实例化时，都是在幕后将constructor属性创建为对象/实例的属性
  
        var foo = {}
        concole.log(foo.constructor === Object) //true 
  常根据这一特点判断对象的类型，而且也适用于用户自定义的构造函数
  对用户自定义的构造函数表达式，如果想让constructor属性记录对构造函数的实际名称，则必须给予构造函数表达式一个实际名称
  （如 `var Person = function Persion(){};`