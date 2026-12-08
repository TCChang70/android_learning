# Java Record 與 Enum 學習文件

> **適用版本**：Java 21 LTS（Enum 自 Java 5；Record 自 Java 16 正式；Record Pattern 自 Java 21 正式）
> **學習對象**：已會 Java 類別、建構子、介面、泛型基本語法，想補上現代 Java 資料建模能力的人
> **範例程式**：`examples/record_enum/`（全部可直接編譯執行）
> **預估時間**：3–5 小時（含練習）

---

## 目錄

- [0. 開始之前](#0-開始之前)
- [Part 1 — Enum 列舉](#part-1--enum-列舉)
- [Part 2 — Record 記錄類別](#part-2--record-記錄類別)
- [Part 3 — 整合實戰：訂單狀態機](#part-3--整合實戰訂單狀態機)
- [Part 4 — 比較與選用指南](#part-4--比較與選用指南)
- [Part 5 — 練習題（含解答）](#part-5--練習題含解答)
- [Part 6 — 自我測驗](#part-6--自我測驗)
- [Part 7 — 速查表](#part-7--速查表)
- [Part 8 — 延伸學習](#part-8--延伸學習)

---

## 0. 開始之前

### 0.1 為什麼要學這兩件事？

寫 Java 時很常出現兩種「樣板地獄」：

1. **一組固定選項用 `int` 或 `String` 表示** → 打錯字編譯不會錯、可傳入非法值、switch 無法窮舉。
2. **一個只有資料的類別** → 明明只有 3 個欄位，卻要手寫建構子、getter、`equals`、`hashCode`、`toString` 近百行。

`enum` 與 `record` 就是 Java 對這兩個問題的官方解答：

```
enum   → 「有哪些種類／狀態？」   固定、有限、每個常數都是單例
record → 「一組資料的組合」       不可變、值語意（value semantics）
```

兩者搭配起來，就能用很少的程式碼建立**型別安全又不可變**的領域模型。

### 0.2 版本需求對照

| 特性 | 正式版本 | 本文件哪裡用到 |
|------|----------|----------------|
| `enum` | Java 5 | Part 1 全部 |
| `switch` expression（`->`） | Java 14 | 1.10、Part 3 |
| `record` | Java 16 | Part 2 全部 |
| `sealed interface` | Java 17 | 2.9 |
| Record pattern / pattern matching for switch | Java 21 | 2.9、`RecordPatternDemo` |

> 建議直接使用 **JDK 21**，`examples/record_enum/` 的程式都在 JDK 21.0.5 編譯與執行過。

### 0.3 執行範例程式

```powershell
cd examples\record_enum
javac -encoding UTF-8 *.java

java EnumBasics
java EnumAdvanced
java RecordBasics
java RecordAdvanced
java RecordPatternDemo
java RecordSerializationDemo
java RecordEnumDemo
```

各檔案負責的主題：

| 檔案 | 主題 |
|------|------|
| `EnumBasics.java` | enum 基本語法、`values()` / `valueOf()` / `ordinal()`、`==`、switch |
| `EnumAdvanced.java` | 欄位建構子、抽象方法、介面、`EnumSet` / `EnumMap`、狀態機 |
| `RecordBasics.java` | record 基本語法與自動產生的成員 |
| `RecordAdvanced.java` | 緊湊建構子、靜態工廠、泛型／局部 record、record pattern |
| `RecordPatternDemo.java` | 巢狀 record pattern + `when` 守衛 |
| `RecordSerializationDemo.java` | record 序列化時會呼叫建構子 |
| `RecordEnumDemo.java` | Record + Enum 整合的訂單狀態機 |

---

# Part 1 — Enum 列舉

## 1.1 概念（What）

`enum`（列舉）是**一組固定常數的型別**。

就像紅綠燈只有紅、黃、綠三種燈號，或一週只有一到日：數量固定、名稱明確、不會突然多出一個「藍燈」。`enum` 讓編譯器幫你保證「只會出現這幾個合法值」。

它不只是常數集合，而是**真正的類別**：

- 每個常數都是該 enum 的**單例物件**（整個 JVM 只有一個）。
- 可以有欄位、建構子、方法，甚至每個常數有不同行為。
- 可以實作介面。
- 不能 `new`，也不能被外部繼承來新增常數。

## 1.2 使用時機（When）

- 固定選項：星期、月份、季節、角色（ADMIN / USER）、幣別。
- 狀態機：訂單狀態、付款狀態、設備狀態。
- 策略選擇：加減乘除、折扣規則、排序方式。
- 取代 magic number / magic string：`if (status == 3)` → `if (status == PAID)`。
- 需要 `switch` 窮舉檢查的場合。

**不適合**：值會由使用者自由輸入、或會頻繁新增（例如商品分類）。那應該用資料庫 table 或一般類別。

## 1.3 語法結構

```java
enum <EnumName> {
    // 1. 常數一定要放在最前面，以逗號分隔
    <CONSTANT_1>, <CONSTANT_2>, <CONSTANT_3>;

    // 2. 以下都是選用
    private final <Type> <field>;

    <EnumName>(<參數>) {   // 建構子隱含 private
        this.<field> = <參數>;
    }

    <ReturnType> <method>() {
        // ...
    }
}
```

規則：

- 常數必須是第一個成員，而且只能有這些常數。
- 常數隱含 `public static final`。
- 建構子隱含 `private`，不能寫 `public` / `protected`。
- 若常數後面還有其他成員，常數最後要加分號 `;`。
- enum 隱含繼承 `java.lang.Enum`，所以**不能再 `extends` 其他類別**，但可以 `implements` 多個介面。

## 1.4 最小可執行範例

```java
public class EnumMinimal {
    enum Day { MON, TUE, WED }

    public static void main(String[] args) {
        Day d = Day.WED;
        System.out.println(d);            // WED（toString）
        System.out.println(d.ordinal());  // 2（從 0 開始）
        System.out.println(d == Day.WED); // true（單例，直接用 ==）
    }
}
```

**預期輸出**

```text
WED
2
true
```

> 完整範例：`examples/record_enum/EnumBasics.java`

## 1.5 一定要會的核心 API

| 方法 | 說明 | 注意 |
|------|------|------|
| `values()` | 回傳所有常數的陣列 | 每次呼叫都是**新陣列**，改它不影響 enum |
| `valueOf(String)` | 依常數名稱取得常數 | 名稱必須完全相符，否則 `IllegalArgumentException` |
| `name()` | 常數名稱字串 | 不可覆寫 |
| `ordinal()` | 宣告順序（從 0 開始） | **不要存進資料庫**，順序一改就錯 |
| `compareTo(other)` | 依 `ordinal()` 比較 | 只適合「順序有意義」的 enum |
| `toString()` | 印出用的字串 | 可覆寫；`name()` 不會跟著變 |

```java
enum Level { LOW, MEDIUM, HIGH }

Level lv = Level.MEDIUM;
System.out.println(lv.name());                    // MEDIUM
System.out.println(lv.ordinal());                 // 1
System.out.println(Level.valueOf("HIGH"));        // HIGH
System.out.println(lv.compareTo(Level.HIGH));     // -1
System.out.println(lv.compareTo(Level.LOW));      // 1
```

### `name()` vs `toString()`

```java
enum Status {
    PENDING("待付款");

    private final String label;
    Status(String label) { this.label = label; }

    @Override
    public String toString() { return label; }
}

System.out.println(Status.PENDING.name());     // PENDING
System.out.println(Status.PENDING.toString()); // 待付款
```

若要寫入資料庫或做為 API 值，**用 `name()` 或另外定義 `code`**，不要用 `toString()`（因為它可以被改，而且格式不是契約）。

## 1.6 進階：欄位、建構子與方法

`enum` 可以攜帶資料。常數後面的括號就是呼叫建構子：

```java
enum Planet {
    MERCURY(3.303e+23, 2.4397e6),
    EARTH(5.976e+24, 6.37814e6),
    MARS(6.421e+23, 3.3972e6);

    private final double mass;   // kg
    private final double radius; // m

    Planet(double mass, double radius) {  // 隱含 private
        this.mass = mass;
        this.radius = radius;
    }

    double surfaceGravity() {
        return 6.67300E-11 * mass / (radius * radius);
    }
}
```

`EnumAdvanced.java` 的輸出：

```text
MERCURY 重力 = 3.70 m/s²
EARTH 重力 = 9.80 m/s²
MARS 重力 = 3.71 m/s²
```

重點：

- 每個常數在類別載入時**只建立一次**。
- 常數的建構子參數可以是簡單運算式（例如 `1 + 2`）。
- 欄位建議 `private final`，避免所有常數共用可變狀態。
- static 初始化順序：先建立所有常數 → 再執行 `static { }` 區塊。因此 `static` 區塊裡可以安全地走訪 `values()` 建表。

```java
private static final Map<String, Planet> BY_NAME = new HashMap<>();

static {
    for (Planet p : values()) {
        BY_NAME.put(p.name(), p);
    }
}
```

## 1.7 進階：每個常數有不同行為（策略模式）

在 enum 宣告 `abstract` 方法，讓每個常數提供自己的實作：

```java
enum Operation {
    PLUS("+") {
        @Override double apply(double a, double b) { return a + b; }
    },
    MINUS("-") {
        @Override double apply(double a, double b) { return a - b; }
    },
    TIMES("*") {
        @Override double apply(double a, double b) { return a * b; }
    },
    DIVIDE("/") {
        @Override double apply(double a, double b) {
            if (b == 0) throw new ArithmeticException("除以零");
            return a / b;
        }
    };

    private final String symbol;
    Operation(String symbol) { this.symbol = symbol; }

    abstract double apply(double a, double b);

    @Override public String toString() { return symbol; }
}
```

使用：

```java
for (Operation op : Operation.values()) {
    System.out.println("10 " + op + " 4 = " + op.apply(10, 4));
}
```

輸出：

```text
10 + 4 = 14.0
10 - 4 = 6.0
10 * 4 = 40.0
10 / 4 = 2.5
```

這種寫法把「選擇行為」的責任交給 enum 本身，呼叫端不需要寫一長串 `switch`。這其實就是**策略模式（Strategy Pattern）** 的簡化版。

> 小提醒：有常數專屬 class body（`PLUS { ... }`）的常數，執行時期會是匿名子類別，所以 `Operation.PLUS.getClass()` 不會等於 `Operation.class`。不要依賴 `getClass()` 做判斷。

## 1.8 進階：實作介面

enum 只能繼承一個類別（而且已被 `java.lang.Enum` 占用），但可以實作多個介面：

```java
interface Describable {
    String description();
}

enum Planet implements Describable {
    // ...
    @Override
    public String description() {
        return name() + " 重力 = " + String.format("%.2f", surfaceGravity()) + " m/s²";
    }
}
```

好處是呼叫端可以針對介面寫程式：

```java
List<Describable> items = List.of(Planet.EARTH, Planet.MARS);
for (Describable d : items) {
    System.out.println(d.description());
}
```

## 1.9 進階：`EnumSet` 與 `EnumMap`

這兩個是專為 enum 設計的集合，**比 `HashSet` / `HashMap` 更快、更省記憶體**。

| 類別 | 用途 | 底層 |
|------|------|------|
| `EnumSet<E>` | 一組 enum 常數 | bit vector（位元遮罩） |
| `EnumMap<K extends Enum<K>, V>` | enum 對應值 | 陣列，用 `ordinal()` 當索引 |

```java
// 假設已有 enum OrderStatus { PENDING, PAID, SHIPPED, DONE, CANCELLED }
EnumSet<OrderStatus> active = EnumSet.of(OrderStatus.PAID, OrderStatus.SHIPPED);
System.out.println(active);                      // [PAID, SHIPPED]
System.out.println(EnumSet.complementOf(active)); // 其餘常數
System.out.println(EnumSet.allOf(OrderStatus.class));
System.out.println(EnumSet.noneOf(OrderStatus.class));
System.out.println(EnumSet.range(OrderStatus.PENDING, OrderStatus.PAID));

EnumMap<OrderStatus, Integer> count = new EnumMap<>(OrderStatus.class);
count.put(OrderStatus.PENDING, 3);
count.put(OrderStatus.PAID, 7);
count.merge(OrderStatus.PAID, 1, Integer::sum);
System.out.println(count); // {PENDING=3, PAID=8}
```

注意：

- `EnumSet` 不允許 `null`，且**不是執行緒安全**。
- `EnumMap` 的 key 不可為 `null`，value 可以。
- 印出來的順序就是 enum 的宣告順序。

## 1.10 搭配 `switch`

```java
// 假設已有 enum OrderStatus { PENDING, PAID, SHIPPED, DONE, CANCELLED }
OrderStatus status = OrderStatus.PAID;

String text = switch (status) {
    case PENDING -> "等待付款";
    case PAID, SHIPPED -> "處理中";
    case DONE -> "已完成";
    case CANCELLED -> "已取消";
};
```

好處：**窮舉檢查（exhaustiveness）**。當你新增一個常數，這裡若沒補上 `case`，編譯器會直接報錯。

```java
// ❌ 不建議：default 會把未來新增的狀態默默吃掉
switch (status) {
    case PENDING -> handlePending();
    case PAID -> handlePaid();
    default -> handleUnknown();   // 新增 SHIPPED 時不會編譯失敗，容易漏邏輯
}
```

> 只有在你「真的想統一處理未知狀態」時才用 `default`；否則讓編譯器幫你檢查。

## 1.11 常見錯誤（Common Pitfalls）

### ❌ 用 `ordinal()` 存資料庫

```java
// ❌ 順序一改，歷史資料全部錯位
db.save(status.ordinal());
```

```java
// ✅ 存 name() 或自訂穩定 code
db.save(status.name());          // "PAID"
db.save(status.code());          // 自訂 "P"
```

### ❌ `valueOf()` 大小寫或空白不符

```java
// ❌ 拋出 IllegalArgumentException: No enum constant ...paid
Status.valueOf("paid");
```

```java
// ✅ 正規化後再查，或自訂 fromCode()
Status.valueOf(input.trim().toUpperCase());
```

### ❌ 把 `null` 丟進 switch

```java
Status s = null;
String label = switch (s) {   // ❌ 執行時 NullPointerException
    case PENDING -> "待付款";
    default -> "其他";
};
```

```java
// ✅ 先檢查 null，或提供 UNKNOWN 常數
Status s = null;
if (input != null) {
    s = Status.valueOf(input.trim().toUpperCase());
}
if (s == null) {
    // 使用預設值，或丟出有意義的例外
}
```

### ❌ 建構子寫 `public`

```java
enum Foo {
    A;
    public Foo() { }   // ❌ 編譯錯誤：enum constructor 只能是 private
}
```

### ❌ 常數沒有放在最前面

```java
enum Foo {
    private int x;     // ❌ 常數必須是第一個成員
    A, B;
}
```

### ❌ 在 enum 裡放可變共享狀態

```java
enum Counter {
    INSTANCE;
    int count = 0;              // ❌ 所有程式共用，非執行緒安全
}
```

```java
// ✅ 需要共享狀態就用獨立的類別 + 同步機制，不要塞進 enum
```

## 1.12 小結

- `enum` 是**型別安全**的固定常數集合，每個常數都是單例。
- 常數可帶欄位、方法、不同行為，也能實作介面。
- 用 `name()` 持久化，不要用 `ordinal()`。
- 用 `EnumSet` / `EnumMap` 取代一般集合。
- `switch` 不寫 `default`，讓編譯器幫你抓漏。

**現在試試看**：把 `EnumBasics` 的 `Day` 加上 `isWeekend()` 方法，並用 `switch` 印出「週末」或「工作日」。

---

# Part 2 — Record 記錄類別

## 2.1 概念（What）

`record` 是**不可變的資料載體（immutable data carrier）**。

就像身分證影本：上面的資料建立後不能塗改，要改只能**換一張新的**。`record` 讓你用一行宣告「有哪些欄位」，編譯器自動幫你產生欄位、建構子、存取器、`equals`、`hashCode`、`toString`。

```java
record Point(int x, int y) { }
```

這樣就完成了。等價於以前要寫幾十行的類別。

## 2.2 使用時機（When）

適合：

- DTO / API 請求與回應 / 查詢結果。
- 方法需要回傳多個值（`Point`、`Range`、`Pair`）。
- Value Object：`Money`、`Coordinate`、`DateRange`。
- 事件、訊息、設定快照。
- 需要正確 `equals` / `hashCode` 的 Map key。
- 搭配 `sealed interface` + pattern matching 做資料解構。

**不適合**：

- JPA / Hibernate 的 **Entity**（需要無參數建構子、可變欄位、proxy）。
- 需要繼承體系或大量 setter 的可變物件。
- 需要「逐步建構」的複雜物件（用 Builder）。
- 內容很大的資料（複製成本高，且深拷貝不易）。

## 2.3 語法結構

```java
record <Name>(<Type> <component1>, <Type> <component2>, ...) implements <Interface> {
    // 選用：緊湊建構子、靜態工廠、方法、靜態欄位
}
```

### 編譯器自動產生的成員

| 成員 | 內容 |
|------|------|
| 欄位 | 每個元件一個 `private final` 欄位 |
| 建構子 | 正規建構子（canonical constructor），參數順序與元件相同 |
| 存取器 | `x()`、`y()`（**不是** `getX()`） |
| `equals()` | 依所有元件值比較 |
| `hashCode()` | 依所有元件值計算 |
| `toString()` | `Point[x=3, y=4]` 形式 |

### 限制

- 隱含 `final`，不能被繼承，也不能 `extends` 其他類別（已繼承 `java.lang.Record`）。
- 不能宣告 instance field（只能有元件對應的欄位）。
- 可以宣告 `static` 欄位與 `static` 方法。
- 可以有額外建構子，但必須 `this(...)` 呼叫正規建構子。
- 可以實作介面、可以是泛型、可以是局部（local）record。
- 不能是 `abstract`。

## 2.4 最小可執行範例

```java
record Point(int x, int y) { }

public class RecordMinimal {
    public static void main(String[] args) {
        Point p = new Point(3, 4);
        System.out.println(p);            // Point[x=3, y=4]
        System.out.println(p.x());        // 3
        System.out.println(p.equals(new Point(3, 4))); // true
    }
}
```

**預期輸出**

```text
Point[x=3, y=4]
3
true
```

> 完整範例：`examples/record_enum/RecordBasics.java`

```java
Point p = new Point(3, 4);
Point q = new Point(3, 5);

p.equals(q);                    // false
p.hashCode() == q.hashCode();   // 通常 false
p.toString();                   // "Point[x=3, y=4]"

// p.x = 10;   // ❌ 編譯錯誤：欄位是 private final
// p.setX(10); // ❌ 沒有 setter
```

## 2.5 建構子三種寫法

### (1) 正規建構子（canonical constructor）

參數完全對應元件，必須自己賦值：

```java
record Range(int min, int max) {
    Range(int min, int max) {
        if (min > max) throw new IllegalArgumentException("min > max");
        this.min = min;
        this.max = max;
    }
}
```

### (2) 緊湊建構子（compact constructor）— 最常用

不寫參數列，只寫驗證／正規化；編譯器會在最後自動把參數賦值給欄位：

```java
record Range(int min, int max) {
    Range {
        if (min > max) {
            throw new IllegalArgumentException("min 不可大於 max: " + min + " > " + max);
        }
    }
}
```

可以重新指定參數，最後會用新值賦予欄位：

```java
record User(String name, String email) {
    User {
        name = name == null ? "" : name.trim();
        email = email == null ? "" : email.trim().toLowerCase();
        if (name.isEmpty()) throw new IllegalArgumentException("name 不可空白");
    }
}
```

### (3) 額外建構子

必須第一行呼叫 `this(...)`：

```java
record Point(int x, int y) {
    Point() {
        this(0, 0);   // ✅ 必須 delegate 到正規建構子
    }

    Point(int v) {
        this(v, v);
    }
}
```

## 2.6 自訂方法與靜態工廠

record 內可以加任何方法，但**不會影響** `equals` / `hashCode` / `toString`（它們只看元件）：

```java
record Range(int min, int max) implements Comparable<Range> {

    Range {
        if (min > max) throw new IllegalArgumentException("min > max");
    }

    static Range of(int a, int b) {
        return new Range(Math.min(a, b), Math.max(a, b));
    }

    int length() { return max - min; }

    boolean contains(int value) { return value >= min && value <= max; }

    Range intersect(Range other) {
        int lo = Math.max(min, other.min);
        int hi = Math.min(max, other.max);
        return lo <= hi ? new Range(lo, hi) : null;
    }

    @Override
    public int compareTo(Range o) {
        return Integer.compare(length(), o.length());
    }
}
```

```java
Range r = new Range(3, 10);
System.out.println(r.length());                  // 7
System.out.println(r.contains(7));               // true
System.out.println(r.intersect(new Range(8, 20))); // Range[min=8, max=10]
System.out.println(Range.of(10, 3));             // Range[min=3, max=10]
```

靜態工廠的優點：可以回傳快取物件、做參數正規化、讓名稱更有語意（`Range.of` 比 `new` 清楚）。

## 2.7 實作介面

```java
record Range(int min, int max) implements Comparable<Range> {
    @Override
    public int compareTo(Range o) {
        return Integer.compare(max - min, o.max - o.min);
    }
}
```

record 不能繼承類別，但**可以實作多個介面**，這點和 enum 一樣。常搭配：

- `Comparable`：排序。
- `Serializable`：序列化。
- 自訂介面：`Describable`、`Shape`。

## 2.8 泛型與局部 record

### 泛型 record

```java
record Pair<A, B>(A first, B second) {
    <C> Pair<A, C> withSecond(C newSecond) {
        return new Pair<>(first, newSecond);
    }
}

Pair<String, Integer> p = new Pair<>("apple", 3);
System.out.println(p.withSecond(3.5)); // Pair[first=apple, second=3.5]
```

### 局部 record（local record）

宣告在方法內，只用來整理中繼資料，作用域僅限該方法：

```java
static int manhattanDistance(Point a, Point b) {
    record Delta(int dx, int dy) {
        int total() { return Math.abs(dx) + Math.abs(dy); }
    }
    Delta d = new Delta(a.x() - b.x(), a.y() - b.y());
    return d.total();
}
```

好處是不用為了兩行邏輯新增一個類別檔，也不會汙染套件命名空間。

## 2.9 Record Pattern（Java 21）

Record pattern 讓你**直接解構** record 的元件：

```java
record Point(int x, int y) { }

Object obj = new Point(1, 2);

if (obj instanceof Point(int x, int y)) {
    System.out.println("x=" + x + ", y=" + y);   // x=1, y=2
}
```

搭配 `switch` 與 `sealed interface`：

```java
sealed interface Shape permits Circle, Rectangle { }
record Circle(double radius) implements Shape { }
record Rectangle(double width, double height) implements Shape { }

static double area(Shape shape) {
    return switch (shape) {
        case Circle c -> Math.PI * c.radius() * c.radius();
        case Rectangle r -> r.width() * r.height();
    };
}
```

還可以**巢狀解構 + 守衛條件**：

```java
record Point(int x, int y) { }
record Line(Point start, Point end) { }

static String describe(Object o) {
    return switch (o) {
        case Line(Point(int x1, int y1), Point(int x2, int y2))
                when x1 == x2 && y1 == y2 -> "起終點相同的線段";
        case Line(Point start, Point end) -> "線段 " + start + " -> " + end;
        case Point(int x, int y) -> "點 (" + x + ", " + y + ")";
        default -> "未知型別";
    };
}
```

`RecordPatternDemo.java` 的輸出：

```text
點 (3, 4)
線段 Point[x=0, y=0] -> Point[x=5, y=2]
起終點相同的線段
未知型別
```

> 這需要 Java 21。若你用的是 17，只能使用 `instanceof` 的型別模式（沒有 record 解構）。

## 2.10 序列化：record 會呼叫建構子

這是 record 和一般 `Serializable` 類別很重要的差異。

一般類別反序列化時**不會**呼叫建構子（所以驗證常被繞過）；但 record 反序列化時**會呼叫正規建構子**，因此驗證邏輯會確實執行。

```java
record Temperature(int celsius) implements Serializable {
    Temperature {
        if (celsius < -273) throw new IllegalArgumentException("低於絕對零度");
        System.out.println("[建構子] 建立 Temperature(" + celsius + ")");
    }
}
```

```text
[建構子] 建立 Temperature(25)
--- 序列化完成，開始反序列化 ---
[建構子] 建立 Temperature(25)
讀回: Temperature[celsius=25]
```

> 完整範例：`examples/record_enum/RecordSerializationDemo.java`

反過來說，如果建構子會拋例外，壞資料在反序列化時就會失敗，而不會偷偷建立出非法物件。

## 2.11 限制與重要注意事項

### (1) 不可變是「淺層」的

record 只保證**欄位參考**不變，不保證欄位指向的物件不變：

```java
record Team(String name, List<String> members) { }

List<String> list = new ArrayList<>(List.of("Alice"));
Team t = new Team("A", list);

list.add("Bob");          // ⚠️ 外部仍然改得到
System.out.println(t);    // Team[name=A, members=[Alice, Bob]]
```

✅ 防禦性複製：

```java
record Team(String name, List<String> members) {
    Team {
        members = List.copyOf(members);   // 建立不可變副本
    }
}
```

之後 `members()` 回傳的是不可變 List，外部無法再改。

### (2) 陣列元件的 `equals` 是參考比較

```java
record A(int[] values) { }

new A(new int[]{1, 2}).equals(new A(new int[]{1, 2})); // ❌ false
```

因為自動產生的 `equals` 對陣列只用參考比較。解法：改用 `List<Integer>`，或自行覆寫 `equals` / `hashCode`（較不建議）。

### (3) 不能當 JPA Entity

JPA Entity 需要：

- 無參數建構子。
- 非 final 的類別與欄位。
- 可變的 setter 或 field access。
- proxy 機制。

record 全部不符合。record 適合當 **DTO / Projection**；Hibernate 6 也支援用 record 接查詢結果。

### (4) 與 JSON 框架

- Jackson 2.12+ 原生支援 record（透過建構子）。
- 若參數名稱沒有保留，可能需要 `@JsonProperty` 或編譯時加 `-parameters`。
- Gson 對 record 的支援較晚，使用前先確認版本。

### (5) `toString()` 不是 API 契約

`Point[x=3, y=4]` 適合除錯與 log，但**不要拿來解析**。需要穩定格式就自己寫方法。

### (6) 不要為 record 硬加可變性

```java
// ❌ 想辦法改欄位，破壞了 record 的價值
record Counter(int value) {
    void increment() { /* 做不到，除非用可變容器 */ }
}
```

需要可變狀態就用一般類別，或回傳新物件：

```java
record Counter(int value) {
    Counter increment() { return new Counter(value + 1); }
}
```

## 2.12 常見錯誤（Common Pitfalls）

### ❌ 直接暴露可變集合

```java
record Order(List<Item> items) { }        // ❌ 外部可改 items
```

```java
record Order(List<Item> items) {          // ✅ 防禦性複製
    Order { items = List.copyOf(items); }
}
```

### ❌ 以為 record 會深拷貝

```java
record Wrapper(List<String> data) { }     // 只複製參考
```

### ❌ 在 record 加 instance field

```java
record Point(int x, int y) {
    private int sum;   // ❌ 編譯錯誤：record 不能有 instance field
}
```

```java
record Point(int x, int y) {
    int sum() { return x + y; }   // ✅ 用方法計算
}
```

### ❌ 用 record 當可變 Entity

```java
@Entity
record Member(Long id, String name) { }   // ❌ JPA 不支援
```

### ⚠️ 覆寫存取器改變回傳值（可編譯，但容易誤解）

```java
record Name(String value) {
    // 合法，但 equals / hashCode / toString 仍使用原始欄位
    @Override
    public String value() { return value.trim(); }
}
```

自動產生的 `equals` / `hashCode` / `toString` 直接讀欄位，不會呼叫你覆寫的存取器。因此 `new Name(" A ").equals(new Name("A"))` 仍是 `false`，即使兩個 `value()` 都回傳 `"A"`。除非有明確理由，不要這樣做。

### ❌ 假設 `toString()` 格式穩定

```java
String s = point.toString();
String x = s.split("x=")[1];   // ❌ 格式不是契約
```

## 2.13 小結

- record 用一行完成不可變資料類別，自動產生建構子、存取器、`equals`、`hashCode`、`toString`。
- 用**緊湊建構子**做驗證與正規化。
- 可變元件（List、Map、陣列）要做**防禦性複製**。
- 不可變是淺層的；陣列的 `equals` 是參考比較。
- 不適合 JPA Entity；適合 DTO、Value Object、查詢結果。
- Java 21 的 record pattern 可以直接解構，搭配 `sealed` 非常好用。

**現在試試看**：把 `RecordBasics` 的 `User` 加上緊湊建構子，要求 `name` 不可空白、`age` 介於 0–150。

---

# Part 3 — 整合實戰：訂單狀態機

## 3.1 需求與設計

做一個迷你訂單系統：

- 訂單有多個商品明細。
- 訂單狀態只能依規則轉移：`PENDING → PAID → SHIPPED → DONE`，中途可 `CANCELLED`。
- 已出貨不能取消。
- 訂單建立後不可被外部修改。

| 型別 | 角色 | 為什麼 |
|------|------|--------|
| `OrderStatus`（enum） | 狀態與轉移規則 | 狀態固定、有限，適合窮舉 |
| `OrderItem`（record） | 商品明細 | 不可變資料 |
| `Order`（record） | 整張訂單 | 狀態改變時回傳新物件 |

## 3.2 完整程式

```java
import java.util.List;

public class RecordEnumDemo {

    enum OrderStatus {
        PENDING("待付款"),
        PAID("已付款"),
        SHIPPED("已出貨"),
        DONE("已完成"),
        CANCELLED("已取消");

        private final String label;

        OrderStatus(String label) {
            this.label = label;
        }

        String label() {
            return label;
        }

        boolean canTransitionTo(OrderStatus next) {
            return switch (this) {
                case PENDING -> next == PAID || next == CANCELLED;
                case PAID -> next == SHIPPED || next == CANCELLED;
                case SHIPPED -> next == DONE;
                case DONE, CANCELLED -> false;
            };
        }
    }

    record OrderItem(String sku, String name, int price, int quantity) {
        OrderItem {
            if (sku == null || sku.isBlank()) {
                throw new IllegalArgumentException("sku 不可空白");
            }
            if (price < 0) {
                throw new IllegalArgumentException("價格不可為負: " + price);
            }
            if (quantity <= 0) {
                throw new IllegalArgumentException("數量必須 > 0: " + quantity);
            }
        }

        int subtotal() {
            return price * quantity;
        }
    }

    record Order(String id, OrderStatus status, List<OrderItem> items) {
        Order {
            if (id == null || id.isBlank()) {
                throw new IllegalArgumentException("id 不可空白");
            }
            if (items == null || items.isEmpty()) {
                throw new IllegalArgumentException("訂單至少一項商品");
            }
            items = List.copyOf(items);   // 防禦性複製
        }

        int total() {
            int sum = 0;
            for (OrderItem item : items) {
                sum += item.subtotal();
            }
            return sum;
        }

        Order pay()     { return transition(OrderStatus.PAID); }
        Order ship()    { return transition(OrderStatus.SHIPPED); }
        Order cancel()  { return transition(OrderStatus.CANCELLED); }

        private Order transition(OrderStatus next) {
            if (!status.canTransitionTo(next)) {
                throw new IllegalStateException(
                        "訂單 " + id + " 無法從「" + status.label()
                                + "」轉為「" + next.label() + "」");
            }
            return new Order(id, next, items);   // 回傳新物件
        }
    }

    public static void main(String[] args) {
        Order order = new Order("ORD-001", OrderStatus.PENDING, List.of(
                new OrderItem("A-01", "Java 程式設計", 680, 1),
                new OrderItem("B-02", "機械鍵盤", 1290, 2)));

        System.out.println(order);
        System.out.println("總金額   = " + order.total() + " 元");

        Order paid = order.pay();
        System.out.println("付款後   = " + paid.status().label());

        Order shipped = paid.ship();
        System.out.println("出貨後   = " + shipped.status().label());
        System.out.println("原訂單   = " + order.status().label()
                + "（record 不可變，舊物件不受影響）");

        try {
            shipped.cancel();
        } catch (IllegalStateException e) {
            System.out.println("取消失敗 = " + e.getMessage());
        }

        try {
            new Order("ORD-002", OrderStatus.DONE, List.of());
        } catch (IllegalArgumentException e) {
            System.out.println("建立失敗 = " + e.getMessage());
        }

        try {
            new OrderItem("C-03", "滑鼠", -100, 1);
        } catch (IllegalArgumentException e) {
            System.out.println("建立失敗 = " + e.getMessage());
        }
    }
}
```

## 3.3 執行結果

```text
Order[id=ORD-001, status=PENDING, items=[OrderItem[sku=A-01, name=Java 程式設計, price=680, quantity=1], OrderItem[sku=B-02, name=機械鍵盤, price=1290, quantity=2]]]
總金額   = 3260 元
付款後   = 已付款
出貨後   = 已出貨
原訂單   = 待付款（record 不可變，舊物件不受影響）
取消失敗 = 訂單 ORD-001 無法從「已出貨」轉為「已取消」
建立失敗 = 訂單至少一項商品
建立失敗 = 價格不可為負: -100
```

> 完整範例：`examples/record_enum/RecordEnumDemo.java`

## 3.4 為什麼這樣設計？

### (1) 狀態規則放在 enum，而不是散落在 if/else

`canTransitionTo` 是狀態機的**唯一真相來源**。新增流程時只改一處，所有呼叫端自動受惠。

### (2) 用 `switch` 窮舉，新增狀態會編譯失敗

如果未來新增 `RETURNING`，`canTransitionTo` 的 `switch` 會立刻編譯錯誤，逼迫你補上規則，不會默默漏掉。

### (3) record 讓「狀態改變」變成「換一個新物件」

```java
Order paid = order.pay();
```

原 `order` 仍是 `PENDING`，`paid` 是 `PAID`。這在並行、除錯、事件記錄上都比「原地改狀態」安全。

### (4) 驗證集中在建構子

`OrderItem` 與 `Order` 的緊湊建構子確保：**不合法的物件根本建立不出來**。後續程式就不需要到處檢查 `price >= 0`。

## 3.5 傳統寫法 vs Record + Enum

| 項目 | 傳統 Java | Record + Enum |
|------|-----------|---------------|
| 狀態 | `int` / `String` 常數 | `enum`，型別安全 |
| 狀態規則 | 散落在多個 `if` | enum 方法集中管理 |
| 資料類別 | 手寫 getter / equals / hashCode / toString | record 一行 |
| 不變性 | 靠自律（仍可 set） | 編譯器保證欄位 final |
| 非法物件 | 可能建立後才發現 | 建構子直接擋下 |
| 新增狀態 | 可能漏改 | 編譯器窮舉檢查 |

---

# Part 4 — 比較與選用指南

## 4.1 `enum` vs `record` vs `class`

| 比較項目 | `enum` | `record` | `class` |
|----------|--------|----------|---------|
| 本質 | 固定常數集合 | 不可變資料載體 | 萬用 |
| 實例數量 | 固定（每個常數一個） | 不限 | 不限 |
| 可變性 | 常數本身不可新增；欄位建議 final | 欄位 final（淺層不可變） | 自由 |
| 繼承 | 不可 extends 類別，可 implements | 不可 extends，隱含 final | 可繼承 |
| 自動產生 | `values()`、`valueOf()` | 建構子、存取器、equals、hashCode、toString | 無 |
| 適合 | 狀態、選項、策略 | DTO、Value Object、多回傳值 | Entity、服務、需要可變的物件 |

## 4.2 選用流程

1. 這是「一組固定選項」嗎？→ 用 **enum**。
2. 這是「幾個值的組合，而且建立後不該改」嗎？→ 用 **record**。
3. 需要 JPA Entity、繼承、setter、逐步建構嗎？→ 用 **class**。
4. 需要「有限的資料形狀」並搭配解構？→ **sealed interface + record**。
5. 狀態 + 資料？→ **enum 管狀態，record 管資料**（Part 3）。

---

# Part 5 — 練習題（含解答）

## 練習 1（Easy）：季節 enum

建立 `Season` enum，包含：

- 常數：`SPRING`、`SUMMER`、`AUTUMN`、`WINTER`
- 欄位：`label`（中文名稱）、`avgTemp`（均溫）
- 方法：`isHot()`，均溫 ≥ 28 回傳 `true`
- 靜態方法：`fromLabel(String)`，依中文名稱找回 enum，找不到丟 `IllegalArgumentException`

印出所有季節與是否炎熱。

<details>
<summary>參考解答</summary>

```java
public class Exercise1 {
    enum Season {
        SPRING("春天", 15),
        SUMMER("夏天", 30),
        AUTUMN("秋天", 22),
        WINTER("冬天", 8);

        private final String label;
        private final int avgTemp;

        Season(String label, int avgTemp) {
            this.label = label;
            this.avgTemp = avgTemp;
        }

        String label()   { return label; }
        int avgTemp()    { return avgTemp; }
        boolean isHot()  { return avgTemp >= 28; }

        static Season fromLabel(String label) {
            for (Season s : values()) {
                if (s.label.equals(label)) return s;
            }
            throw new IllegalArgumentException("未知季節: " + label);
        }
    }

    public static void main(String[] args) {
        for (Season s : Season.values()) {
            System.out.printf("%s(%s) 均溫 %d°C, 炎熱=%s%n",
                    s, s.label(), s.avgTemp(), s.isHot());
        }
        System.out.println(Season.fromLabel("秋天"));
    }
}
```

**預期輸出**

```text
SPRING(春天) 均溫 15°C, 炎熱=false
SUMMER(夏天) 均溫 30°C, 炎熱=true
AUTUMN(秋天) 均溫 22°C, 炎熱=false
WINTER(冬天) 均溫 8°C, 炎熱=false
AUTUMN
```

</details>

## 練習 2（Easy）：Money record

建立 `Money(String currency, long amount)`：

- `currency` 必須是 3 個大寫字母。
- `amount` 不可為負。
- 提供 `plus(Money other)`，幣別不同時丟 `IllegalArgumentException`。
- 提供靜態工廠 `twd(long amount)`。

<details>
<summary>參考解答</summary>

```java
public class Exercise2 {

    record Money(String currency, long amount) {
        Money {
            if (currency == null || !currency.matches("[A-Z]{3}")) {
                throw new IllegalArgumentException("幣別需為 3 個大寫字母: " + currency);
            }
            if (amount < 0) {
                throw new IllegalArgumentException("金額不可為負: " + amount);
            }
        }

        static Money twd(long amount) {
            return new Money("TWD", amount);
        }

        Money plus(Money other) {
            if (!currency.equals(other.currency)) {
                throw new IllegalArgumentException("幣別不同: " + currency + " vs " + other.currency);
            }
            return new Money(currency, amount + other.amount);
        }
    }

    public static void main(String[] args) {
        Money a = Money.twd(1000);
        Money b = Money.twd(250);
        System.out.println(a);
        System.out.println(a.plus(b));

        try {
            a.plus(new Money("USD", 10));
        } catch (IllegalArgumentException e) {
            System.out.println("錯誤: " + e.getMessage());
        }

        try {
            new Money("tw", 10);
        } catch (IllegalArgumentException e) {
            System.out.println("錯誤: " + e.getMessage());
        }
    }
}
```

**預期輸出**

```text
Money[currency=TWD, amount=1000]
Money[currency=TWD, amount=1250]
錯誤: 幣別不同: TWD vs USD
錯誤: 幣別需為 3 個大寫字母: tw
```

</details>

## 練習 3（Medium）：成績等第（enum + record）

- `Grade` enum：`A(90)`、`B(80)`、`C(60)`、`F(0)`，每個常數有最低分與中文標籤。
- `Grade.of(int score)`：分數需在 0–100，回傳對應等第。
- `Student(String name, int score)` record：建構子驗證姓名與分數，`grade()` 回傳 `Grade`。

<details>
<summary>參考解答</summary>

```java
import java.util.List;

public class Exercise3 {

    enum Grade {
        A("優", 90), B("良", 80), C("及格", 60), F("不及格", 0);

        private final String label;
        private final int minScore;

        Grade(String label, int minScore) {
            this.label = label;
            this.minScore = minScore;
        }

        String label() { return label; }

        static Grade of(int score) {
            if (score < 0 || score > 100) {
                throw new IllegalArgumentException("分數需在 0~100: " + score);
            }
            for (Grade g : values()) {
                if (score >= g.minScore) return g;
            }
            return F;
        }
    }

    record Student(String name, int score) {
        Student {
            if (name == null || name.isBlank()) {
                throw new IllegalArgumentException("姓名不可空白");
            }
            Grade.of(score);   // 借用驗證，不合法會拋例外
        }

        Grade grade() { return Grade.of(score); }
    }

    public static void main(String[] args) {
        List<Student> students = List.of(
                new Student("Alice", 95),
                new Student("Bob", 82),
                new Student("Cara", 61),
                new Student("Dan", 40));

        for (Student s : students) {
            System.out.printf("%-5s %3d 分 → %s(%s)%n",
                    s.name(), s.score(), s.grade(), s.grade().label());
        }

        try {
            new Student("Eve", 101);
        } catch (IllegalArgumentException e) {
            System.out.println("錯誤: " + e.getMessage());
        }
    }
}
```

**預期輸出**

```text
Alice  95 分 → A(優)
Bob    82 分 → B(良)
Cara   61 分 → C(及格)
Dan    40 分 → F(不及格)
錯誤: 分數需在 0~100: 101
```

</details>

## 練習 4（Medium）：`EnumSet` 排班

建立 `Weekday` enum（一到日），提供：

- `workdays()`：回傳一到五的 `EnumSet`。
- `weekend()`：回傳六日的 `EnumSet`。
- `isWorkday(Weekday)`。

<details>
<summary>參考解答</summary>

```java
import java.util.EnumSet;

public class Exercise4 {

    enum Weekday {
        MON, TUE, WED, THU, FRI, SAT, SUN;

        static EnumSet<Weekday> workdays() {
            return EnumSet.range(MON, FRI);
        }

        static EnumSet<Weekday> weekend() {
            return EnumSet.complementOf(workdays());
        }

        static boolean isWorkday(Weekday day) {
            return workdays().contains(day);
        }
    }

    public static void main(String[] args) {
        System.out.println("上班日 = " + Weekday.workdays());
        System.out.println("週末   = " + Weekday.weekend());
        System.out.println("WED 上班? " + Weekday.isWorkday(Weekday.WED));
        System.out.println("SUN 上班? " + Weekday.isWorkday(Weekday.SUN));
    }
}
```

**預期輸出**

```text
上班日 = [MON, TUE, WED, THU, FRI]
週末   = [SAT, SUN]
WED 上班? true
SUN 上班? false
```

</details>

## 練習 5（Challenge）：擴充訂單狀態機

在 `RecordEnumDemo` 新增 `RETURNING("退貨中")`：

- 允許 `DONE → RETURNING`、`RETURNING → CANCELLED`。
- 其他狀態不可進入 `RETURNING`。
- 新增 `Order.returnItem()` 方法。
- 觀察你的 `switch` 是否在編譯期就提醒你要補規則。

<details>
<summary>提示與部分解答</summary>

先在 enum 常數中加入（注意常數之間用逗號）：

```java
RETURNING("退貨中"),
```

修改 `canTransitionTo` 的 `switch`：

```java
boolean canTransitionTo(OrderStatus next) {
    return switch (this) {
        case PENDING   -> next == PAID || next == CANCELLED;
        case PAID      -> next == SHIPPED || next == CANCELLED;
        case SHIPPED   -> next == DONE;
        case DONE      -> next == RETURNING;
        case RETURNING -> next == CANCELLED;
        case CANCELLED -> false;
    };
}
```

新增方法：

```java
Order returnItem() {
    return transition(OrderStatus.RETURNING);
}
```

**你會發現**：只要在 enum 新增常數，所有窮舉的 `switch` 都會編譯失敗，直到你補上規則。這正是 enum + switch 的最大價值。

</details>

---

# Part 6 — 自我測驗

先作答，再看最後的答案。

1. enum 常數應該用 `==` 還是 `equals()` 比較？為什麼？
2. 為什麼不建議把 `ordinal()` 存進資料庫？
3. `values()` 回傳的陣列可以直接修改嗎？會影響 enum 嗎？
4. enum 可以有 `public` 建構子嗎？
5. enum 可以 `extends` 其他類別嗎？可以 `implements` 介面嗎？
6. record 編譯器會自動產生哪些成員？
7. record 可以宣告一般的 instance field 嗎？可以宣告 static field 嗎？
8. record 的「不可變」是深拷貝還是淺拷貝？舉一個會出問題的例子。
9. record 可以繼承類別，或被其他類別繼承嗎？
10. record 反序列化時會呼叫建構子嗎？這有什麼好處？
11. 緊湊建構子（compact constructor）的參數列怎麼寫？
12. record pattern 需要哪個 Java 版本？

<details>
<summary>答案與解析</summary>

1. **`==`**。enum 常數是單例，`==` 就足夠且更清楚；`equals()` 預設也是 `==`。
2. 因為 `ordinal()` 是宣告順序，一旦調整常數順序或插入新常數，舊資料就會對應錯誤。應存 `name()` 或自訂穩定 `code`。
3. 可以修改，**不會**影響 enum。`values()` 每次回傳新的陣列副本。
4. **不行**。enum 建構子隱含 `private`。
5. **不可 `extends` 類別**（已繼承 `java.lang.Enum`）；**可以 `implements` 多個介面**。
6. private final 欄位、正規建構子、存取器、`equals()`、`hashCode()`、`toString()`。
7. **不可**宣告 instance field；**可以**宣告 static field 與 static 方法。
8. **淺拷貝**。例如 `record Team(List<String> members)`，外部仍可修改同一個 List；解法是 `List.copyOf`。
9. **都不行**。record 隱含 `final`，且已繼承 `java.lang.Record`。
10. **會**。record 反序列化會呼叫正規建構子，因此驗證邏輯會執行（一般 `Serializable` 類別不會）。
11. 不寫參數列，只寫類別名稱與大括號：`Range { ... }`。
12. **Java 21**（Java 16 有 record，但 record pattern 是 21 正式）。

</details>

---

# Part 7 — 速查表

## 7.1 Enum

```java
// 基本
enum Status { PENDING, PAID, DONE }

// 帶欄位
enum Status {
    PENDING("待付款");
    private final String label;
    Status(String label) { this.label = label; }
    String label() { return label; }
}

// 每個常數不同行為
enum Op {
    PLUS { int apply(int a, int b) { return a + b; } };
    abstract int apply(int a, int b);
}

// 常用
Status.values();
Status.valueOf("PAID");
status.name();
status.ordinal();
status.compareTo(Status.PAID);

// 集合
EnumSet.of(Status.PAID, Status.DONE);
EnumSet.allOf(Status.class);
EnumSet.complementOf(set);
EnumSet.range(Status.PENDING, Status.PAID);

EnumMap<Status, Integer> map = new EnumMap<>(Status.class);
```

## 7.2 Record

```java
// 基本
record Point(int x, int y) { }

// 驗證
record Range(int min, int max) {
    Range {
        if (min > max) throw new IllegalArgumentException("min > max");
    }
}

// 額外建構子
record Point(int x, int y) {
    Point() { this(0, 0); }
}

// 靜態工廠 + 方法
record Range(int min, int max) {
    static Range of(int a, int b) { return new Range(Math.min(a, b), Math.max(a, b)); }
    int length() { return max - min; }
}

// 泛型
record Pair<A, B>(A first, B second) { }

// 防禦性複製
record Team(List<String> members) {
    Team { members = List.copyOf(members); }
}

// 解構
if (obj instanceof Point(int x, int y)) {
    System.out.println(x + ", " + y);
}
```

## 7.3 編譯與執行

```powershell
javac -encoding UTF-8 *.java
java EnumBasics
java EnumAdvanced
java RecordBasics
java RecordAdvanced
java RecordPatternDemo
java RecordSerializationDemo
java RecordEnumDemo
```

---

# Part 8 — 延伸學習

## 8.1 官方文件

- Java Language Specification — Enum：<https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.9>
- Java Language Specification — Record：<https://docs.oracle.com/javase/specs/jls/se21/html/jls-8.html#jls-8.10>
- `java.lang.Enum` API：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Enum.html>
- `java.lang.Record` API：<https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Record.html>
- JEP 395（Records）：<https://openjdk.org/jeps/395>
- JEP 440（Record Patterns）：<https://openjdk.org/jeps/440>
- JEP 441（Pattern Matching for switch）：<https://openjdk.org/jeps/441>

## 8.2 推薦閱讀

- 《Effective Java》Item 34：Use enums instead of int constants
- 《Effective Java》Item 35：Use instance fields instead of ordinals
- 《Effective Java》Item 36：Use `EnumSet` instead of bit fields
- 《Effective Java》Item 37：Use `EnumMap` instead of ordinal indexing
- 《Effective Java》Item 39：Prefer annotations to naming patterns（延伸）
- 現代 Java 的 `sealed` + record + pattern matching 組合

## 8.3 下一步

- 把 Part 3 的訂單模型改成 **Spring Boot REST API 的 DTO**，觀察 Jackson 如何序列化 record。
- 用 **JPA projection** 把查詢結果接成 record。
- 用 `sealed interface` 建立「成功 / 失敗」的結果型別：

```java
sealed interface Result<T> permits Ok, Err { }
record Ok<T>(T value) implements Result<T> { }
record Err<T>(String message) implements Result<T> { }
```

- 在 Android 中，用 record 當 API 回應模型、用 enum 當 UI 狀態（`Loading` / `Success` / `Error`）。

---

## 附錄：檔案清單

| 檔案 | 說明 |
|------|------|
| `examples/record_enum/EnumBasics.java` | enum 基礎 |
| `examples/record_enum/EnumAdvanced.java` | enum 進階（欄位、策略、介面、集合、狀態機） |
| `examples/record_enum/RecordBasics.java` | record 基礎 |
| `examples/record_enum/RecordAdvanced.java` | record 進階（驗證、泛型、局部、pattern） |
| `examples/record_enum/RecordPatternDemo.java` | 巢狀 record pattern + `when` |
| `examples/record_enum/RecordSerializationDemo.java` | record 序列化行為 |
| `examples/record_enum/RecordEnumDemo.java` | 整合實戰 |
| `examples/record_enum/README.md` | 編譯與執行說明 |

> 學習建議：先照著 Part 1、Part 2 的範例打一遍，再自己完成 Part 5 的練習，最後挑戰把 Part 3 擴充成有退貨流程的版本。
