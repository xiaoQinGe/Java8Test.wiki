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
* 表达式：(Apple a1, Apple a2) -> a1.getWeight().compareTo(a2.getWeight());
 * 参数列表——这里它采用了Comparator中compare方法的参数，两个Apple。
 * 箭头——箭头->把参数列表与Lambda主体分隔开。
 * Lambda主体——比较两个Apple的重量。表达式就是Lambda的返回值了。

* 在哪里使用 Lambda
 * 可以在函数式接口上使用Lambda表达式：
 List<Apple> greenApples =
filter(inventory, (Apple a) -> "green".equals(a.getColor()));
 * 函数式接口定义：函数式接口就是只定义一个抽象方法的接口。如：
 ```java 
public interface Predicate<T>{
    boolean test (T t);
}
public interface Comparator<T> {
int compare(T o1, T o2);
}
public interface Runnable{
void run();
}
public interface ActionListener extends EventListener{
void actionPerformed(ActionEvent e);
}
public interface Callable<V>{
V call();
}
public interface PrivilegedAction<V>{
V run();
}
 ```
 
 * 可替代匿名内部类：
 ```java
 Runnable r1 = () -> System.out.println("Hello World 1");
 Runnable r2 = new Runnable(){
     public void run(){
         System.out.println("Hello World 2");
     }
 };
 ```
 * 注：如果你用@FunctionalInterface定义了一个接口，而它却不是函数式接
口的话，编译器将返回一个提示原因的错误。例如，错误消息可能是“Multiple non-overriding abstract methods found in interface Foo”，表明存在多个抽象方法。

* 怎么使用Lambda：
 * 主要思想：将执行不同内容的代码行为参数化
 * 举例：
     * 如下面连个方法，新建文件输入流，一个读取并返回1行，一个读取并返回两行。
 ```java
 //获取一行数据
 public static String readOneline() throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
            return br.readLine();
        }
 }
 //获取两行数据
 public static String readTwoline() throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
            return br.readLine() + br.readLine();
        }
 }
 ```
     * 其实上面真正不同得是return 语句的内容，这就是所谓的“行为”，下面我们使用用Java 8的行为参数化思想重构此代码，并使用Lambda传递行为。
     * 第 1 步：记得行为参数化
     ```java
     String result = processFile((BufferedReader br) ->         br.readLine() + br.readLine())
     ```
     * 第 2 步：使用函数式接口来传递行为
     ```java
     @FunctionalInterface
     public interface BufferedReaderProcessor {
            String process(BufferedReader b) throws IOException;
     }
     
     public static String processFile(BufferedReaderProcessor p) throws IOException {
            …
     }
     ```
     * 第 3 步：执行一个行为
     ```java
     public static String processFile(BufferedReaderProcessor p) throws IOException {
            try (BufferedReader br = new BufferedReader(new FileReader("data.txt"))) {
                return p.process(br);
            }
}
     ```
     * 第 4 步：传递 Lambda
     ```java
     //处理一行：
String oneLine = processFile((BufferedReader br) -> br.readLine());
    //处理两行：
    String twoLines = processFile((BufferedReader br) -> br.readLine() + br.readLine());
     ```
     
     
* Java 8 函数式接口
 * Predicate
  ```java
  @FunctionalInterface
  public interface Predicate<T>{
        boolean test(T t);
    }
  ```
     * java.util.function.Predicate< T >接口定义了一个名叫test的抽象方法，它接受泛型T对象，并返回一个boolean（回忆下上面的BufferedReaderProcessor）。
     * 举例：
     ```java
     public static <T> List<T> filter(List<T> list, Predicate<T> p) {
            List<T> results = new ArrayList<>();
            for(T s: list){
                if(p.test(s)){
                    results.add(s);
                }
            }
            return results;
}
Predicate<String> nonEmptyStringPredicate = (String s) -> !s.isEmpty();
List<String> nonEmpty = filter(listOfStrings, nonEmptyStringPredicate);
     ```
 * Consumer
 ```java
 @FunctionalInterface
 public interface Consumer<T>{
        void accept(T t);
 }
 ```
     * java.util.function.Consumer < T >定义了一个名叫accept的抽象方法，它接受泛型T的对象，没有返回（void）。你如果需要访问类型T的对象，并对其执行某些操作，就可以使用这个接口。比如，你可以用它来创建一个forEach方法，接受一个Integers的列表，并对其中每个元素执行操作。在下面的代码中，你就可以使用这个forEach方法，并配合Lambda来打印列表中的所有元素。
     * 举例：
     ```java
     public static <T> void forEach(List<T> list, Consumer<T> c){
            for(T i: list){
                c.accept(i);
            }
     }
    forEach(Arrays.asList(1,2,3,4,5), (Integer i) -> System.out.println(i)
    );
     ```
 * Function
 ```java
@FunctionalInterface
public interface Function<T, R>{
        R apply(T t);
}
 ```
     * java.util.function.Function< T, R >接口定义了一个叫作apply的方法，它接受一个泛型T的对象，并返回一个泛型R的对象。如果你需要定义一个Lambda，将输入对象的信息映射到输出，就可以使用这个接口（比如提取苹果的重量，或把字符串映射为它的长度）。在下面的代码中，我们向你展示如何利用它来创建一个map方法，以将一个String列表映射到包含每个String长度的Integer列表。
     * 举例：
     ```java
    public static <T, R> List<R> map(List<T> list, Function<T, R> f) {
            List<R> result = new ArrayList<>();
            for(T s: list){
                 result.add(f.apply(s));
            }
            return result;
    }
    // [7, 2, 6]
    List<Integer> l = map(Arrays.asList("lambdas","in","action"), (String s) -> s.length()
    );
     ```
 
 
 
 

