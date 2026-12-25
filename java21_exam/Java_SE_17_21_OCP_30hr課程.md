# Java SE 17 / 21 OCP 30 小時課程（程式導向）

本課程依據 `java_se_17_21_ocp.html` 的 OCP 模擬分析主題（A-1 ~ A-15，共 15 個核心模組 + Trap 考點）規劃，總時數 **30 小時**（每模組 2 小時）。每個章節以**程式實作**為主體，搭配觀念說明、常見陷阱與練習題。

## 使用方式

- 每章節建議 2 小時：`觀念 30 分鐘 + 程式實作 60 分鐘 + 練習/檢核 30 分鐘`。
- 每個範例請「自己打一次」再執行，不要只看。
- 先預測輸出，再執行對答案；答錯時回頭標記對應 Trap。
- 建議環境：JDK 17 或 JDK 21（A-10 Sequenced Collection、A-12 Virtual Thread 需 JDK 21）。

## 30 小時總表

| 章節 | 時數 | 主題 | 對應模組 |
|---|---:|---|---|
| Ch1 | 2h | 區域變數型別推斷 (var) | A-1 |
| Ch2 | 2h | 方法多載解析優先順序 | A-2 |
| Ch3 | 2h | 類別載入與物件初始化順序 | A-3 |
| Ch4 | 2h | 介面方法修飾子與存取規則 | A-4 |
| Ch5 | 2h | String 不可變性與文字區塊 (Text Blocks) | A-5 |
| Ch6 | 2h | Record 不可變資料載體與精簡建構子 | A-6 |
| Ch7 | 2h | Enum 單例特性與 valueOf 規則 | A-7 |
| Ch8 | 2h | Pattern Matching、Flow Scoping 與 Sealed | A-8 |
| Ch9 | 2h | 例外處理、Suppressed 與方法覆寫限制 | A-9 |
| Ch10 | 2h | 集合框架視圖、不可變集合與 SequencedSet | A-10 |
| Ch11 | 2h | Stream API 管線操作與並行歸約 | A-11 |
| Ch12 | 2h | 並行鎖機制、中斷與 Java 21 虛擬執行緒 | A-12 |
| Ch13 | 2h | I/O 串流緩衝寫入與反序列化生命週期 | A-13 |
| Ch14 | 2h | 日期時間 API、格式化大小寫與夏令時間 | A-14 |
| Ch15 | 2h | Java 模組系統 (JPMS) 宣告語法 | A-15 |

---

## Chapter 1（2 小時）區域變數型別推斷 (var)

**對應 OCP 模組：** A-1  
**HTML 重點描述：** var 僅限區域變數與 lambda 參數，必須於宣告時初始化且不可為 null；菱形運算子 <> 無目標型別時推斷為 Object。

### 學習目標
- 理解 `var` 只能用於區域變數與 lambda 參數（特定情境）
- 掌握 `var` 必須宣告時初始化、不可為 null 推斷限制
- 理解菱形運算子 `<>` 在無目標型別時的推斷陷阱

### 觀念重點
- 本章聚焦：區域變數型別推斷 (var)。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 7 var 三大禁區（欄位、null、重新賦值異型別）**：var 不可作類別欄位、不可賦值 null、且推斷後型別不可變更。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `VarBasic.java`，用 `var` 宣告 int/String/List，觀察編譯器推斷型別。
- 步驟 2：嘗試 `var x;`、`var y = null;`、成員變數 `var a=1;`，記錄哪些會編譯失敗。
- 步驟 3：練習 `var` 搭配 for 迴圈與 lambda 參數（`(var x, var y) -> ...`）。
- 步驟 4：測試 `new ArrayList<>()` 有目標型別與無目標型別的差異。
- 步驟 5：整理「可以用 var / 不可用 var」清單。

### 範例程式（主體）
```java
public class VarBasic {
    public static void main(String[] args) {
        var message = "Hello OCP";      // 推斷為 String
        var count = 10;                 // 推斷為 int
        var list = new java.util.ArrayList<String>();
        list.add("Java");
        list.add("SE");

        System.out.println(message);
        System.out.println(count + 5);
        System.out.println(list);

        // var in for loop
        for (var item : list) {
            System.out.println(item.toUpperCase());
        }

        // lambda parameter with var (Java 11+)
        java.util.function.BiFunction<Integer, Integer, Integer> add = (var a, var b) -> a + b;
        System.out.println("sum=" + add.apply(3, 4));

        // Diamond operator
        var objList = new java.util.ArrayList<>(); // 推斷為 ArrayList<Object>
        objList.add("text");
        objList.add(123); // 可放入，因為是 Object
        System.out.println(objList);
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 將 5 個明確型別宣告改寫成 `var`，再說明哪些不適合改。
2. 寫出 3 個 `var` 編譯錯誤案例並附原因。
3. 比較 `ArrayList<String> list = new ArrayList<>()` 與 `var list = new ArrayList<>()` 推斷結果。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 2（2 小時）方法多載解析優先順序

**對應 OCP 模組：** A-2  
**HTML 重點描述：** 優先序：1. 精確/基本型別寬廣化 (Widening) → 2. 自動裝箱 (Boxing) → 3. 可變參數 (Varargs)。浮點數面值預設為 double。

### 學習目標
- 掌握方法多載解析順序：精確匹配 > widening > boxing > varargs
- 理解整數字面值預設 int、浮點字面值預設 double
- 熟悉常見數值/位元運算陷阱（Math.round、~、||）

### 觀念重點
- 本章聚焦：方法多載解析優先順序。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 2 進位制字串轉換 Integer.valueOf(s, radix)**：指定基數 16 時可正確解析 \
- **Trap 3 位元反轉運算子 (~) 計算公式**：二補數反轉公式 ~n = -n - 1，例如 ~10 等於 -11。
- **Trap 4 短路運算子 (||) 與求值順序**：即便右側包含高優先權運算子（如 &），|| 左側為 true 時右側整體短路不執行。
- **Trap 5 Math.round 回傳型別陷阱**：Math.round(float) 回傳 int，Math.round(double) 回傳 long。
- **Trap 6 浮點數預設型別為 double**：小數面值 3.5 為 double，不會自動窄化匹配 float 參數方法。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `OverloadDemo.java`，設計 `f(int)`, `f(long)`, `f(Integer)`, `f(int...)` 觀察呼叫解析。
- 步驟 2：測試 `byte/short/char` 傳入多載方法時的 widening 行為。
- 步驟 3：測試 `Math.round(-2.5)`、`Math.round(2.5)`。
- 步驟 4：測試位元補數 `~5` 與短路運算 `||` 的副作用。
- 步驟 5：測試 `Integer.valueOf("101", 2)` 等 radix 轉換。

### 範例程式（主體）
```java
public class OverloadDemo {
    static void f(long x) { System.out.println("long: " + x); }
    static void f(Integer x) { System.out.println("Integer: " + x); }
    static void f(int... x) { System.out.println("varargs: " + java.util.Arrays.toString(x)); }

    public static void main(String[] args) {
        int a = 10;
        f(a); // int -> long (widening) 優先於 boxing/varargs

        byte b = 5;
        f(b); // byte -> long

        System.out.println(Math.round(2.5));   // 3
        System.out.println(Math.round(-2.5));  // -2

        int x = 5;  // 000...0101
        System.out.println(~x); // -6, 公式: ~n = -(n+1)

        int i = 0;
        boolean r = true || (++i > 0); // 短路，++i 不執行
        System.out.println("r=" + r + ", i=" + i);

        System.out.println(Integer.valueOf("101", 2));  // 5
        System.out.println(Integer.valueOf("FF", 16));   // 255
        System.out.println(Boolean.valueOf("true"));     // true
        System.out.println(Boolean.valueOf("YES"));      // false (不是 "true" 就是 false)
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 自己設計 4 個多載方法，寫出 6 個呼叫並預測輸出。
2. 解釋 `~n = -(n+1)`，計算 `~0`, `~-1`, `~7`。
3. 寫程式驗證 `float f = 3.14;` 為何編譯錯誤，並給兩種修正。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 3（2 小時）類別載入與物件初始化順序

**對應 OCP 模組：** A-3  
**HTML 重點描述：** 父 static → 子 static → 父實例區塊/欄位 → 父建構子 → 子實例區塊/欄位 → 子建構子。父建構子呼叫覆寫方法時子欄位尚未初始化。

### 學習目標
- 掌握物件初始化順序：static 區塊/欄位 -> instance 區塊/欄位 -> constructor
- 理解父子類別初始化順序
- 辨識空白 final 必須在建構子完成前指派

### 觀念重點
- 本章聚焦：類別載入與物件初始化順序。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 10 實例區塊與建構子執行先後**：實例初始化區塊永遠在建構子本體之前執行。
- **Trap 11 空白 final 欄位透過建構子委派初始化**：無參數建構子透過 this(...) 呼叫有初始化 final 欄位的建構子是合法的。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `InitOrderDemo.java`，在父子類別都放 static block、instance block、constructor 並觀察輸出順序。
- 步驟 2：加入 static/instance 欄位初始化，確認執行時機。
- 步驟 3：測試空白 final 欄位在建構子指派與未指派的差異。
- 步驟 4：練習 `this(...)` 與 `super(...)` 建構子鏈。
- 步驟 5：畫出初始化流程圖。

### 範例程式（主體）
```java
class Parent {
    static { System.out.println("1. Parent static block"); }
    { System.out.println("3. Parent instance block"); }
    Parent() { System.out.println("4. Parent constructor"); }
}
class Child extends Parent {
    static { System.out.println("2. Child static block"); }
    { System.out.println("5. Child instance block"); }
    Child() { System.out.println("6. Child constructor"); }
}

class BlankFinal {
    final int id;
    BlankFinal(int id) {
        this.id = id; // 必須在建構子完成前指派
    }
}

public class InitOrderDemo {
    public static void main(String[] args) {
        System.out.println("=== first new Child() ===");
        new Child();
        System.out.println("=== second new Child() ===");
        new Child(); // static 只執行一次

        BlankFinal bf = new BlankFinal(100);
        System.out.println("id=" + bf.id);
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 在範例中加入 static 欄位初始化與 instance 欄位初始化，預測完整順序。
2. 建立 3 層繼承鏈，觀察建構子呼叫順序。
3. 設計一個空白 final 欄位類別，故意不在建構子指派並觀察編譯錯誤。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 4（2 小時）介面方法修飾子與存取規則

**對應 OCP 模組：** A-4  
**HTML 重點描述：** 介面 static 方法不被實作類別繼承，必須透過「介面名稱.方法()」呼叫；private 輔助方法可供 default 方法重用。

### 學習目標
- 理解 instance method 會 override、static method 會 hide
- 掌握 private 方法不可 override（只是同名新方法）
- 理解 override 的例外宣告規則（可更窄/不丟，但不可更寬）

### 觀念重點
- 本章聚焦：介面方法修飾子與存取規則。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 12 介面 static 方法不可透過實作物件呼叫**：介面 static 方法不屬於實作類別的成員，只能用介面名稱呼叫。
- **Trap 13 方法覆寫的例外宣告限制**：子類別覆寫方法只能拋出父類別受檢例外的子類別、不拋出、或拋出任意 RuntimeException。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `OverrideHideDemo.java`，比較 instance override 與 static hide。
- 步驟 2：用父類別參考指向子類別物件，分別呼叫 instance/static 方法觀察差異。
- 步驟 3：測試 private 方法「看似 override」的行為。
- 步驟 4：測試覆寫方法丟出更寬 checked exception 時的編譯錯誤。
- 步驟 5：整理 override 規則清單。

### 範例程式（主體）
```java
class Base {
    public String who() { return "Base.instance"; }
    public static String stat() { return "Base.static"; }
    private void secret() { System.out.println("Base.secret"); }
    public void callSecret() { secret(); }
}
class Sub extends Base {
    @Override
    public String who() { return "Sub.instance"; }
    public static String stat() { return "Sub.static"; } // hiding, not override
    private void secret() { System.out.println("Sub.secret"); } // not override
}

public class OverrideHideDemo {
    public static void main(String[] args) {
        Base b = new Sub();
        System.out.println(b.who());   // Sub.instance (dynamic dispatch)
        System.out.println(b.stat());  // Base.static  (reference type)
        b.callSecret();                // Base.secret (private not polymorphic)

        Sub s = new Sub();
        System.out.println(s.stat());  // Sub.static
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 新增一個介面方法並在子類別 override，確認 `@Override` 的作用。
2. 設計父類別方法 `throws IOException`，子類別分別嘗試 throws `Exception`/`FileNotFoundException`/不丟。
3. 用表格整理 override vs overload vs hiding。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 5（2 小時）String 不可變性與文字區塊 (Text Blocks)

**對應 OCP 模組：** A-5  
**HTML 重點描述：** String 方法皆回傳新實例；Text Block 開頭 \

### 學習目標
- 理解 String 不可變（immutable）
- 掌握常用 String API 回傳新物件的特性
- 理解 Text Block 的縮排與換行規則

### 觀念重點
- 本章聚焦：String 不可變性與文字區塊 (Text Blocks)。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 8 String 不可變性導致未指派呼叫無效**：呼叫 s.trim() 或 s.replace() 若未重新指派給變數，原字串完全不變。
- **Trap 9 Text Block 結尾引號位置影響換行符**：結尾 \

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `StringImmutableDemo.java`，示範 `concat/replace/toUpperCase` 後原字串不變。
- 步驟 2：比較 `==` 與 `equals()`，包含 String pool 與 `new String()`。
- 步驟 3：建立 Text Block，觀察結尾 `"""` 位置對縮排的影響。
- 步驟 4：測試 `\`（行尾接續）與 `\s` 等 text block/escape 行為。
- 步驟 5：練習用 StringBuilder 對照可變字串操作。

### 範例程式（主體）
```java
public class StringImmutableDemo {
    public static void main(String[] args) {
        String s = "Java";
        String s2 = s.concat(" SE");
        System.out.println(s);   // Java (原字串不變)
        System.out.println(s2);  // Java SE

        String a = "hello";
        String b = "hello";
        String c = new String("hello");
        System.out.println(a == b);      // true (pool)
        System.out.println(a == c);      // false
        System.out.println(a.equals(c)); // true

        String text = """
                line1
                line2
                """;
        System.out.println("---");
        System.out.print(text);
        System.out.println("---");
        System.out.println(text.length()); // 含換行

        String oneLine = """
                Hello \
                World""";
        System.out.println(oneLine); // Hello World
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 寫程式證明 String 每次 `+` 都會產生新結果（可比較 hashCode 或行為）。
2. 建立 3 個 Text Block，分別觀察結尾引號位置不同的輸出。
3. 將 5 個 String API 串成一個小練習：trim、substring、replace、contains、split。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 6（2 小時）Record 不可變資料載體與精簡建構子

**對應 OCP 模組：** A-6  
**HTML 重點描述：** Record 不可宣告額外實例欄位或實例初始化區塊，但可宣告 static 欄位；Compact Constructor 中直接修改參數而非 this.x。

### 學習目標
- 理解 record 的用途：不可變資料載體
- 掌握 record 自動產生的成員（constructor/accessor/equals/hashCode/toString）
- 掌握 compact constructor 驗證規則（不可對 component 做不當賦值）

### 觀念重點
- 本章聚焦：Record 不可變資料載體與精簡建構子。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 14 Record 禁止額外實例成員**：Record 不可定義額外實例欄位或實例初始化區塊（僅允許 static）。
- **Trap 15 Compact Constructor 禁止手動指派 this.field**：精簡建構子不可寫 this.x = ...，只能直接修改參數變數 x。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `RecordDemo.java`，定義 `record Person(String name, int age)`。
- 步驟 2：印出 toString、比較 equals/hashCode。
- 步驟 3：加入 compact constructor 驗證 age/name。
- 步驟 4：嘗試在 record 中宣告 instance field（應失敗）與 static field/method（可行）。
- 步驟 5：實作一個 record 實作介面的小例子。

### 範例程式（主體）
```java
record Person(String name, int age) {
    // compact constructor
    Person {
        if (name == null || name.isBlank()) {
            throw new IllegalArgumentException("name required");
        }
        if (age < 0) {
            throw new IllegalArgumentException("age must >= 0");
        }
        name = name.trim(); // 可正規化參數
    }
    public String label() {
        return name + " (" + age + ")";
    }
}

public class RecordDemo {
    public static void main(String[] args) {
        Person p1 = new Person("Amy", 20);
        Person p2 = new Person("Amy", 20);
        System.out.println(p1);
        System.out.println(p1.name());
        System.out.println(p1.equals(p2));
        System.out.println(p1.hashCode() == p2.hashCode());
        System.out.println(p1.label());

        try {
            new Person("", -1);
        } catch (IllegalArgumentException e) {
            System.out.println("Validation: " + e.getMessage());
        }
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 建立 `record Product(String name, int price)` 並驗證 price > 0。
2. 嘗試在 record 加入 instance field，觀察錯誤訊息。
3. 為 record 新增 static factory method `of(...)`。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 7（2 小時）Enum 單例特性與 valueOf 規則

**對應 OCP 模組：** A-7  
**HTML 重點描述：** Enum 建構子預設為 private，常數為 JVM 單例；Enum.valueOf() 嚴格比對宣告時的 name()，不受覆寫 toString() 影響。

### 學習目標
- 理解 enum 是特殊類別、常數是單例
- 掌握 enum 建構子、欄位、方法與 `valueOf/name/toString` 差異
- 理解 enum 建構子隱含 private

### 觀念重點
- 本章聚焦：Enum 單例特性與 valueOf 規則。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 16 Enum 建構子預設權限與可變狀態陷阱**：Enum 建構子預設為 private；常數為全域單例，若欄位非 final 則狀態會被全域共享修改。
- **Trap 17 Enum.valueOf 不認覆寫的 toString()**：valueOf() 僅比對宣告時的識別字名稱，傳入自訂 toString() 字串會拋出 IllegalArgumentException。
- **Trap 1 Boolean.valueOf(String) 解析陷阱**：僅有忽略大小寫的 \

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `EnumDemo.java`，定義帶欄位的 enum（如 Day/Level）。
- 步驟 2：印出 `name()`, `toString()`, `ordinal()`, `values()`。
- 步驟 3：覆寫 `toString()`，再比較 `valueOf()` 的行為（valueOf 看 name，不看 toString）。
- 步驟 4：在 enum 中加入抽象方法讓每個常數實作。
- 步驟 5：用 switch 搭配 enum。

### 範例程式（主體）
```java
enum Level {
    LOW(1), MEDIUM(2), HIGH(3);

    private final int code;
    Level(int code) { this.code = code; } // implicitly private
    public int getCode() { return code; }

    @Override
    public String toString() {
        return "Level-" + name();
    }
}

public class EnumDemo {
    public static void main(String[] args) {
        for (Level lv : Level.values()) {
            System.out.println(lv.name() + " / " + lv + " / code=" + lv.getCode() + " / ord=" + lv.ordinal());
        }

        Level m = Level.valueOf("MEDIUM"); // must match name
        System.out.println(m);

        try {
            Level.valueOf("Level-MEDIUM"); // toString() value -> fails
        } catch (IllegalArgumentException e) {
            System.out.println("valueOf uses name(), not toString()");
        }

        switch (m) {
            case LOW -> System.out.println("low");
            case MEDIUM -> System.out.println("medium");
            case HIGH -> System.out.println("high");
        }
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 建立 `Planet` enum 帶質量/半徑欄位，新增方法計算表面重力。
2. 覆寫 toString 後測試 `valueOf()` 與 `name()` 差異。
3. 寫一個 enum 搭配 switch 回傳中文說明。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 8（2 小時）Pattern Matching、Flow Scoping 與 Sealed

**對應 OCP 模組：** A-8  
**HTML 重點描述：** Flow Scoping 依據程式可達性決定模式變數作用域；switch 遇 null 預設拋出 NPE；sealed 完整覆蓋 permits 子類即達窮盡性。

### 學習目標
- 理解 pattern matching for instanceof / switch
- 掌握 flow scoping（pattern variable 何時可用）
- 理解 sealed class/interface 的 permits 規則與 switch 完整性

### 觀念重點
- 本章聚焦：Pattern Matching、Flow Scoping 與 Sealed。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 18 Pattern Matching Switch 預設不允許 null**：未明確寫出 case null 時，傳入 null 會直接拋出 NullPointerException 而非進入 default。
- **Trap 19 Switch 模式支配性 (Dominance) 編譯錯誤**：寬泛模式（如 case Object o）若置於特定子型別模式之前會導致編譯失敗。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `PatternDemo.java`，用傳統 instanceof + cast 與 pattern matching 對照。
- 步驟 2：示範 flow scoping：`if (!(obj instanceof String s)) return;` 後 s 可用。
- 步驟 3：建立 sealed interface + permits 子類別（record/class）。
- 步驟 4：用 switch pattern matching 處理 sealed 型別。
- 步驟 5：測試 null 在 switch pattern 的行為（需顯式處理）。

### 範例程式（主體）
```java
sealed interface Shape permits Circle, Rect {}
record Circle(double r) implements Shape {}
record Rect(double w, double h) implements Shape {}

public class PatternDemo {
    static double area(Shape s) {
        return switch (s) {
            case Circle c -> Math.PI * c.r() * c.r();
            case Rect r -> r.w() * r.h();
        }; // sealed + exhaustive, no default needed
    }

    static void printLen(Object obj) {
        if (!(obj instanceof String s)) {
            System.out.println("Not a string");
            return;
        }
        // flow scoping: s is in scope here
        System.out.println("len=" + s.length());
    }

    static String describe(Object obj) {
        return switch (obj) {
            case null -> "null value";
            case Integer i when i > 0 -> "positive int " + i;
            case Integer i -> "int " + i;
            case String s -> "string " + s;
            default -> "other";
        };
    }

    public static void main(String[] args) {
        System.out.println(area(new Circle(2)));
        System.out.println(area(new Rect(3, 4)));
        printLen("Hello");
        printLen(123);
        System.out.println(describe(null));
        System.out.println(describe(10));
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 新增 `Triangle` 到 sealed hierarchy，更新 switch。
2. 寫一個 switch pattern matching 處理 `Integer/Long/String/null`。
3. 示範 flow scoping 成立與不成立的兩個例子。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 9（2 小時）例外處理、Suppressed 與方法覆寫限制

**對應 OCP 模組：** A-9  
**HTML 重點描述：** Try-with-resources 中 try 例外為主例外，close() 例外為 suppressed；finally 的 return 會覆蓋 catch；覆寫不可拋出更寬受檢例外。

### 學習目標
- 理解 try-with-resources 關閉順序與 suppressed exceptions
- 掌握 override 方法的例外規則
- 理解 finally 與 return/exception 的互動

### 觀念重點
- 本章聚焦：例外處理、Suppressed 與方法覆寫限制。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `ExceptionAdvanceDemo.java`，使用 try-with-resources 建立兩個資源，觀察 close 順序（後開先關）。
- 步驟 2：讓 try 與 close 都丟例外，觀察 primary exception 與 suppressed。
- 步驟 3：示範 finally 覆蓋 return 的危險行為（理解後避免）。
- 步驟 4：示範 override 方法只能丟更窄 checked exception。
- 步驟 5：整理例外處理最佳實務。

### 範例程式（主體）
```java
class MyRes implements AutoCloseable {
    private final String name;
    private final boolean failOnClose;
    MyRes(String name, boolean failOnClose) {
        this.name = name; this.failOnClose = failOnClose;
        System.out.println("open " + name);
    }
    public void work() throws Exception {
        throw new Exception("work failed in " + name);
    }
    @Override public void close() throws Exception {
        System.out.println("close " + name);
        if (failOnClose) throw new Exception("close failed in " + name);
    }
}

public class ExceptionAdvanceDemo {
    public static void main(String[] args) {
        try (MyRes r1 = new MyRes("R1", true);
             MyRes r2 = new MyRes("R2", true)) {
            r2.work();
        } catch (Exception e) {
            System.out.println("Primary: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                System.out.println("Suppressed: " + s.getMessage());
            }
        }
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 修改範例讓只有 close 丟例外，觀察哪個是 primary。
2. 建立父子類別示範 override 例外縮小規則。
3. 寫一個 finally 不要 return 的修正版程式，說明原因。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 10（2 小時）集合框架視圖、不可變集合與 SequencedSet

**對應 OCP 模組：** A-10  
**HTML 重點描述：** Arrays.asList 為固定長度視圖；List.of 與 Stream.toList 為不可變；TreeSet 不支援 addFirst；LinkedHashSet.addFirst 會將既有元素移至首位。

### 學習目標
- 理解可變/不可變/固定大小集合的差異
- 掌握 `List.of`, `Arrays.asList`, `Collections.unmodifiableList`
- 認識 Sequenced Collection（Java 21）常用 API

### 觀念重點
- 本章聚焦：集合框架視圖、不可變集合與 SequencedSet。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `CollectionPitfallDemo.java` 比較 `Arrays.asList`、`List.of`、`new ArrayList<>()`。
- 步驟 2：測試 add/remove/set 在三種清單上的行為。
- 步驟 3：測試 `List.of(null)`、`Arrays.asList(null)` 差異。
- 步驟 4：使用 `SequencedCollection`/`LinkedHashSet` 的 `addFirst/addLast/getFirst/getLast/reversed()`（JDK 21）。
- 步驟 5：整理集合可變性矩陣表。

### 範例程式（主體）
```java
import java.util.*;

public class CollectionPitfallDemo {
    public static void main(String[] args) {
        List<Integer> fixed = Arrays.asList(1,2,3);      // fixed-size, mutable elements
        List<Integer> immutable = List.of(1,2,3);         // immutable
        List<Integer> mutable = new ArrayList<>(List.of(1,2,3));

        fixed.set(0, 99); // OK
        System.out.println(fixed);
        try { fixed.add(4); } catch (UnsupportedOperationException e) { System.out.println("Arrays.asList cannot add"); }
        try { immutable.set(0, 99); } catch (UnsupportedOperationException e) { System.out.println("List.of cannot set"); }

        mutable.add(4);
        mutable.remove(Integer.valueOf(2));
        System.out.println(mutable);

        // Sequenced (Java 21)
        LinkedHashSet<String> set = new LinkedHashSet<>(List.of("B","C"));
        set.addFirst("A");
        set.addLast("D");
        System.out.println(set);
        System.out.println(set.getFirst());
        System.out.println(set.getLast());
        System.out.println(set.reversed());
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 建立表格比較 5 種建立 List 的方式（可否 add/remove/set/null）。
2. 用 `LinkedHashSet` 實作最近使用項目清單（新項目放前面）。
3. 解釋為什麼 `List.of` 要設計成不可變。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 11（2 小時）Stream API 管線操作與並行歸約

**對應 OCP 模組：** A-11  
**HTML 重點描述：** 無限串流不可先 sorted()；dropWhile/takeWhile 僅作用於前綴；parallelStream.reduce 的 identity 必須是單位元素；counting() 回傳 Long。

### 學習目標
- 掌握 Stream pipeline 與 lazy 評估
- 熟悉 `filter/map/flatMap/sorted/distinct/limit/skip`
- 理解 `reduce`、`collect`、`Optional`、primitive stream

### 觀念重點
- 本章聚焦：Stream API 管線操作與並行歸約。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `StreamExamDemo.java`，做 filter+map+collect 練習。
- 步驟 2：用 `peek` 觀察 lazy（沒有 terminal op 不執行）。
- 步驟 3：練習 `reduce`（有 identity / 無 identity）。
- 步驟 4：練習 `flatMap` 攤平巢狀結構。
- 步驟 5：練習 `IntStream` 與 `average/sum/summaryStatistics`。

### 範例程式（主體）
```java
import java.util.*;
import java.util.stream.*;

public class StreamExamDemo {
    public static void main(String[] args) {
        List<String> words = List.of("apple","banana","avocado","berry","apricot");

        List<String> result = words.stream()
                .filter(w -> w.startsWith("a"))
                .map(String::toUpperCase)
                .sorted()
                .collect(Collectors.toList());
        System.out.println(result);

        // lazy demo
        Stream<String> s = words.stream().filter(w -> { System.out.println("filter " + w); return w.length()>5; });
        System.out.println("before terminal");
        s.count(); // now runs

        // reduce
        int sum = IntStream.rangeClosed(1, 5).reduce(0, Integer::sum);
        System.out.println("sum=" + sum);

        // flatMap
        List<List<Integer>> nested = List.of(List.of(1,2), List.of(3,4));
        List<Integer> flat = nested.stream().flatMap(List::stream).collect(Collectors.toList());
        System.out.println(flat);

        // Optional
        Optional<String> first = words.stream().filter(w -> w.startsWith("z")).findFirst();
        System.out.println(first.orElse("NONE"));
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 用 Stream 從字串清單中找出長度>5、去重、排序、收集。
2. 用 `reduce` 計算字串串接與數字乘積。
3. 用 `flatMap` 把 `List<String[]>` 攤平成單一字串清單。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 12（2 小時）並行鎖機制、中斷與 Java 21 虛擬執行緒

**對應 OCP 模組：** A-12  
**HTML 重點描述：** ReentrantLock 可重入；ReadWriteLock 不支援讀鎖升級寫鎖（會死結）；Virtual Thread 恆為 daemon，呼叫 setDaemon(false) 拋例外。

### 學習目標
- 理解並行基礎：ExecutorService、Lock、atomic
- 理解 parallel stream 的正確/錯誤使用
- 認識 Virtual Thread（Java 21）基本概念

### 觀念重點
- 本章聚焦：並行鎖機制、中斷與 Java 21 虛擬執行緒。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：用 `ExecutorService` + `Callable` 執行多個任務並收集結果。
- 步驟 2：示範 race condition，再用 `ReentrantLock` 或 `AtomicInteger` 修正。
- 步驟 3：示範 `parallelStream().reduce()` 的 identity 必須是恆等值。
- 步驟 4：用 `Thread.ofVirtual().start(...)`（JDK 21）建立虛擬執行緒示例。
- 步驟 5：整理「何時用執行緒池/鎖/atomic/virtual thread」。

### 範例程式（主體）
```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.locks.ReentrantLock;

public class ConcurrencyExamDemo {
    public static void main(String[] args) throws Exception {
        // ExecutorService + Callable
        ExecutorService es = Executors.newFixedThreadPool(2);
        Future<Integer> f = es.submit(() -> 21 * 2);
        System.out.println("Future=" + f.get());

        // Atomic
        AtomicInteger counter = new AtomicInteger();
        Runnable task = () -> { for (int i=0;i<1000;i++) counter.incrementAndGet(); };
        Thread t1 = new Thread(task), t2 = new Thread(task);
        t1.start(); t2.start(); t1.join(); t2.join();
        System.out.println("counter=" + counter.get());

        // ReentrantLock
        ReentrantLock lock = new ReentrantLock();
        int[] box = {0};
        Thread a = new Thread(() -> { for(int i=0;i<1000;i++){ lock.lock(); try{ box[0]++; } finally{ lock.unlock(); } } });
        Thread b = new Thread(() -> { for(int i=0;i<1000;i++){ lock.lock(); try{ box[0]++; } finally{ lock.unlock(); } } });
        a.start(); b.start(); a.join(); b.join();
        System.out.println("locked counter=" + box[0]);

        // Virtual thread (Java 21)
        Thread vt = Thread.ofVirtual().name("vt-1").start(() -> {
            System.out.println("Hello from " + Thread.currentThread());
        });
        vt.join();

        es.shutdown();
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 把非同步加總改成 `AtomicLong` 版本與 `synchronized` 版本比較。
2. 寫一個使用 `tryLock()` 的範例。
3. 建立 10 個 virtual threads 各 sleep 100ms，觀察完成時間。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 13（2 小時）I/O 串流緩衝寫入與反序列化生命週期

**對應 OCP 模組：** A-13  
**HTML 重點描述：** Writer.write(char[]) 會寫入整個陣列長度；反序列化不呼叫建構子，transient 欄位還原為預設值後執行 private readObject。

### 學習目標
- 理解 I/O Stream/Reader/Writer 分工
- 掌握 try-with-resources 進行檔案讀寫
- 理解序列化/反序列化生命週期與 transient

### 觀念重點
- 本章聚焦：I/O 串流緩衝寫入與反序列化生命週期。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `IoDemo.java`，用 `Files.writeString/readString`（NIO.2）做最小檔案讀寫。
- 步驟 2：用 `BufferedReader/BufferedWriter` 逐行讀寫。
- 步驟 3：用 `InputStream/OutputStream` 示範二進位複製。
- 步驟 4：建立 Serializable 類別，示範 transient 欄位反序列化後為預設值。
- 步驟 5：觀察序列化不呼叫建構子（與一般 new 的差異）。

### 範例程式（主體）
```java
import java.io.*;
import java.nio.file.*;

class UserData implements Serializable {
    private static final long serialVersionUID = 1L;
    String name;
    transient String password; // 不會被序列化
    UserData(String name, String password) {
        this.name = name; this.password = password;
        System.out.println("constructor called");
    }
}

public class IoDemo {
    public static void main(String[] args) throws Exception {
        Path path = Path.of("demo.txt");
        Files.writeString(path, "Hello IO\nLine2\n");
        System.out.println(Files.readString(path));

        // copy binary
        Path copy = Path.of("demo_copy.txt");
        Files.copy(path, copy, StandardCopyOption.REPLACE_EXISTING);

        // serialization
        UserData u = new UserData("Amy", "secret");
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream("user.bin"))) {
            oos.writeObject(u);
        }
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream("user.bin"))) {
            UserData restored = (UserData) ois.readObject();
            System.out.println("name=" + restored.name);
            System.out.println("password=" + restored.password); // null
        }

        Files.deleteIfExists(path);
        Files.deleteIfExists(copy);
        Files.deleteIfExists(Path.of("user.bin"));
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 寫一個程式把使用者輸入的 3 行文字存檔再讀回。
2. 將一個含 List 欄位的物件序列化並還原。
3. 驗證 transient 欄位與 static 欄位在反序列化後的值。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 14（2 小時）日期時間 API、格式化大小寫與夏令時間

**對應 OCP 模組：** A-14  
**HTML 重點描述：** DateTimeFormatter 中 MM 為月、mm 為分；LocalDate 不可加 Duration；ZonedDateTime.plusHours 依絕對時間推進。

### 學習目標
- 掌握 LocalDate/LocalTime/LocalDateTime/ZonedDateTime 的使用
- 理解 Period 與 Duration 的差異
- 掌握 DateTimeFormatter（特別是 MM/mm、uuuu 等大小寫）

### 觀念重點
- 本章聚焦：日期時間 API、格式化大小寫與夏令時間。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 對應常見陷阱（Traps）
- **Trap 20 DateTimeFormatter 大小寫混淆 (MM vs mm)**：MM 代表月份（Month），mm 代表分鐘（Minute），寫反會導致數值錯置。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：建立 `DateTimeDemo.java`，建立 now/of/parse 日期時間。
- 步驟 2：使用 plus/minus/with 進行日期計算。
- 步驟 3：用 Period 計算日期差、Duration 計算時間差。
- 步驟 4：格式化與解析日期字串，故意寫錯 `mm`/`MM` 觀察結果。
- 步驟 5：示範 ZonedDateTime 與時區轉換。

### 範例程式（主體）
```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.time.temporal.ChronoUnit;

public class DateTimeDemo {
    public static void main(String[] args) {
        LocalDate today = LocalDate.now();
        LocalDate d = LocalDate.of(2026, 12, 25);
        System.out.println(today);
        System.out.println(d.plusDays(10));
        System.out.println(d.plusMonths(1));

        Period p = Period.between(LocalDate.of(2026,1,1), LocalDate.of(2026,3,15));
        System.out.println("Period: " + p.getMonths() + " months " + p.getDays() + " days");

        LocalTime t1 = LocalTime.of(9, 0);
        LocalTime t2 = LocalTime.of(10, 30, 15);
        System.out.println(Duration.between(t1, t2).toMinutes() + " minutes");
        System.out.println(ChronoUnit.SECONDS.between(t1, t2) + " seconds");

        DateTimeFormatter fmt = DateTimeFormatter.ofPattern("uuuu-MM-dd HH:mm");
        LocalDateTime dt = LocalDateTime.of(2026, 12, 25, 14, 5);
        System.out.println(dt.format(fmt));

        // common trap: MM = month, mm = minute
        DateTimeFormatter bad = DateTimeFormatter.ofPattern("uuuu-mm-dd");
        System.out.println(dt.format(bad)); // month becomes minute value

        ZonedDateTime z = ZonedDateTime.now(ZoneId.of("Asia/Taipei"));
        System.out.println(z);
        System.out.println(z.withZoneSameInstant(ZoneId.of("UTC")));
    }
}
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 計算你到下一次生日還有幾天（用 `ChronoUnit.DAYS.between`）。
2. 格式化今天日期成 `2026/12/25 14:05` 與 `25-12-2026`。
3. 示範 `MM` 與 `mm` 混用造成的錯誤解析。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## Chapter 15（2 小時）Java 模組系統 (JPMS) 宣告語法

**對應 OCP 模組：** A-15  
**HTML 重點描述：** requires 接模組名；opens/exports 接套件名；uses 接服務介面；provides <介面> with <實作類別>。

### 學習目標
- 理解 Java Module（JPMS）基本概念
- 掌握 module-info.java 的 `requires/exports/opens/uses/provides`
- 理解模組路徑與可讀性/可存取性

### 觀念重點
- 本章聚焦：Java 模組系統 (JPMS) 宣告語法。
- 先理解規則（編譯期/執行期行為），再用程式驗證。
- OCP 常考不是「會不會寫」，而是「看得出這段程式為何編譯失敗/輸出什麼」。

### 程式實作步驟（建議 60 分鐘）
- 步驟 1：理解 module 的目的：強封裝、明確依賴、可靠組態。
- 步驟 2：閱讀/撰寫 module-info.java 範本（exports/requires）。
- 步驟 3：練習 `requires transitive` 的情境。
- 步驟 4：練習 `opens`（反射）與 `exports`（編譯/執行存取）差異。
- 步驟 5：練習 `uses` / `provides ... with ...` 服務機制宣告。

### 範例程式（主體）
```java
// 檔案：src/com.greeting/module-info.java
module com.greeting {
    exports com.greeting.api;      // 對外公開 API 套件
    requires java.logging;         // 需要的模組
}

// 檔案：src/com.greeting/com/greeting/api/HelloService.java
package com.greeting.api;
public class HelloService {
    public String hello(String name) {
        return "Hello, " + name;
    }
}

// 檔案：src/com.app/module-info.java
module com.app {
    requires com.greeting;
}

// 檔案：src/com.app/com/app/Main.java
package com.app;
import com.greeting.api.HelloService;
public class Main {
    public static void main(String[] args) {
        System.out.println(new HelloService().hello("OCP"));
    }
}

/*
編譯（概念）:
javac -d out --module-source-path src $(find src -name "*.java")
java --module-path out -m com.app/com.app.Main
*/
```

### 執行與觀察
- 先手動預測輸出/是否可編譯。
- 再實際編譯執行，對照差異。
- 把「我以為」和「實際結果」不同的點記成自己的陷阱筆記。

### 練習題
1. 畫出兩個模組的依賴圖（app -> greeting）。
2. 說明 `exports` 與 `opens` 的差異（一般存取 vs reflection）。
3. 寫一個 `provides ... with ...` / `uses ...` 的服務宣告範例（可用文字+程式骨架）。

### 自我檢核
- [ ] 我能不用看答案解釋這章的核心規則。
- [ ] 我能寫出一個會觸發本章陷阱的最小程式。
- [ ] 我能把錯誤原因說清楚（不是只背答案）。

---

## 30 小時收尾總複習（建議額外安排於最後 30 分鐘滾動進行）

### 總複習流程
1. 每章挑 1 個範例改壞（故意製造錯誤），確認自己看得懂編譯/執行訊息。
2. 把 20 個 Trap 每個寫成一個 10 行內的小程式。
3. 用模擬題檢驗：錯題只記「規則」不記題號。
4. 考前看 A-1/A-2/A-4/A-8/A-9/A-11/A-14（高頻易錯）。

### OCP 實戰提醒
- 看到 `var` 先想：能不能推斷？有沒有初始化？是不是成員變數？
- 看到 overload 先想：widening / boxing / varargs 優先順序。
- 看到 override 先想：是不是 static/private？例外有沒有變寬？
- 看到 String/Stream/DateTime 先想：有沒有回傳新物件？原物件變了嗎？
- 看到並行先想：有沒有共享可變狀態？有沒有正確關閉 executor？