Welcome to the kqq-study-project wiki!<br>
//变量</br>
<br>`@color:red;`<br>
`div {`<br>
  `color: @color;`<br>
`}`<br>
//定义变量时可以引用其他变量<br>
`@var: 0;`<br>
`.class1 {`<br>
 `@var: 1;`<br>
  `.class {`<br>
    `@var: 2;`<br>
    `threee:@var;`<br>
    `@var: 3;`<br>
  `}`<br>
  `one: @var;`<br>
`}`<br>
//带参数<br>
`.rounded-corners (@radius:5px) {`<br>
          `border-radius: @radius;`<br>
  `-webkit-border-radius: @radius;`<br>
     `-moz-border-radius: @radius;`<br>
       `-o-border-radius: @radius;`<br>
`}`<br>
`div {`<br>
  `.rounded-corners(10px);`<br>
`}`<br>