Sass Styleguide

## 1,嵌套不要超过三层  

嵌套太多层的缺点：
  
1，不利于复用  
2，需要在其他页面修改的时候，需要更大的优先级才能修改成功，只会增加更多的嵌套。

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

