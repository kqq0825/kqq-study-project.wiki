Welcome to the kqq-study-project wiki!<br>
>变量</br>
<br>`@color:red;`<br>
`div {`<br>
  `color: @color;`<br>
`}`<br>
>定义变量时可以引用其他变量<br>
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
>带参数<br>
`.rounded-corners (@radius:5px) {`<br>
          `border-radius: @radius;`<br>
  `-webkit-border-radius: @radius;`<br>
     `-moz-border-radius: @radius;`<br>
       `-o-border-radius: @radius;`<br>
`}`<br>
`div {`<br>
  `.rounded-corners(10px);`<br>
`}`<br>
//多参数<br>
`.mixin(@color) {`<br>
  `color-1: @color ;`<br>
`}`<br>
`.mixin(@color;@padding:2) {`<br>
  `color-2: @color;`<br>
  `padding-2:@padding`<br>
`}`<br>
`.mixin(@color;@padding;@margin: 2) {`<br>
  `color-3: @color;`<br>
  `padding-3: @padding;`<br>
  `margin: @margin @margin @margin @margin;`<br>
`}`<br>
`.some .selector div {`<br>
  `.mixin(#008000;4;5px)`<br>
`}`<br>
>调用混合参数时只上传一个参数，那么所有制强制用一个参数的混合都会被调用<br>
>嵌套<br>
`div {`<br>
  `p {`<br>
    `font-size: 14px;`<br>
    `a{`<br>
      `text-decoration: none;`<br>
      `&:hover {`<br>
        `color: yellow;`<br>
      `}`<br>
    `}`<br>
  `}`<br>
`}`<br>
>important关键字<br>
`.mixin2 (@a: 0px) {`<br>
  `border: @a;`<br>
  `boxer:@a;`<br>
`}`<br>
`.unimportant {`<br>
  `.mixin2(1px);`<br>
`}`<br>
`.important {`<br>
  `.mixin2(2px) !important;`<br>
`}`<br>
