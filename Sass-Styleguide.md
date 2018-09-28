Sass Styleguide

## 1,嵌套不要超过三层  

嵌套太多层的缺点：
  
- 不利于复用  
- 需要在其他页面修改的时候，需要更大的优先级才能修改成功，只会增加更多的嵌套。

bad 

```
.wrapper {
    .content {
      .title {
        p {
          font-size: 12px;
        }
      }
    }
  }
```
good
```
.title {
    p {
      font-size: 12px;
    }
  }
```

## 2,不要给id赋样式 

缺点：
  
- 不利于复用（毕竟不是每个页面都会有相同的id）  
- 代码不够清晰，一般来说id是为了操作DOM,class才是给DOM元素加样式的。


## 3,基础格式
- 使用 2 个空格作为缩进。
- 类名建议使用破折号代替驼峰法。如果你使用 BEM，也可以使用下划线（[参考链接](https://github.com/airbnb/css)）。
- 在一个规则声明中应用了多个选择器时，每个选择器独占一行。
- 在规则声明的左大括号 { 前加上一个空格。
- 在属性的冒号 : 后面加上一个空格，前面不加空格。
- 规则声明的右大括号 } 独占一行。
- 规则声明之间用空行分隔开。
 
### bad
```
.avatar{
    border-radius:50%;
    border:2px solid white; }
.no, .nope, .not_good {
    // ...
}
#lol-no {
  // ...
}
```
### good
```
.avatar {
  border-radius: 50%;
  border: 2px solid white;
}

.one,
.selector,
.per-line {
  // ...
}
```

## 4,sass属性声明的顺序
 
@include 声明在一般属性之后再引用，增加可读性。 如果@include后面还有嵌套的话，用空行隔开
 ### bad
 ```
.btn-green {
    background: green;
    @include transition(background 0.5s ease);
    font-weight: bold;
    .icon {
      margin-right: 10px;
    }
  }
```
 ### good
 ```
.btn-green {
    background: green;
    font-weight: bold;
    @include transition(background 0.5s ease);

    .icon {
      margin-right: 10px;
    }
  }
```
 