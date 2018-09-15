# Java 8实战
------

> * Stream API（支持许多处理数据的并行操作）
> * 向方法传递代码的技巧（行为参数化，函数式编程）

## 方法引用（::）
如筛选初隐藏的文件：
 

 * Java 8前写法
```java
File[] hiddenFiles = new File(".").listFiles(new FileFilter() {
    public boolean accept(File file) {
    return file.isHidden();
    }
};
```

 * Java 8写法：
```java
File[] hiddenFiles = new File(".").listFiles(File::isHidden);
```

## Lambda
* 表达式
![qqqq](https://note.youdao.com/yws/public/resource/17076b298e30f7a4f4a5a5b39d90a7db/xmlnote/80FE214FAE8B476395065E300935CA0D/1479)
