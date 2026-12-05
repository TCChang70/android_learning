# Java 認證高頻考點與易錯陷阱模擬考 (50題)

本試題依據「高頻考點速查（A-1 至 A-15）」與「易錯陷阱 Top 20」編制，涵蓋 `var` 推斷、多載解析、初始化順序、介面與 Record、Enum、Pattern Matching、集合框架、Stream API、執行緒併發、I/O 序列化、日期時間以及 Java 模組系統等核心知識。

---

## 第 1 題
下列哪一段關於區域變數型別推斷（`var`）的程式碼可以成功通過編譯？

- [ ] `var x;`
- [ ] `var y = null;`
- [x] `var list = new ArrayList<>();`
- [ ] `public var getValue() { return 10; }`

> **解答**：`var list = new ArrayList<>();`（無目標型別時會推斷為 `ArrayList<Object>`；`var` 必須有初始化、不可為 `null`，且僅限區域變數使用）。

---

## 第 2 題
若類別中同時定義了以下三個多載方法：
```java
void test(long x) { System.out.print("long"); }
void test(Integer x) { System.out.print("Integer"); }
void test(int... x) { System.out.print("varargs"); }
```
當呼叫 `test(10)` 時，螢幕上會印出什麼？

- [x] `long`
- [ ] `Integer`
- [ ] `varargs`
- [ ] 編譯錯誤（Ambiguous method call）

> **解答**：`long`（多載解析順序為：1. 不裝箱、不 varargs（精確/寬廣化） → 2. 允許裝箱/拆箱 → 3. 允許 varargs）。

---

## 第 3 題
執行 `Math.round(3.5f)` 與 `Math.round(3.5)` 時，兩者的回傳型別分別為何？

- [x] 前者為 `int`，後者為 `long`
- [ ] 前者為 `float`，後者為 `double`
- [ ] 兩者皆為 `int`
- [ ] 兩者皆為 `long`

> **解答**：前者為 `int`，後者為 `long`。

---

## 第 4 題
執行下列程式碼後，輸出結果為何？
```java
class InitOrder {
    static { System.out.print("A"); }
    { System.out.print("B"); }
    InitOrder() { System.out.print("C"); }
    static String s = print("D");
    String inst = print("E");
    static String print(String msg) { System.out.print(msg); return msg; }
    public static void main(String[] args) {
        new InitOrder();
    }
}
```

- [x] `ADBEC`
- [ ] `DABEC`
- [ ] `ABCDE`
- [ ] `ADBCE`

> **解答**：`ADBEC`（類別載入依原始碼順序執行 static 區塊/欄位 `A` → `D`；建立物件時依序執行實例區塊/欄位 `B` → `E`，最後執行建構子本體 `C`）。

---

## 第 5 題
在 Java 介面（Interface）中，關於各種成員的預設修飾子與存取規則，下列敘述何者正確？

- [x] 介面中的 `private` 方法只能在該介面內部的 `default` 或其他 `private` 方法中呼叫
- [ ] 介面中的常數預設為 `public static`，可以透過 `private` 修飾
- [ ] 介面中的 `static` 方法會被實作該介面的類別繼承，可透過實例呼叫
- [ ] 介面中的 `default` 方法只能透過 `介面名.方法()` 呼叫

> **解答**：介面中的 `private` 方法只能在該介面內部的 `default` 或其他 `private` 方法中呼叫。

---

## 第 6 題
觀察以下兩段文字區塊（Text Block）的宣告：
```java
String s1 = """
    Java""";
String s2 = """
    Java
    """;
```
關於 `s1.length()` 與 `s2.length()` 的值，下列何者正確？

- [x] `s1.length()` 為 4，`s2.length()` 為 5
- [ ] `s1.length()` 為 4，`s2.length()` 為 4
- [ ] `s1.length()` 為 8，`s2.length()` 為 9
- [ ] `s1.length()` 為 5，`s2.length()` 為 6

> **解答**：`s1.length()` 為 4，`s2.length()` 為 5（結尾 `"""` 與內容同行不含最後換行；獨立一行則含最後換行，且共同縮排會被移除）。

---

## 第 7 題
執行下列 `String` 操作程式碼後，輸出結果為何？
```java
String str = "  Hello Java  ";
str.trim();
str.replace("Java", "World");
System.out.println("[" + str + "]");
```

- [x] `[  Hello Java  ]`
- [ ] `[Hello World]`
- [ ] `[  Hello World  ]`
- [ ] `[Hello Java]`

> **解答**：`[  Hello Java  ]`（`String` 是不可變物件，`trim()` 與 `replace()` 皆回傳新物件，原字串不變）。

---

## 第 8 題
關於 Java `record` 的語法規則，下列哪一個定義是合法且能通過編譯的？

- [x] `record Point(int x, int y) { static int count; Point { x = Math.abs(x); } }`
- [ ] `record Point(int x, int y) { int z; }`
- [ ] `record Point(int x, int y) { { System.out.println("init"); } }`
- [ ] `record Point(int x, int y) { Point { this.x = Math.abs(x); } }`

> **解答**：`record Point(int x, int y) { static int count; Point { x = Math.abs(x); } }`（`record` 不能有實例欄位、不能有實例初始化區塊，精簡建構子不可使用 `this.x =`）。

---

## 第 9 題
假設有一個列舉定義如下：
```java
enum Status {
    OK("200"), ERROR("500");
    private String code;
    Status(String code) { this.code = code; }
    @Override public String toString() { return code; }
}
```
執行 `Status.valueOf("200")` 的結果為何？

- [x] 拋出 `IllegalArgumentException`
- [ ] 回傳 `Status.OK`
- [ ] 編譯錯誤
- [ ] 回傳 `null`

> **解答**：拋出 `IllegalArgumentException`（`Enum.valueOf(String)` 只認 `name()` 原始常數名 `"OK"`，與 `toString()` 無關）。

---

## 第 10 題
下列哪一段使用 Pattern Matching 與 `switch` 的程式碼會導致編譯錯誤？

- [x] `if (obj instanceof String s || s.length() > 5) { System.out.println(s); }`
- [ ] `if (obj instanceof String s && s.length() > 5) { System.out.println(s); }`
- [ ] `switch (obj) { case String s when s.length() > 5 -> System.out.println(s); default -> {} }`
- [ ] `switch (obj) { case null -> System.out.println("null"); default -> {} }`

> **解答**：`if (obj instanceof String s || s.length() > 5) { System.out.println(s); }`（使用 `||` 時，若左側為 `false`，右側 `s` 並未綁定成功，不符合 flow scoping 規則）。

---

## 第 11 題
在 Java 21 的 `switch` 表達式或陳述句中，關於 `default` 與 `case` 順序的規則，下列何者正確？

- [x] 在模式匹配 `switch` 中，將 `default` 放在任何模式 `case` 之前會導致編譯錯誤
- [ ] 同一個 `switch` 區塊內可以混用 `case X:` 與 `case Y ->`
- [ ] 若 `switch` 針對 `sealed` 型別進行窮盡匹配，仍必須強制加上 `default` 分支
- [ ] 若未撰寫 `case null`，傳入 `null` 時會自動落入 `default` 分支

> **解答**：在模式匹配 `switch` 中，將 `default` 放在任何模式 `case` 之前會導致編譯錯誤（`default` 會支配後面的模式 `case`）。

---

## 第 12 題
執行下列包含 `try-with-resources` 與 `finally` 的程式碼，最終會拋出什麼例外？
```java
class Resource implements AutoCloseable {
    public void close() { throw new RuntimeException("CloseError"); }
}
public class TestEx {
    public static void main(String[] args) {
        try (Resource r = new Resource()) {
            throw new IllegalArgumentException("TryError");
        }
    }
}
```

- [x] `IllegalArgumentException: TryError`（附帶 1 個 suppressed 例外）
- [ ] `RuntimeException: CloseError`（附帶 1 個 suppressed 例外）
- [ ] 僅拋出 `RuntimeException: CloseError`
- [ ] 編譯錯誤，未處理受檢例外

> **解答**：`IllegalArgumentException: TryError`（附帶 1 個 suppressed 例外：`close()` 拋出的例外會被放入 suppressed 陣列中）。

---

## 第 13 題
執行下列方法 `calc()` 的回傳值為何？
```java
int calc() {
    try {
        throw new Exception();
    } catch (Exception e) {
        return 1;
    } finally {
        return 2;
    }
}
```

- [x] `2`
- [ ] `1`
- [ ] 拋出 `Exception`
- [ ] 編譯錯誤

> **解答**：`2`（`finally` 區塊一定會執行，若其中包含 `return`，會覆蓋 `catch` 中的回傳值）。

---

## 第 14 題
父類別中定義了方法 `void process() throws IOException`。子類別在覆寫此方法時，下列哪一個簽章是合法的？

- [x] `void process() throws FileNotFoundException, RuntimeException`
- [ ] `void process() throws Exception`
- [ ] `void process() throws IOException, SQLException`
- [ ] `void process() throws Throwable`

> **解答**：`void process() throws FileNotFoundException, RuntimeException`（覆寫方法不可拋出更寬的 checked exception，但可以拋出其子類別如 `FileNotFoundException` 或任何 `RuntimeException`）。

---

## 第 15 題
比較 `Arrays.asList(arr)` 與 `List.of(arr)` 所建立的 `List` 物件，下列敘述何者正確？

- [x] `Arrays.asList` 允許透過 `set()` 修改元素且會同步影響原陣列；`List.of` 呼叫 `set()` 會拋出例外
- [ ] 兩者皆允許呼叫 `add()` 與 `remove()`
- [ ] 兩者皆允許存入 `null` 元素
- [ ] 修改原陣列 `arr` 的元素內容時，`List.of(arr)` 的內容也會同步改變

> **解答**：`Arrays.asList` 允許透過 `set()` 修改元素且會同步影響原陣列；`List.of` 為完全不可變集合，任何修改皆會拋出 `UnsupportedOperationException`。

---

## 第 16 題
關於 `Collections.unmodifiableList(sourceList)` 所回傳的集合，下列敘述何者正確？

- [x] 透過 `sourceList.add(...)` 新增元素後，唯讀視圖中也會看到該新增元素
- [ ] 它是 `sourceList` 的深層拷貝（Deep Copy），與原集合完全獨立
- [ ] 呼叫 `unmodifiableList.set(0, val)` 會靜默失敗而不拋出任何例外
- [ ] `sourceList` 若包含 `null` 元素，呼叫 `Collections.unmodifiableList` 時會拋出 `NullPointerException`

> **解答**：透過 `sourceList.add(...)` 新增元素後，唯讀視圖中也會看到該新增元素（它是底層集合的唯讀視圖）。

---

## 第 17 題
執行下列 Java 21 `SequencedCollection` 相關操作後，輸出結果為何？
```java
var set = new LinkedHashSet<String>();
set.add("A");
set.add("B");
set.add("C");
set.addFirst("B");
System.out.println(set);
```

- [x] `[B, A, C]`
- [ ] `[A, B, C]`
- [ ] `[B, A, B, C]`
- [ ] 拋出 `UnsupportedOperationException`

> **解答**：`[B, A, C]`（`LinkedHashSet.addFirst` 會將已存在的元素移動到最前面）。

---

## 第 18 題
使用 `ArrayDeque` 作為雙向佇列執行以下操作後，印出的結果為何？
```java
Deque<Integer> d = new ArrayDeque<>();
d.offerFirst(1);
d.offerLast(2);
d.offerFirst(3);
System.out.print(d.peekLast() + " ");
for (int x : d) System.out.print(x);
```

- [x] `2 312`
- [ ] `3 213`
- [ ] `2 123`
- [ ] `3 312`

> **解答**：`2 312`（佇列內容由 front 到 back 為 `[3, 1, 2]`，`peekLast()` 為 `2`，迭代順序為 `front -> back`）。

---

## 第 19 題
執行下列 Stream 程式碼時，會發生什麼情況？
```java
Stream.iterate(1, n -> n + 1)
      .sorted()
      .limit(5)
      .forEach(System.out::println);
```

- [x] 程式永遠不會結束（或最終拋出 `OutOfMemoryError`）
- [ ] 印出 `1` 到 `5` 後正常結束
- [ ] 編譯錯誤，無限串流不可呼叫 `sorted()`
- [ ] 拋出 `IllegalStateException`

> **解答**：程式永遠不會結束（`sorted()` 為 stateful 中間操作，對無限 Stream 進行排序永遠無法完成）。

---

## 第 20 題
執行下列 Stream 程式碼，其輸出結果為何？
```java
List.of(1, 2, 3, 4, 1, 2).stream()
    .dropWhile(n -> n < 3)
    .forEach(System.out::print);
```

- [x] `3412`
- [ ] `34`
- [ ] `1212`
- [ ] `123412`

> **解答**：`3412`（`dropWhile` 只作用在前綴，一旦遇到第一個不符合條件的元素 `3`，便停止丟棄並保留後續所有元素）。

---

## 第 21 題
在使用並行串流 `parallelStream()` 時，下列哪一段程式碼保證每次執行都一定會按照原本集合的順序 `12345` 印出？

- [x] `List.of(1, 2, 3, 4, 5).parallelStream().forEachOrdered(System.out::print);`
- [ ] `List.of(1, 2, 3, 4, 5).parallelStream().forEach(System.out::print);`
- [ ] `Set.of(1, 2, 3, 4, 5).parallelStream().forEachOrdered(System.out::print);`
- [ ] `List.of(1, 2, 3, 4, 5).parallelStream().unordered().forEachOrdered(System.out::print);`

> **解答**：`List.of(1, 2, 3, 4, 5).parallelStream().forEachOrdered(System.out::print);`（`parallel().forEach` 不保證順序，必須使用 `forEachOrdered`）。

---

## 第 22 題
執行下列並行 `reduce` 運算時，為什麼結果可能會大於預期的 `6`？
```java
int sum = List.of(1, 2, 3).parallelStream()
              .reduce(10, (a, b) -> a + b, (a, b) -> a + b);
```

- [x] 因為 `identity` 參數 `10` 不是加法的單位元素，會被套用到每個並行分割區上
- [ ] 因為 `combiner` 函式使用了減法而非乘法
- [ ] 因為 `List.of` 回傳的串流不支援並行運算
- [ ] 因為累加器 `(a, b) -> a + b` 不具備結合律（Associativity）

> **解答**：因為 `identity` 參數 `10` 不是加法的單位元素（加法單位元素應為 `0`），並行運算時 `identity` 會套用到每個分割區。

---

## 第 23 題
使用 `Collectors.groupingBy(String::length, Collectors.counting())` 對 `Stream<String>` 進行分組統計時，回傳的 `Map` 型別為何？

- [x] `Map<Integer, Long>`
- [ ] `Map<Integer, Integer>`
- [ ] `Map<String, Long>`
- [ ] `Map<Long, Integer>`

> **解答**：`Map<Integer, Long>`（`Collectors.counting()` 的結果型別固定為 `Long`）。

---

## 第 24 題
比較 `java.util.concurrent.locks.Lock` 介面中的 `lock()` 與 `tryLock()` 方法，下列敘述何者正確？

- [x] `lock()` 會阻塞直到取得鎖定（無回傳值）；`tryLock()` 會立即回傳 `boolean` 表示是否成功取得鎖定
- [ ] `lock()` 與 `tryLock()` 皆會阻塞等待直到取得鎖定
- [ ] 在 `ReentrantReadWriteLock` 中，執行緒持有讀鎖（ReadLock）時可直接呼叫 `writeLock().lock()` 升級為寫鎖
- [ ] `tryLock()` 在無法取得鎖定時會直接拋出 `IllegalMonitorStateException`

> **解答**：`lock()` 會阻塞直到取得鎖定（`void`）；`tryLock()` 會立即回傳 `boolean`（此外，讀鎖不可直接升級為寫鎖，否則會造成死鎖）。

---

## 第 25 題
關於 Java 虛擬執行緒（Virtual Threads），下列敘述何者正確？

- [x] 虛擬執行緒永遠是 daemon 執行緒，且底層是掛載在平台執行緒（carrier thread）上執行
- [ ] 呼叫虛擬執行緒的 `setPriority(Thread.MAX_PRIORITY)` 可有效提升其排程優先權
- [ ] 虛擬執行緒預設是非守護執行緒（non-daemon），會阻止 JVM 結束
- [ ] 虛擬執行緒無法使用 `ThreadLocal` 變數

> **解答**：虛擬執行緒永遠是 daemon 執行緒、呼叫 `setPriority` 無效，且由 carrier thread 執行。

---

## 第 26 題
多執行緒環境下，若將一個共享的 `int` 變數宣告為 `volatile int count = 0;`，並由 10 個執行緒各執行 1000 次 `count++`，最終結果為何？

- [x] 結果可能小於 `10000`，因為 `count++` 不是原子操作
- [ ] 結果必定等於 `10000`，因為 `volatile` 具備鎖定機制
- [ ] 編譯錯誤，`volatile` 不可用於基本型別
- [ ] 拋出 `ConcurrentModificationException`

> **解答**：結果可能小於 `10000`，因為 `volatile` 僅保證記憶體可見性，不保證複合操作 `count++` 的原子性。

---

## 第 27 題
比較 `java.io.PrintStream` 與 `java.io.PrintWriter`，下列敘述何者正確？

- [x] `PrintStream` 是位元組串流（OutputStream），`PrintWriter` 是字元串流（Writer）
- [ ] 兩者皆繼承自 `java.io.Writer`
- [ ] `PrintStream` 在輸出發生 I/O 錯誤時會直接拋出受檢例外 `IOException`
- [ ] `PrintWriter` 無法指定字元編碼（Charset）

> **解答**：`PrintStream` 是位元組串流（會做字元→位元組編碼），`PrintWriter` 是字元串流。

---

## 第 28 題
使用 `Reader.read(char[] cbuf)` 讀取字元資料時，該方法的 `int` 回傳值代表什麼意義？

- [x] 實際讀入陣列的字元個數，若已達串流結尾則回傳 `-1`
- [ ] 陣列 `cbuf` 的總長度
- [ ] 讀入的第一個字元的 Unicode 編碼值
- [ ] 串流中尚未讀取的剩餘字元數

> **解答**：實際讀入陣列的字元個數，若已達串流結尾（EOF）則回傳 `-1`。

---

## 第 29 題
關於 Java 物件序列化（Serialization）與反序列化（Deserialization），下列敘述何者正確？

- [x] 被 `transient` 修飾的欄位在反序列化後，會還原為該型別的預設值（如 `0` 或 `null`）
- [ ] 反序列化時會自動呼叫該可序列化類別的無參數建構子來初始化欄位
- [ ] 自訂序列化邏輯的 `writeObject` 與 `readObject` 方法必須宣告為 `public` 才會被 JVM 呼叫
- [ ] 靜態（`static`）欄位會隨著物件狀態一起被序列化儲存

> **解答**：被 `transient` 修飾的欄位在反序列化後為預設值；反序列化不會呼叫可序列化類別的建構子；`readObject`/`writeObject` 必須是 `private`。

---

## 第 30 題
使用 `DateTimeFormatter.ofPattern("yyyy-mm-dd HH:MM:ss")` 格式化 `LocalDateTime.of(2026, 5, 10, 14, 30, 45)`，結果為何？

- [x] `2026-30-10 14:05:45`
- [ ] `2026-05-10 14:30:45`
- [ ] `2026-30-10 02:05:45`
- [ ] 拋出 `DateTimeException`

> **解答**：`2026-30-10 14:05:45`（`MM` 是月份、`mm` 才是分鐘，這是經典高頻陷阱）。

---

## 第 31 題
在美國日光節約時間（DST）春季撥快一小時的切換點（凌晨 01:30 之後的 1 小時直接跳到 03:00），對 `ZonedDateTime`（2026-03-08T01:30-05:00[America/New_York]）呼叫 `.plusHours(1)`，本地時間（LocalTime）會變成幾點？

- [x] `03:30`
- [ ] `02:30`
- [ ] `01:30`
- [ ] 拋出 `DateTimeException`

> **解答**：`03:30`（`ZonedDateTime.plusHours` 是絕對時間運算，經過 DST 切換點時本地時間會隨之跳轉）。

---

## 第 32 題
比較 `java.time.Period` 與 `java.time.Duration`，下列哪一個操作是合法且不會在執行期拋出例外的？

- [x] `LocalDateTime.now().plus(Period.ofMonths(2))`
- [ ] `LocalDate.now().plus(Duration.ofHours(5))`
- [ ] `LocalTime.now().plus(Period.ofDays(1))`
- [ ] `Instant.now().plus(Period.ofWeeks(1))`

> **解答**：`LocalDateTime.now().plus(Period.ofMonths(2))`（`Period` 為日期期間，不可用於僅有時間的 `LocalTime` 或 `Instant`；`Duration` 為時間期間，不可用於僅有日期的 `LocalDate`）。

---

## 第 33 題
在 Java 模組描述檔 `module-info.java` 中，若模組 A 希望讓模組 B 能夠在執行期透過反射（Reflection）存取其私有（private）成員，但又不想讓其他模組存取，應該使用哪一個指令？

- [x] `opens com.example.internal to moduleB;`
- [ ] `exports com.example.internal to moduleB;`
- [ ] `requires transitive moduleB;`
- [ ] `provides com.example.internal with moduleB;`

> **解答**：`opens com.example.internal to moduleB;`（`opens` 開放套件給反射存取，`to` 可限定特定模組）。

---

## 第 34 題
執行下列程式碼後，螢幕上會印出什麼？
```java
boolean b1 = Boolean.valueOf("1");
boolean b2 = Boolean.valueOf("TRUE");
int num = Integer.valueOf("a", 16);
System.out.println(b1 + " " + b2 + " " + num);
```

- [x] `false true 10`
- [ ] `true true 10`
- [ ] `false false 10`
- [ ] 拋出 `NumberFormatException`

> **解答**：`false true 10`（`Boolean.valueOf` 忽略大小寫只認 `"true"`，`"1"` 回傳 `false`；`Integer.valueOf("a", 16)` 以 16 進位解析得到 `10`）。

---

## 第 35 題
執行下列位元運算與邏輯運算程式碼後，輸出結果為何？
```java
int a = 5;
int b = ~a;
int c = 10;
if (a > 10 & ++c > 10) {}
System.out.println(b + " " + c);
```

- [x] `-6 11`
- [ ] `-5 10`
- [ ] `-6 10`
- [ ] `-5 11`

> **解答**：`-6 11`（位元反轉公式 `~n = -n - 1` 得 `-6`；單個 `&` 為不短路運算，右側 `++c` 仍會執行）。

---

## 第 36 題
若類別中只有一個方法 `void compute(float f)`，當執行 `compute(3.14);` 時會發生什麼情況？

- [x] 編譯錯誤，無法將 `double` 自動轉換為 `float`
- [ ] 編譯成功，`3.14` 自動窄化為 `float`
- [ ] 執行期拋出 `ClassCastException`
- [ ] 編譯成功，但數值會被截斷為 `3.0f`

> **解答**：編譯錯誤，無法將 `double` 自動轉換為 `float`（浮點數字面值預設為 `double`，Java 不會自動將 `double` 窄化成 `float`）。

---

## 第 37 題
在一個類別中宣告了 `private final int value;`，若該類別有兩個建構子，下列哪種寫法可以通過編譯？

- [x] 在實例初始化區塊中給 `value` 賦值，且兩個建構子內部都不再對 `value` 賦值
- [ ] 僅在第一個建構子中給 `value` 賦值，第二個建構子不賦值也不呼叫 `this()`
- [ ] 在實例初始化區塊中給 `value` 賦值，並在建構子中再次修改 `value` 的值
- [ ] 不在任何地方賦值，讓 `value` 自動取得預設值 `0`

> **解答**：在實例初始化區塊中給 `value` 賦值，且兩個建構子內部都不再對 `value` 賦值（`final` 欄位必須在每個建構路徑中被明確賦值且僅能賦值一次）。

---

## 第 38 題
下列哪一段 `var` 的使用情境會導致編譯錯誤？

- [x] `var x = 10; x = "Hello";`
- [ ] `for (var item : List.of("A", "B")) { System.out.println(item); }`
- [ ] `try (var in = new FileInputStream("a.txt")) { }`
- [ ] `var map = new HashMap<String, List<Integer>>();`

> **解答**：`var x = 10; x = "Hello";`（`var` 型別一旦在初始化時推斷完成即固定，之後不可指派不相容的型別）。

---

## 第 39 題
在以下多載方法中：
```java
void run(Object o) { System.out.print("1"); }
void run(Number n) { System.out.print("2"); }
void run(Integer... i) { System.out.print("3"); }
```
當呼叫 `run(42)` 時，會輸出什麼結果？

- [x] `2`
- [ ] `1`
- [ ] `3`
- [ ] 編譯錯誤

> **解答**：`2`（`42` 在階段 2 裝箱為 `Integer` 後，依據最精確父型別匹配原則，優先選擇 `Number` 而非 `Object` 或 `varargs`）。

---

## 第 40 題
若子類別 `Child` 繼承父類別 `Parent`，兩者皆包含 `static` 初始化區塊、實例初始化區塊與建構子。建立 `new Child()` 時，下列哪兩個區塊的執行順序是正確的？

- [x] `Parent` 實例區塊 → `Parent` 建構子 → `Child` 實例區塊 → `Child` 建構子
- [ ] `Child` 實例區塊 → `Parent` 實例區塊 → `Parent` 建構子 → `Child` 建構子
- [ ] `Parent` 建構子 → `Parent` 實例區塊 → `Child` 建構子 → `Child` 實例區塊
- [ ] `Parent` 實例區塊 → `Child` 實例區塊 → `Parent` 建構子 → `Child` 建構子

> **解答**：`Parent` 實例區塊 → `Parent` 建構子 → `Child` 實例區塊 → `Child` 建構子（子類別建構子第一行隱含呼叫 `super()`，因此父類別的實例初始化與建構子會先完整執行）。

---

## 第 41 題
關於 Java 介面中的 `default` 方法與 `static` 方法，下列哪一個宣告能通過編譯？

- [x] `private static void secretHelper() {}`
- [ ] `default static void helper() {}`
- [ ] `final default void helper() {}`
- [ ] `protected void helper() {}`

> **解答**：`private static void secretHelper() {}`（Java 9 起介面支援 `private` 與 `private static` 方法；`default` 不可與 `static` 或 `final` 混用）。

---

## 第 42 題
觀察以下包含 `record` 覆寫方法的定義：
```java
record Person(String name, int age) {
    @Override
    public String name() {
        return name.toUpperCase();
    }
}
```
關於此 `record` 的行為，下列敘述何者正確？

- [x] 編譯成功，呼叫 `p.name()` 會回傳大寫字串，但 `p.toString()` 仍印出原始傳入的 `name`
- [ ] 編譯錯誤，不允許覆寫 `record` 自動產生的 accessor 方法
- [ ] 編譯成功，呼叫 `p.name()` 與 `p.toString()` 都會輸出大寫字串
- [ ] 編譯錯誤，`record` 的所有方法隱含 `final` 不可覆寫

> **解答**：編譯成功，呼叫 `p.name()` 會回傳大寫字串，但 `p.toString()` 仍印出原始傳入的 `name`（`record` 可覆寫 accessor、`toString`、`equals` 或 `hashCode`）。

---

## 第 43 題
在以下 `enum` 定義中：
```java
enum Counter {
    INSTANCE;
    private int val = 0;
    public void inc() { val++; }
    public int get() { return val; }
}
```
若在程式兩處分別取得 `Counter c1 = Counter.INSTANCE;` 與 `Counter c2 = Counter.INSTANCE;`，並執行 `c1.inc();`，則 `c2.get()` 的值為何？

- [x] `1`
- [ ] `0`
- [ ] 編譯錯誤，`enum` 不可定義非靜態實例欄位
- [ ] 執行期拋出 `IllegalStateException`

> **解答**：`1`（Enum 常數在 JVM 中為單例，所有參照指向同一個實例，實例欄位狀態會被共享）。

---

## 第 44 題
執行下列程式碼（Java 21）時，會發生什麼結果？
```java
Object obj = null;
switch (obj) {
    case String s -> System.out.println("String");
    default -> System.out.println("Default");
}
```

- [x] 拋出 `NullPointerException`
- [ ] 印出 `Default`
- [ ] 印出 `String`
- [ ] 編譯錯誤，必須加上 `case null` 才能通過編譯

> **解答**：拋出 `NullPointerException`（Pattern Matching `switch` 中若未明寫 `case null`，傳入 `null` 會直接拋出 `NullPointerException`）。

---

## 第 45 題
使用 `TreeSet` 儲存元素時，若對一個非空的 `TreeSet<String>` 呼叫 `treeSet.addFirst("Z")`，會發生什麼結果？

- [x] 拋出 `UnsupportedOperationException`
- [ ] `"Z"` 會被強制放到集合的第一個位置，破壞原本的自然排序
- [ ] `"Z"` 會被加入並自動依照字母順序重新排列
- [ ] 編譯錯誤，`TreeSet` 沒有 `addFirst` 方法

> **解答**：拋出 `UnsupportedOperationException`（`TreeSet` 為排序集合，不支援指定位置的 `addFirst` / `addLast` 操作）。

---

## 第 46 題
當需要將 `List<List<String>> nested = List.of(List.of("A", "B"), List.of("C"));` 轉換為包含 `"A", "B", "C"` 的單層 `Stream<String>` 時，應該使用哪一個操作？

- [x] `nested.stream().flatMap(List::stream)`
- [ ] `nested.stream().map(List::stream)`
- [ ] `nested.stream().mapMulti((list, consumer) -> list.stream())`
- [ ] `nested.stream().reduce(Stream::concat)`

> **解答**：`nested.stream().flatMap(List::stream)`（`map` 會產生 `Stream<Stream<String>>`，`flatMap` 才能將巢狀串流攤平為單層 `Stream<String>`）。

---

## 第 47 題
在多執行緒程式中，若執行緒 A 正在執行純 CPU 運算迴圈（未呼叫 `sleep` 或 `wait`），此時執行緒 B 呼叫 `threadA.interrupt()`，會發生什麼情況？

- [x] 執行緒 A 的中斷狀態旗標（interrupt status）被設為 `true`，但仍繼續執行直到自行檢查該旗標
- [ ] 執行緒 A 會立即強制終止並拋出 `InterruptedException`
- [ ] 執行緒 A 的狀態會立即變為 `TERMINATED`
- [ ] 執行緒 B 會被阻塞直到執行緒 A 結束運算

> **解答**：執行緒 A 的中斷狀態旗標（interrupt status）被設為 `true`，但仍繼續執行（`interrupt()` 只設定旗標，不會強制中斷正在運行的執行緒）。

---

## 第 48 題
關於 `Writer.write(char[] cbuf)` 方法的行為，下列敘述何者正確？

- [x] 它會將整個 `cbuf` 字元陣列的所有元素寫入串流，且回傳型別為 `void`
- [ ] 它會回傳實際寫入串流的字元個數（`int`）
- [ ] 它只會寫入陣列中遇到第一個 `\0` 空字元之前的內容
- [ ] 它只能用於寫入 ASCII 編碼的字元

> **解答**：它會將整個 `cbuf` 字元陣列的所有元素寫入串流，且回傳型別為 `void`（與 `Reader.read(char[])` 回傳 `int` 不同）。

---

## 第 49 題
執行下列 `LocalDate` 程式碼後，印出的日期為何？
```java
LocalDate date = LocalDate.of(2026, 1, 31);
date.plusMonths(1);
System.out.println(date);
```

- [x] `2026-01-31`
- [ ] `2026-02-28`
- [ ] `2026-03-03`
- [ ] 拋出 `DateTimeException`

> **解答**：`2026-01-31`（`LocalDate` 是不可變物件，`plusMonths(1)` 會回傳新的物件，原變數 `date` 不受影響；若接收回傳值則會自動調整為 `2026-02-28`）。

---

## 第 50 題
在 `module-info.java` 中，若模組 `app.main` 需要使用 `java.sql` 模組中的類別，並將自身的 `com.app.api` 套件公開給其他模組使用，下列哪組指令是正確的？

- [x] `requires java.sql;` 與 `exports com.app.api;`
- [ ] `requires java.sql.Connection;` 與 `exports com.app.api.*;`
- [ ] `imports java.sql;` 與 `opens com.app.api;`
- [ ] `uses java.sql;` 與 `provides com.app.api;`

> **解答**：`requires java.sql;` 與 `exports com.app.api;`（`requires` 後面接模組名稱，`exports` 後面接套件名稱）。