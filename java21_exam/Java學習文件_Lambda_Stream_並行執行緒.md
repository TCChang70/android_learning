# Java 觀念學習文件：Lambda / Stream API / 並行與執行緒

本文件聚焦三個現代 Java 常用主題：**Lambda 表達式**、**Stream API**、**並行（Concurrency）與執行緒（Thread）**。內容以「觀念說明 + 可執行範例程式 + 練習題」方式整理，適合從單執行緒資料處理一路學到多執行緒與執行緒池。

> 建議環境：JDK 8+（Stream/Lambda 需要），JDK 11+ 更佳。範例多數為單檔 `main` 程式，可直接 `javac` / `java` 執行。

---

## 目錄

- [Chapter 1 Lambda 與函式介面](#chapter-1-lambda-與函式介面)
- [Chapter 2 Stream API 基礎](#chapter-2-stream-api-基礎)
- [Chapter 3 Stream 進階：收集、分組、Optional](#chapter-3-stream-進階收集分組optional)
- [Chapter 4 平行 Stream 與注意事項](#chapter-4-平行-stream-與注意事項)
- [Chapter 5 執行緒 Thread 基礎](#chapter-5-執行緒-thread-基礎)
- [Chapter 6 共享資料、Race Condition 與同步](#chapter-6-共享資料race-condition-與同步)
- [Chapter 7 ExecutorService、Callable、Future](#chapter-7-executorservicecallablefuture)
- [Chapter 8 CompletableFuture 入門](#chapter-8-completablefuture-入門)
- [綜合挑戰題](#綜合挑戰題)

---

# Chapter 1 Lambda 與函式介面

## 1.1 觀念原理

### 為什麼需要 Lambda？
在 Java 中，方法參數通常傳的是「資料」。但有些 API 需要傳的是「行為」，例如：
- 排序規則（怎麼比大小）
- 過濾條件（哪些要留）
- 每個元素要做什麼動作

Java 8 以前常用匿名類別；Lambda 讓「一段行為」的寫法更精簡。

### 函式介面（Functional Interface）
**只有一個抽象方法**的介面叫函式介面，可用 Lambda 實作。  
可加上 `@FunctionalInterface` 讓編譯器協助檢查。

常見內建函式介面：

| 介面 | 抽象方法概念 | 典型用途 |
|---|---|---|
| `Consumer<T>` | `T -> void` | 消費資料（印出、存檔） |
| `Supplier<T>` | `() -> T` | 提供資料 |
| `Function<T,R>` | `T -> R` | 轉換資料 |
| `Predicate<T>` | `T -> boolean` | 條件判斷 |
| `UnaryOperator<T>` | `T -> T` | 同型別轉換 |
| `BinaryOperator<T>` | `(T,T) -> T` | 兩值合併成同型別 |
| `BiFunction<T,U,R>` | `(T,U) -> R` | 兩個輸入一個輸出 |

### Lambda 語法
```java
() -> 表達式
x -> 表達式
(x, y) -> 表達式
(x, y) -> { 多行敘述; return 值; }
```

重點：
- 參數型別通常可省略（由編譯器推斷）。
- 單行表達式可省略 `{}` 與 `return`。
- Lambda 不是「神奇語法」，它對應的是某個函式介面的實作。

## 1.2 範例程式：`LambdaBasicDemo.java`

```java
import java.util.*;
import java.util.function.*;

public class LambdaBasicDemo {
    public static void main(String[] args) {
        // 1. Consumer: 吃進一個值，不回傳
        Consumer<String> printer = s -> System.out.println("Hello, " + s);
        printer.accept("Java");

        // 2. Predicate: 回傳 boolean
        Predicate<Integer> isEven = n -> n % 2 == 0;
        System.out.println("4 is even? " + isEven.test(4));
        System.out.println("7 is even? " + isEven.test(7));

        // 3. Function: T -> R
        Function<String, Integer> lengthFn = s -> s.length();
        System.out.println("Length of Lambda: " + lengthFn.apply("Lambda"));

        // 4. Supplier: 不吃參數，回傳值
        Supplier<Double> randomSupplier = () -> Math.random();
        System.out.println("Random: " + randomSupplier.get());

        // 5. BiFunction: (T,U) -> R
        BiFunction<Integer, Integer, Integer> add = (a, b) -> a + b;
        System.out.println("3 + 5 = " + add.apply(3, 5));

        // 6. 用 Lambda 排序
        List<String> names = new ArrayList<>(Arrays.asList("Bob", "Alice", "Chris"));
        names.sort((a, b) -> a.compareTo(b)); // 升冪
        System.out.println("Sorted: " + names);

        // 方法參考（Method Reference）：等價於 s -> System.out.println(s)
        names.forEach(System.out::println);
    }
}
```

### 觀察
- `names.sort((a,b) -> a.compareTo(b))` 可再簡化成 `Comparator.naturalOrder()` 或 `names.sort(String::compareTo)`。
- 方法參考是 Lambda 的簡寫，當「參數只是原樣傳給某方法」時可用。

## 1.3 範例程式：自訂函式介面 `CalculatorDemo.java`

```java
@FunctionalInterface
interface IntCalculator {
    int calc(int a, int b);
}

public class CalculatorDemo {
    static int operate(int a, int b, IntCalculator cal) {
        return cal.calc(a, b);
    }

    public static void main(String[] args) {
        IntCalculator add = (a, b) -> a + b;
        IntCalculator sub = (a, b) -> a - b;
        IntCalculator mul = (a, b) -> a * b;

        System.out.println("10 + 3 = " + operate(10, 3, add));
        System.out.println("10 - 3 = " + operate(10, 3, sub));
        System.out.println("10 * 3 = " + operate(10, 3, mul));

        // 直接把行為傳進去
        System.out.println("10 / 3 = " + operate(10, 3, (a, b) -> a / b));
    }
}
```

### 觀察
`operate` 方法不關心「怎麼算」，只關心「給我一個算的方法」。這就是把行為參數化。

---

## Chapter 1 練習題

1. **練習 1-1**：建立 `Predicate<String>` 判斷字串長度是否 >= 5，測試 3 個字串。
2. **練習 1-2**：建立 `Function<Integer, String>`，將分數轉成 `"Pass"` / `"Fail"`（>=60 及格）。
3. **練習 1-3**：用 Lambda 對 `List<Integer>` 排序，分別做升冪與降冪。
4. **練習 1-4**：自訂函式介面 `StringAction`（`void run(String s)`），實作「印出大寫」「印出長度」兩種行為。
5. **練習 1-5**：把一個匿名類別改成 Lambda，再改成方法參考（自行選題）。

---

# Chapter 2 Stream API 基礎

## 2.1 觀念原理

### Stream 是什麼？
Stream（串流）是「資料處理管線」，用來對集合/陣列等資料來源做一連串操作。

它不是資料結構，不存資料；它描述的是「怎麼處理資料」。

### Stream Pipeline（管線）
```text
資料來源 -> 中間操作(intermediate) -> ... -> 終端操作(terminal) -> 結果
```

- **中間操作**：回傳 Stream，可串接（lazy，尚未真正執行）。例如 `filter`, `map`, `sorted`, `distinct`, `limit`。
- **終端操作**：觸發真正計算並產生結果。 例如 `forEach`, `collect`, `count`, `reduce`, `findFirst`。

### 重要特性
- **Lazy（延遲）**：沒有終端操作，中間操作不會執行。
- **單次使用**：一個 Stream 被終端操作後就不能再用。
- **不修改來源**：通常不會改動原集合，而是產生新結果。

## 2.2 範例程式：`StreamBasicDemo.java`

```java
import java.util.*;
import java.util.stream.*;

public class StreamBasicDemo {
    public static void main(String[] args) {
        List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8, 9, 10);

        // 需求：找出偶數 -> 平方 -> 印出
        numbers.stream()
               .filter(n -> n % 2 == 0)   // 中間操作：篩選
               .map(n -> n * n)           // 中間操作：轉換
               .forEach(System.out::println); // 終端操作：輸出

        // count 終端操作
        long evenCount = numbers.stream()
                                .filter(n -> n % 2 == 0)
                                .count();
        System.out.println("Even count = " + evenCount);

        // sorted + limit
        List<Integer> top3 = numbers.stream()
                                    .sorted((a, b) -> b - a) // 降冪
                                    .limit(3)
                                    .collect(Collectors.toList());
        System.out.println("Top 3: " + top3);
    }
}
```

## 2.3 範例程式：`StreamMapFilterDemo.java`

```java
import java.util.*;
import java.util.stream.*;

class Student {
    String name;
    int score;
    Student(String name, int score) {
        this.name = name;
        this.score = score;
    }
    public String getName() { return name; }
    public int getScore() { return score; }
    public String toString() { return name + "(" + score + ")"; }
}

public class StreamMapFilterDemo {
    public static void main(String[] args) {
        List<Student> students = Arrays.asList(
            new Student("Amy", 90),
            new Student("Bob", 55),
            new Student("Cindy", 72),
            new Student("David", 48),
            new Student("Eva", 88)
        );

        // 篩選及格學生姓名
        List<String> passedNames = students.stream()
                .filter(s -> s.getScore() >= 60)
                .map(Student::getName)
                .collect(Collectors.toList());
        System.out.println("Passed: " + passedNames);

        // 及格人數
        long passCount = students.stream().filter(s -> s.getScore() >= 60).count();
        System.out.println("Pass count: " + passCount);

        // 平均分數（mapToInt -> average）
        double avg = students.stream()
                .mapToInt(Student::getScore)
                .average()
                .orElse(0.0);
        System.out.println("Average: " + avg);

        // 最高分學生
        students.stream()
                .max(Comparator.comparingInt(Student::getScore))
                .ifPresent(s -> System.out.println("Top student: " + s));
    }
}
```

### 觀察
- `mapToInt` 會得到 `IntStream`，可直接用 `sum()` / `average()` / `max()` 等數值方法，避免 boxing/unboxing。
- `average()` 回傳 `OptionalDouble`，因為資料可能是空的。

---

## Chapter 2 練習題

1. **練習 2-1**：從 1~20 中取出奇數，印出每個值的立方。
2. **練習 2-2**：給一個字串 List，過濾出長度 >= 4 的字串並轉成大寫。
3. **練習 2-3**：用 Stream 計算 `List<Integer>` 的總和、最大值、最小值。
4. **練習 2-4**：建立 5 個 `Product(name, price)`，找出價格 > 100 的商品名稱。
5. **練習 2-5**：用 `distinct()` 去除重複數字，再排序輸出。

---

# Chapter 3 Stream 進階：收集、分組、Optional

## 3.1 觀念原理

### collect / Collectors
`collect()` 是最常用的終端操作之一，可把 stream 結果收集成集合或彙總結果。

常見 Collectors：
- `Collectors.toList()` / `toSet()`
- `Collectors.joining(", ")`
- `Collectors.groupingBy(...)`
- `Collectors.partitioningBy(...)`
- `Collectors.counting()`, `summingInt()`, `averagingInt()`

### Optional
`Optional<T>` 用來表達「值可能存在、可能不存在」，避免直接回傳 null 造成 `NullPointerException`。

常用方法：
- `isPresent()` / `ifPresent()`
- `orElse(defaultValue)`
- `orElseGet(...)`
- `orElseThrow(...)`

## 3.2 範例程式：`StreamCollectDemo.java`

```java
import java.util.*;
import java.util.stream.*;

public class StreamCollectDemo {
    public static void main(String[] args) {
        List<String> names = Arrays.asList("Amy", "Bob", "Alice", "Brian", "Cindy", "Alex");

        // toList
        List<String> aNames = names.stream()
                .filter(n -> n.startsWith("A"))
                .collect(Collectors.toList());
        System.out.println("A names: " + aNames);

        // joining
        String joined = names.stream().collect(Collectors.joining(", "));
        System.out.println("Joined: " + joined);

        // groupingBy：依首字母分組
        Map<Character, List<String>> grouped = names.stream()
                .collect(Collectors.groupingBy(n -> n.charAt(0)));
        System.out.println("Grouped: " + grouped);

        // partitioningBy：分成兩組 true/false
        Map<Boolean, List<String>> partitioned = names.stream()
                .collect(Collectors.partitioningBy(n -> n.length() >= 4));
        System.out.println("Length >= 4: " + partitioned);

        // 去重 + 排序 + 收集
        List<Integer> nums = Arrays.asList(5, 3, 1, 2, 3, 5, 4, 2);
        List<Integer> cleaned = nums.stream()
                .distinct()
                .sorted()
                .collect(Collectors.toList());
        System.out.println("Cleaned: " + cleaned);
    }
}
```

## 3.3 範例程式：`OptionalDemo.java`

```java
import java.util.*;

public class OptionalDemo {
    static Optional<String> findName(List<String> names, String keyword) {
        return names.stream()
                .filter(n -> n.equalsIgnoreCase(keyword))
                .findFirst();
    }

    public static void main(String[] args) {
        List<String> names = Arrays.asList("Amy", "Bob", "Cindy");

        Optional<String> found = findName(names, "bob");
        found.ifPresent(n -> System.out.println("Found: " + n));

        String result1 = findName(names, "David").orElse("NOT FOUND");
        System.out.println(result1);

        // orElseThrow
        try {
            String result2 = findName(names, "David")
                    .orElseThrow(() -> new RuntimeException("Name not found"));
            System.out.println(result2);
        } catch (RuntimeException e) {
            System.out.println("Error: " + e.getMessage());
        }
    }
}
```

### 觀察
- `Optional` 不是拿來取代所有欄位；最適合用在「回傳值可能不存在」的情境。
- 不建議濫用 `Optional.get()`（沒值會丟 `NoSuchElementException`）。

## 3.4 範例程式：`ReduceDemo.java`

```java
import java.util.*;

public class ReduceDemo {
    public static void main(String[] args) {
        List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);

        // reduce: 累積計算
        int sum = nums.stream().reduce(0, (a, b) -> a + b);
        System.out.println("Sum = " + sum);

        int product = nums.stream().reduce(1, (a, b) -> a * b);
        System.out.println("Product = " + product);

        // 也可用方法參考
        int sum2 = nums.stream().reduce(0, Integer::sum);
        System.out.println("Sum2 = " + sum2);

        Optional<Integer> max = nums.stream().reduce(Integer::max);
        max.ifPresent(v -> System.out.println("Max = " + v));
    }
}
```

### 觀察
`reduce` 的本質是把一串元素「折疊」成單一結果（加總、相乘、找最大等）。

---

## Chapter 3 練習題

1. **練習 3-1**：給一組名字，分組成「長度 <= 3」與「長度 > 3」兩組（`partitioningBy`）。
2. **練習 3-2**：給一組單字，依首字母分組並印出（`groupingBy`）。
3. **練習 3-3**：用 `joining` 把 List 組成 CSV 字串。
4. **練習 3-4**：寫一個方法回傳 `Optional<Integer>`，找出 List 中第一個大於 100 的數；找不到回傳預設值 -1。
5. **練習 3-5**：用 `reduce` 計算 1~10 的總和與階乘。

---

# Chapter 4 平行 Stream 與注意事項

## 4.1 觀念原理

### 平行 Stream 是什麼？
`parallelStream()` 或 `stream().parallel()` 會把資料拆分成多段，交給多個執行緒（預設使用 ForkJoinPool.commonPool）處理，最後合併結果。

優點：在「大量資料 + 可拆分 + 獨立運算」時可能更快。  
風險：用錯會更慢、結果錯誤、或造成執行緒競爭。

### 何時適合
- 資料量大。
- 每筆處理獨立，沒有共享可變狀態。
- 運算成本夠高，值得承擔拆分/合併成本。

### 何時不適合
- 資料量小（平行化成本比收益大）。
- 需要順序且操作有相依。
- 會修改共享變數（race condition）。
- I/O 密集任務（blocking 會占用 common pool）。

## 4.2 範例程式：`ParallelStreamDemo.java`

```java
import java.util.*;
import java.util.stream.*;

public class ParallelStreamDemo {
    public static void main(String[] args) {
        List<Integer> numbers = IntStream.rangeClosed(1, 1_000_000)
                .boxed()
                .collect(Collectors.toList());

        // Sequential
        long t1 = System.currentTimeMillis();
        long sum1 = numbers.stream().mapToLong(n -> (long) n * n).sum();
        long t2 = System.currentTimeMillis();

        // Parallel
        long t3 = System.currentTimeMillis();
        long sum2 = numbers.parallelStream().mapToLong(n -> (long) n * n).sum();
        long t4 = System.currentTimeMillis();

        System.out.println("Sequential sum = " + sum1 + ", time = " + (t2 - t1) + " ms");
        System.out.println("Parallel   sum = " + sum2 + ", time = " + (t4 - t3) + " ms");
        System.out.println("Results equal? " + (sum1 == sum2));
    }
}
```

## 4.3 範例程式：平行處理的錯誤示範 `ParallelPitfallDemo.java`

```java
import java.util.*;
import java.util.stream.*;

public class ParallelPitfallDemo {
    public static void main(String[] args) {
        // 錯誤示範：多執行緒同時修改非執行緒安全的 ArrayList
        List<Integer> badList = new ArrayList<>();
        IntStream.rangeClosed(1, 10000).parallel().forEach(n -> badList.add(n));
        System.out.println("Bad list size (expected 10000): " + badList.size());

        // 正確做法 1：使用 thread-safe collector
        List<Integer> goodList = IntStream.rangeClosed(1, 10000)
                .parallel()
                .boxed()
                .collect(Collectors.toList());
        System.out.println("Good list size: " + goodList.size());

        // 正確做法 2：使用 toArray / reduce / sum 等無共享可變狀態的操作
        long sum = IntStream.rangeClosed(1, 10000).parallel().asLongStream().sum();
        System.out.println("Sum: " + sum);
    }
}
```

### 觀察
- `badList` 大小可能不是 10000，甚至可能發生例外。原因是 `ArrayList` 不是 thread-safe，多執行緒同時 `add()` 會競爭。
- 原則：平行 stream 內不要修改共享可變狀態；改用 collector 或 thread-safe 結構。

---

## Chapter 4 練習題

1. **練習 4-1**：比較 1~5,000,000 求平方和的 sequential vs parallel 時間（跑多次觀察）。
2. **練習 4-2**：故意用 `parallelStream()` 往普通 `ArrayList` add，觀察結果是否穩定。
3. **練習 4-3**：把上題改成 `Collectors.toList()`，確認結果正確。
4. **練習 4-4**：說明為什麼「資料量很小」時 parallel stream 可能比較慢。

---

# Chapter 5 執行緒 Thread 基礎

## 5.1 觀念原理

### Process vs Thread
- **Process（程序）**：作業系統分配資源的基本單位，一個程式執行可是一個 process。
- **Thread（執行緒）**：process 內的執行單位；同一 process 的 threads 共享記憶體（heap），但各有自己的呼叫堆疊。

### 為什麼要多執行緒？
- 提升 CPU 利用率（多核心平行）。
- 避免耗時工作卡住主流程（例如 UI / 主執行緒）。
- 同時處理多個任務（下載、計算、回應請求）。

風險：共享資料競爭、死結（deadlock）、難除錯。

### 建立執行緒的方式
1. 繼承 `Thread`，覆寫 `run()`
2. 實作 `Runnable`，交給 `Thread`（較推薦，因為可保留繼承位置）
3. 實作 `Callable` 搭配 ExecutorService（可回傳值/拋例外）

### 重要方法
- `start()`：啟動新執行緒（JVM 會安排呼叫 `run()`）。**不要直接呼叫 `run()`**，否則只是一般方法呼叫，不會開新執行緒。
- `sleep(ms)`：讓目前執行緒暫停。
- `join()`：等待另一個執行緒結束。
- `interrupt()`：發出中斷請求。
- `currentThread().getName()`：取得目前執行緒名稱。

## 5.2 範例程式：`ThreadBasicDemo.java`

```java
public class ThreadBasicDemo {
    public static void main(String[] args) throws InterruptedException {
        Thread t1 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println(Thread.currentThread().getName() + " - count " + i);
                try {
                    Thread.sleep(300);
                } catch (InterruptedException e) {
                    System.out.println("t1 interrupted");
                    return;
                }
            }
        }, "Worker-1");

        Thread t2 = new Thread(() -> {
            for (int i = 1; i <= 5; i++) {
                System.out.println(Thread.currentThread().getName() + " - count " + i);
                try {
                    Thread.sleep(300);
                } catch (InterruptedException e) {
                    System.out.println("t2 interrupted");
                    return;
                }
            }
        }, "Worker-2");

        t1.start();
        t2.start();

        System.out.println("Main thread is not blocked.");
        t1.join(); // 等 t1 完成
        t2.join(); // 等 t2 完成
        System.out.println("All workers finished.");
    }
}
```

### 觀察
- `main` 會先印出 "Main thread is not blocked."（因為 start 後不會等 run 完成）。
- `join()` 讓 main 等待子執行緒結束後再往下。
- 兩個 worker 的輸出會交錯（interleave），這是多執行緒併發的典型現象。

## 5.3 範例程式：Runnable 與 Thread 名稱 `RunnableDemo.java`

```java
class MyTask implements Runnable {
    private final String taskName;

    public MyTask(String taskName) {
        this.taskName = taskName;
    }

    @Override
    public void run() {
        for (int i = 1; i <= 3; i++) {
            System.out.println(taskName + " running on " +
                    Thread.currentThread().getName() + " step " + i);
            try {
                Thread.sleep(200);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt(); // 保留中斷狀態
                return;
            }
        }
    }
}

public class RunnableDemo {
    public static void main(String[] args) {
        Thread t1 = new Thread(new MyTask("Task-A"), "T-A");
        Thread t2 = new Thread(new MyTask("Task-B"), "T-B");
        t1.start();
        t2.start();
    }
}
```

### 觀察
實作 `Runnable` 把「任務」與「執行緒物件」分離，設計較彈性（也更容易交給執行緒池）。

---

## Chapter 5 練習題

1. **練習 5-1**：建立 3 個執行緒，分別印出 A/B/C 各 5 次，觀察交錯輸出。
2. **練習 5-2**：讓 main 在子執行緒完成後才印出 `Done`（使用 `join()`）。
3. **練習 5-3**：故意把 `start()` 改成 `run()`，觀察執行緒名稱與執行順序有何不同。
4. **練習 5-4**：建立一個倒數計時執行緒，每秒印出 5~1，最後印 `GO!`。
5. **練習 5-5**：說明 `sleep()` 與 `join()` 的差異。

---

# Chapter 6 共享資料、Race Condition 與同步

## 6.1 觀念原理

### Race Condition（競態條件）
當多個執行緒同時讀寫同一份共享資料，且結果取決於執行時序，就會發生 race condition。

例如 `count++` 看起來是一行，其實大致包含：
1. 讀取 count
2. 加 1
3. 寫回 count

兩個執行緒可能同時讀到舊值，導致少加一次。

### 臨界區（Critical Section）
「一次只能有一個執行緒進入」的程式區段，用來保護共享資料。

### synchronized
Java 用 `synchronized` 提供內建鎖（monitor lock）：
- `synchronized` 方法：鎖住 `this`（實例方法）或 class（static 方法）。
- `synchronized(obj) { ... }`：鎖住指定物件。

效果：
- 互斥（mutual exclusion）：同一時間只有一個執行緒進入。
- 可見性（visibility）保證：進入/離開同步區塊有記憶體可見性語意。

### Atomic 類別
`java.util.concurrent.atomic` 提供原子操作類別，如 `AtomicInteger`、`AtomicLong`。
適合簡單計數/累加，比手動鎖更輕量好用。

### volatile（概念）
`volatile` 保證可見性（某執行緒寫入後，其他執行緒能看到最新值），但不保證像 `count++` 這種複合操作的原子性。

## 6.2 範例程式：Race Condition 示範 `RaceConditionDemo.java`

```java
class Counter {
    int count = 0;
    void increment() {
        count++; // 非原子操作
    }
}

public class RaceConditionDemo {
    public static void main(String[] args) throws InterruptedException {
        Counter counter = new Counter();

        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 100000; i++) counter.increment();
        });
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 100000; i++) counter.increment();
        });

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Expected: 200000");
        System.out.println("Actual:   " + counter.count);
    }
}
```

### 觀察
實際結果常小於 200000（每次可能不同），這就是 race condition。

## 6.3 範例程式：用 synchronized 修正 `SynchronizedDemo.java`

```java
class SafeCounter {
    private int count = 0;

    public synchronized void increment() {
        count++;
    }

    public synchronized int getCount() {
        return count;
    }
}

public class SynchronizedDemo {
    public static void main(String[] args) throws InterruptedException {
        SafeCounter counter = new SafeCounter();

        Runnable task = () -> {
            for (int i = 0; i < 100000; i++) counter.increment();
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Expected: 200000");
        System.out.println("Actual:   " + counter.getCount());
    }
}
```

## 6.4 範例程式：用 AtomicInteger `AtomicDemo.java`

```java
import java.util.concurrent.atomic.AtomicInteger;

public class AtomicDemo {
    public static void main(String[] args) throws InterruptedException {
        AtomicInteger count = new AtomicInteger(0);

        Runnable task = () -> {
            for (int i = 0; i < 100000; i++) {
                count.incrementAndGet(); // 原子遞增
            }
        };

        Thread t1 = new Thread(task);
        Thread t2 = new Thread(task);
        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Expected: 200000");
        System.out.println("Actual:   " + count.get());
    }
}
```

### 觀察
- `synchronized` 適合保護一段較大的臨界區。
- `AtomicInteger` 適合單一數值的原子更新，寫法簡潔。

---

## Chapter 6 練習題

1. **練習 6-1**：重現 race condition（兩執行緒各加 100000 次），多跑幾次觀察結果。
2. **練習 6-2**：用 `synchronized` 修正練習 6-1。
3. **練習 6-3**：用 `AtomicInteger` 修正練習 6-1。
4. **練習 6-4**：設計一個 `BankAccount`（balance），兩個執行緒同時提款，觀察不加鎖會發生什麼；再加鎖修正。
5. **練習 6-5**：說明 `volatile` 為什麼不能單獨解決 `count++` 的問題。

---

# Chapter 7 ExecutorService、Callable、Future

## 7.1 觀念原理

### 為什麼需要執行緒池（Thread Pool）？
手動 `new Thread()` 的問題：
- 建立/銷毀執行緒有成本。
- 任務很多時可能建立過多執行緒，拖垮系統。
- 不好統一管理（關閉、排程、回傳值）。

`ExecutorService` 提供執行緒池：重複利用執行緒、集中管理任務。

### 常見建立方式
- `Executors.newFixedThreadPool(n)`：固定大小。
- `Executors.newSingleThreadExecutor()`：單執行緒。
- `Executors.newCachedThreadPool()`：視需求擴張（要注意失控風險）。

> 注意：實務上也常用 `ThreadPoolExecutor` 自訂參數；教學先用 `Executors` 較直觀。

### Runnable vs Callable
- `Runnable`：`void run()`，不回傳值、不宣告 checked exception。
- `Callable<V>`：`V call()`，可回傳值，可拋例外。

### Future
提交 `Callable` 後會拿到 `Future<V>`：
- `get()`：取得結果（若尚未完成會阻塞等待）。
- `isDone()`：是否完成。
- `cancel(...)`：嘗試取消。

## 7.2 範例程式：`ExecutorDemo.java`

```java
import java.util.concurrent.*;

public class ExecutorDemo {
    public static void main(String[] args) throws InterruptedException {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        for (int i = 1; i <= 5; i++) {
            final int taskId = i;
            executor.submit(() -> {
                String name = Thread.currentThread().getName();
                System.out.println("Task " + taskId + " started by " + name);
                try {
                    Thread.sleep(500); // 模擬工作
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
                System.out.println("Task " + taskId + " finished by " + name);
            });
        }

        executor.shutdown(); // 不再接受新任務
        executor.awaitTermination(10, TimeUnit.SECONDS); // 等待任務完成
        System.out.println("All tasks done.");
    }
}
```

### 觀察
5 個任務交給 3 條執行緒處理，執行緒會被重複利用。

## 7.3 範例程式：Callable + Future `CallableFutureDemo.java`

```java
import java.util.*;
import java.util.concurrent.*;

public class CallableFutureDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(2);

        Callable<Integer> task1 = () -> {
            Thread.sleep(500);
            return 10 + 20;
        };
        Callable<Integer> task2 = () -> {
            Thread.sleep(300);
            return 100 * 2;
        };

        Future<Integer> f1 = executor.submit(task1);
        Future<Integer> f2 = executor.submit(task2);

        System.out.println("Tasks submitted...");

        // get() 會等待結果
        Integer result1 = f1.get();
        Integer result2 = f2.get();

        System.out.println("Result1 = " + result1);
        System.out.println("Result2 = " + result2);

        executor.shutdown();
    }
}
```

### 觀察
`Callable` 可回傳結果；`Future.get()` 讓主執行緒在需要結果時等待。

## 7.4 範例程式：invokeAll `InvokeAllDemo.java`

```java
import java.util.*;
import java.util.concurrent.*;

public class InvokeAllDemo {
    public static void main(String[] args) throws Exception {
        ExecutorService executor = Executors.newFixedThreadPool(3);

        List<Callable<String>> tasks = Arrays.asList(
            () -> { Thread.sleep(300); return "Task-A done"; },
            () -> { Thread.sleep(200); return "Task-B done"; },
            () -> { Thread.sleep(100); return "Task-C done"; }
        );

        List<Future<String>> futures = executor.invokeAll(tasks);
        for (Future<String> f : futures) {
            System.out.println(f.get());
        }

        executor.shutdown();
    }
}
```

---

## Chapter 7 練習題

1. **練習 7-1**：用 `newFixedThreadPool(2)` 執行 6 個任務，觀察執行緒重用情況。
2. **練習 7-2**：建立一個 `Callable<Integer>` 計算 1~100 的總和，用 `Future` 取回結果。
3. **練習 7-3**：同時提交 3 個 Callable（分別 sleep 不同時間），觀察 `get()` 取回順序。
4. **練習 7-4**：示範 `shutdown()` 後再 submit 會發生什麼（用 try-catch 觀察）。
5. **練習 7-5**：說明 `Runnable` 與 `Callable` 的差異。

---

# Chapter 8 CompletableFuture 入門

## 8.1 觀念原理

`Future.get()` 會阻塞，組合多個非同步步驟時不夠方便。  
`CompletableFuture`（Java 8+）提供更強的非同步組合能力：

- 非同步執行：`supplyAsync()` / `runAsync()`
- 串接轉換：`thenApply()`
- 串接消費：`thenAccept()`
- 串接另一個非同步任務：`thenCompose()`
- 合併兩個結果：`thenCombine()`
- 例外處理：`exceptionally()` / `handle()`

### 基本心智模型
把它想成「承諾未來會有結果的物件」，可以對結果接續後續動作，而不用一直手動阻塞等。

## 8.2 範例程式：`CompletableFutureDemo.java`

```java
import java.util.concurrent.*;

public class CompletableFutureDemo {
    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> future = CompletableFuture.supplyAsync(() -> {
            sleep(500);
            System.out.println("supplyAsync thread: " + Thread.currentThread().getName());
            return 10;
        });

        CompletableFuture<Integer> resultFuture = future
                .thenApply(n -> {
                    System.out.println("thenApply thread: " + Thread.currentThread().getName());
                    return n * 2;
                })
                .thenApply(n -> n + 5);

        System.out.println("Main thread continues...");
        Integer result = resultFuture.get(); // 等最終結果
        System.out.println("Result = " + result);
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

## 8.3 範例程式：組合多個非同步任務 `CompletableFutureCombineDemo.java`

```java
import java.util.concurrent.*;

public class CompletableFutureCombineDemo {
    public static void main(String[] args) throws Exception {
        CompletableFuture<Integer> priceFuture = CompletableFuture.supplyAsync(() -> {
            sleep(300);
            return 100; // 商品價格
        });

        CompletableFuture<Double> rateFuture = CompletableFuture.supplyAsync(() -> {
            sleep(200);
            return 0.8; // 折扣
        });

        CompletableFuture<Double> finalPriceFuture = priceFuture.thenCombine(rateFuture,
                (price, rate) -> price * rate);

        finalPriceFuture.thenAccept(price ->
                System.out.println("Final price = " + price)
        ).get(); // get() 只是為了讓 demo 等待完成

        // 例外處理
        CompletableFuture<Integer> errorFuture = CompletableFuture.supplyAsync(() -> {
            if (true) throw new RuntimeException("Something went wrong");
            return 1;
        }).exceptionally(ex -> {
            System.out.println("Recovered: " + ex.getMessage());
            return -1;
        });

        System.out.println("Error future result = " + errorFuture.get());
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

### 觀察
- `thenCombine` 適合「兩個獨立非同步結果都到了再合併」。
- `exceptionally` 可在失敗時提供備援值（fallback）。

---

## Chapter 8 練習題

1. **練習 8-1**：用 `supplyAsync` 非同步計算 1~1000 總和，最後印出結果。
2. **練習 8-2**：建立一個字串 future，依序 `thenApply`：trim -> toUpperCase -> 加上前綴。
3. **練習 8-3**：用 `thenCombine` 合併「商品原價」與「稅率」計算含稅價。
4. **練習 8-4**：在 future 中故意丟例外，使用 `exceptionally` 回傳預設值。
5. **練習 8-5**：說明 `Future.get()` 與 `CompletableFuture.thenApply()` 的差異（阻塞 vs 串接）。

---

# 綜合挑戰題

### 挑戰 A：學生資料處理（Lambda + Stream）
1. 建立 `Student(name, gender, score)` 清單（至少 8 筆）。
2. 用 Stream 找出及格學生。
3. 依分數降冪排序取前 3 名。
4. 計算平均分數。
5. 用 `groupingBy` 依性別分組。

### 挑戰 B：文字統計（Stream）
1. 給一段英文句子，切成單字 List。
2. 用 Stream 轉小寫、去除標點（可簡化處理）、過濾空字串。
3. 用 `groupingBy` + `counting()` 統計每個單字出現次數。
4. 找出出現次數最多的單字。

### 挑戰 C：多執行緒下載模擬
1. 建立 5 個任務，每個任務模擬下載（`sleep` 隨機 200~800ms）並印出完成訊息。
2. 先用普通 `Thread` 實作。
3. 再改成 `ExecutorService` 固定 2 條執行緒。
4. 比較哪種管理方式較方便。

### 挑戰 D：安全計數器
1. 實作不安全 counter（race condition）。
2. 分別用 `synchronized`、`AtomicInteger` 修正。
3. 用 10 個執行緒各加 10000 次，驗證結果是否為 100000。

### 挑戰 E：非同步價格計算
1. 用 `CompletableFuture.supplyAsync` 模擬取得商品價格（sleep 300ms）。
2. 另一個 future 模擬取得匯率（sleep 200ms）。
3. 用 `thenCombine` 計算折合台幣價格。
4. 若匯率取得失敗，使用 `exceptionally` 給預設匯率 32.0。

---

## 總整理

| 主題 | 核心觀念 | 常見 API |
|---|---|---|
| Lambda | 把行為當參數傳遞 | `->`, 方法參考 `::` |
| 函式介面 | 只有一個抽象方法 | `Consumer/Function/Predicate/Supplier` |
| Stream | 資料處理管線（lazy, one-time） | `filter/map/sorted/collect/reduce` |
| Optional | 表達「可能沒有值」 | `orElse/ifPresent/orElseThrow` |
| 平行 Stream | 多執行緒資料處理 | `parallelStream()` |
| Thread | 執行單位，共享 heap | `start/join/sleep/interrupt` |
| Race Condition | 多執行緒同時改共享資料 | `synchronized`, `AtomicInteger` |
| ExecutorService | 執行緒池管理任務 | `submit/shutdown/invokeAll` |
| Callable/Future | 可回傳結果的非同步任務 | `call()`, `Future.get()` |
| CompletableFuture | 可組合的非同步流程 | `supplyAsync/thenApply/thenCombine` |

## 學習建議

1. 先把 Lambda 寫熟（尤其 Predicate/Function/Consumer）。
2. 再練 Stream 的 `filter -> map -> collect` 基本套路。
3. 學 Thread 時一定要親手做一次 race condition，才會真正理解同步。
4. 實務上優先使用 `ExecutorService` / `CompletableFuture`，少直接裸用 `new Thread()`。
5. 平行化不是越多越快：先正確，再量測（measure）是否真的更快。 
