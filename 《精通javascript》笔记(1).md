现代javascript程序设计
+ 面向对象
+ 测试代码
+ 打包分发
+ 分离式DOM脚本编程：对HTML内容的完全分离：数据来自服务器端，javascript则用来使之动态化
+ Ajax

归根结底，javascript中绝大部分的操作都是javascript和网页里不同的html元素之间的交互
事件是粘合应用程序中所有用户交互的“胶水”

面向对象的javascript

+ 引用（reference)

“引用”是一个指向对象实际位置的指针 ，对象可以包含一系列属性，这些属性也是到其他对象的引用
函数重载和类型检查
函数重载没有在javascript中直接支持，但也有很多方法来实现
函数重载必须依赖两件事情：判断传入参数数量的能力和判断传入参数类型的能力

javascript带有一个仅在这个函数范围内作用的变量，称为参数（argument）,它是一个包含所有传给函数的参数的伪数组， 可以访问其中元素，有.length属性
还有一个判断传入参数类型的方法，如没有提供参数，它的类型必为undefined，
 两种方法
 1. `typeof` 类型检查 当变量不是object or array时可用
 2. 引用所有javascript对象都带有的一个属性，称为构造函数

+ 作用域

 javascript中作用域是用函数来划分的，而不是块（block）
 所有属于全局作用域的变量都是window对象的属性（property）

+ 闭包

闭包意味着内层的函数可以应用存在于包围它的函数内的变量，即使外层函数的执行已经终止
闭包应用：
使代码更清晰
curry化 ：将函数转换为一个新的经过简化的（使之接受的参数更少）函数的技术
        function addGenerator(num){
            return function(toAdd){
                return num + toAdd;
            };
        }

        var addFive = addGenerator(5)

        alert(addFive(4) == 9)

使用匿名函数来隐藏全局作用域变量
        (function(){
            //变量原本应该是全局的
            var msg = "Thanks for visit";

            //将一个新函数绑定到全局对象
            window.onload = function(){
                alert(msg);
            };
            //关闭匿名函数并执行
        })();

面向对象
1. 公共方法  prototype
2. 私有方法  

        function Classroom(students, teacher){
            function disp(){
                alert(this.name.join(", "));
            }
            this.students = students;
            this.teacher = teacher;

            //调用私有方法会提示错误
            disp();
        }

        var class = new Classroom(["john", "Bob"], "Mr Smith");
        class = disp();

3. 特权方法
指那些察看并处理（对象中）私有变量的同时允许用户以公有方法的方式访问的方法

        function User(name, age){
            var year = (new Date()).getFullYear() - age;

            this.getYearBorn = function(){
                return year;
            };
        }
        var user = new User("Bob", 44);

        alert(user.getYearBorn == 1971);

        alert(user.year = null);

本质上特权方法是动态生成的， 因为他们是在运行时才添加到对象的中的
4. 静态方法
