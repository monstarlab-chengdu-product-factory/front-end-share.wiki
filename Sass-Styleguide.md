Sass Styleguide

## 1,嵌套不要超过三层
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

