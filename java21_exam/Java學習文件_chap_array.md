# Java 學習文件（範本：chap_array）

本文件依據 `chap_array` 資料夾中的程式整理而成，涵蓋 **Java 入門、Scanner 輸入、一維/二維陣列、Jagged Array、陣列排序與傳參、命令列參數、可變參數（varargs）、ArrayList 基本操作**。每個主題都附上範本程式與練習題，適合用「讀程式 → 自己改寫 → 做練習」的方式學習。

---

## 使用方式

1. 建議先建立工作資料夾，將對應的 `.java` 檔放在同一層（本範本為 default package）。
2. 編譯與執行（以 `ScoreArray` 為例）：
   ```bash
   javac ScoreArray.java
   java ScoreArray
   ```
3. 需要鍵盤輸入的程式（`Input`、`ArrayListUpdate`、`ArrayListDelete`、`ListDelete2`）請在終端機執行。
4. `ArgsTest` 需要命令列參數，執行方式如下：
   ```bash
   javac ArgsTest.java
   java ArgsTest 10 20
   ```

---

## 目錄

- [Chapter 1 入門：第一支程式與輸入](#chapter-1-入門第一支程式與輸入)
- [Chapter 2 一維陣列](#chapter-2-一維陣列)
- [Chapter 3 二維陣列與 Jagged Array](#chapter-3-二維陣列與-jagged-array)
- [Chapter 4 陣列技巧：排序、傳參、main 參數、varargs](#chapter-4-陣列技巧排序傳參main-參數varargs)
- [Chapter 5 ArrayList 動態陣列](#chapter-5-arraylist-動態陣列)
- [綜合挑戰題](#綜合挑戰題)

---

# Chapter 1 入門：第一支程式與輸入

## 1.1 第一支 Java 程式：`First`

### 重點觀念
- Java 程式進入點是 `public static void main(String[] args)`。
- `System.out.println(...)` 會輸出文字並換行。
- 類別名稱要與檔名一致（`First.java` 對應 `public class First`）。

### 範本程式：`First.java`
```java
public class First{
    public static void main(String[] args){
        System.out.println("Hello World!!!");
    }
}
```

---

## 1.2 使用 Scanner 讀取輸入：`Input`

### 重點觀念
- `Scanner` 可從 `System.in`（鍵盤）讀取輸入。
- `nextInt()` 讀取整數。
- 使用完 `Scanner` 建議呼叫 `close()`。

### 範本程式：`Input.java`
```java
import java.util.Scanner;
public class Input {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Input int value : ");
        int value = scanner.nextInt();
        int square = value * value;
        System.out.println("You entered: " + value);
        System.out.println("Square of " + value + " is: " + square);
        scanner.close();
    }
}
```

### 觀察
- `print` 不換行、`println` 換行，適合用來顯示輸入提示。
- 若輸入不是整數，`nextInt()` 會拋出 `InputMismatchException`（可搭配前面章節學到的 try-catch 改進）。

---

## Chapter 1 練習題

### 練習 1-1
修改 `First.java`，輸出三行文字：你的名字、今天日期、想學的 Java 主題。

### 練習 1-2
修改 `Input.java`，讓使用者輸入兩個整數，輸出兩數的和、差、積、商（注意除法型別）。

### 練習 1-3
使用 `Scanner` 讀取使用者姓名（`nextLine()`）與年齡（`nextInt()`），再印出一句自我介紹。

---

# Chapter 2 一維陣列

## 2.1 建立陣列並放入隨機值：`ScoreArray`

### 重點觀念
- 陣列是固定長度的同型別資料容器。
- `new int[5]` 會建立長度 5 的整數陣列，預設值為 0。
- `Math.random()` 回傳 `0.0 <= x < 1.0` 的 double，可用來產生隨機分數。
- 用 `scores.length` 取得陣列長度。

### 範本程式：`ScoreArray.java`
```java
public class ScoreArray {
    public static void main(String[] args) {
        int[] scores = new int[5];
        for(int i=0;i<scores.length;i++){
            scores[i] = (int)(Math.random() * 101); // Random scores between 0 and 100
        }
        
        for(int i=0;i<scores.length;i++){
            System.out.println("index: " + i + " score value is  " + scores[i]);
        }
        
    }
}
```

---

## 2.2 陣列初始化語法：`ScoreArray2`

### 重點觀念
- 已知資料內容時，可直接用 `{...}` 初始化。
- 陣列索引從 0 開始，最後一個索引是 `length - 1`。

### 範本程式：`ScoreArray2.java`
```java
public class ScoreArray2 {
    public static void main(String[] args) {
        int[] scores = {85, 90, 78, 92, 88}; // Predefined scores        
        
        for(int i=0;i<scores.length;i++){
            System.out.println("index: " + i + " score value is  " + scores[i]);
        }
        
    }
}
```

---

## 2.3 字元陣列：`CharArray`

### 重點觀念
- `char[]` 可儲存字元序列。
- 可用傳統 for（靠索引）或增強型 for-each（直接取元素）走訪。
- `System.out.print` 不換行，適合連續輸出字元。

### 範本程式：`CharArray.java`
```java
public class CharArray {
    public static void main(String[] args) {
        char[] letters = {'M', 'a', 'r', 'y', ' ','L','i','n'}; // Predefined letters
        
        for(int i=0;i<letters.length;i++){
            System.out.print( letters[i]);
        }
        System.out.println(); // Print a newline at the end
        for(char c : letters){
            System.out.print(c);
        }   
    }
}
```

---

## 2.4 字串陣列：`StringArray`

### 重點觀念
- `String[]` 可儲存多個字串。
- for-each 語法 `for(String name : names)` 可讓程式更簡潔，適合不需要索引時使用。

### 範本程式：`StringArray.java`
```java
public class StringArray {
    public static void main(String[] args) {
        String[] names = {"Alice", "Bob", "Charlie", "David", "Eve"}; // Predefined names
        
        for(int i=0;i<names.length;i++){
            System.out.print( names[i] + " ");
        }
        for(String name : names){
            System.out.print( name+" ");
        }
        System.out.println(); // Print a newline at the end

    }
}
```

---

## 2.5 陣列走訪與最大/最小值：`Exercise`

### 重點觀念
- 找最大/最小值時，通常先把第一個元素當初始值，再從索引 1 開始比較。
- 一次迴圈可以同時完成多個統計（最高分、最低分）。

### 範本程式：`Exercise.java`
```java
public class Exercise {
    public static void main(String[] args) {
        int[] scores = new int[10];
        for(int i=0;i<scores.length;i++){
            scores[i] = (int)(Math.random() * 101); // Random scores between 0 and 100
            System.out.println("index: " + i + " score value is  " + scores[i]);
        }
        // Find the highest score
        int highestScore = scores[0];
        int minScore = scores[0];
        for(int i=1;i<scores.length;i++){
            if(scores[i] > highestScore){
                highestScore = scores[i];
            }
            if(scores[i] < minScore){
                minScore = scores[i];
            }
        }
        System.out.println("The highest score is: " + highestScore);
        System.out.println("The lowest score is: " + minScore);
    }
        
}
```

---

## Chapter 2 練習題

### 練習 2-1
修改 `ScoreArray`，產生 10 個分數並計算總分與平均（平均可用 `double`）。

### 練習 2-2
修改 `ScoreArray2`，找出最高分與其索引位置（若有多個相同最高分，印出第一個即可）。

### 練習 2-3
用 `char[]` 存自己的英文名字，分別用一般 for 和 for-each 印出。再試著把小寫轉大寫（提示：`Character.toUpperCase(c)`）。

### 練習 2-4
修改 `StringArray`：
1. 讓使用者輸入要搜尋的名字。
2. 找到就印出索引，找不到就印出 `not found`。

### 練習 2-5
修改 `Exercise`，額外計算：
1. 平均分數
2. 及格人數（>= 60）
3. 不及格人數

---

# Chapter 3 二維陣列與 Jagged Array

## 3.1 二維陣列建立與走訪：`Array2D`

### 重點觀念
- `int[][]` 代表二維陣列（可想成表格/列與行）。
- `array.length` 是列數；`array[i].length` 是第 `i` 列的欄數。
- 巢狀迴圈：外層走列、內層走欄。

### 範本程式：`Array2D.java`
```java
public class Array2D {
    public static void main(String[] args) {
        int[][] array = new int[2][3];

        // Fill the array with values
        for (int i = 0; i < array.length; i++) {
            for (int j = 0; j < array[i].length; j++) {
                array[i][j] = (i+1) * (j+1);
                System.out.print("array[" + i + "][" + j + "]: " + array[i][j] + "\t");
            }
            System.out.println();
        }

        
    }
}
```

---

## 3.2 二維陣列初始化：`Array2DInit`

### 重點觀念
- 已知資料時可直接用巢狀大括號初始化。
- 走訪方式與一般二維陣列相同。

### 範本程式：`Array2DInit.java`
```java
public class Array2DInit {
    public static void main(String[] args) {
        int[][] array = {{1,2},{3,4},{5,6}};

        // Fill the array with values
        for (int i = 0; i < array.length; i++) {
            for (int j = 0; j < array[i].length; j++) {                
                System.out.print("array[" + i + "][" + j + "]: " + array[i][j] + "\t");
            }
            System.out.println();
        }

        
    }
}
```

---

## 3.3 九九乘法表（二維陣列應用）：`Array2DTable`

### 重點觀念
- 二維陣列可用來存放表格型資料。
- 此範例用 `i*j` 填表並同時印出。

### 範本程式：`Array2DTable.java`
```java
public class Array2DTable {
    public static void main(String[] args) {
        int[][] table=new int[10][10];
        for(int i=1;i<table.length;i++){
            for(int j=1;j<table[i].length;j++){
                table[i][j]=i*j;
                System.out.print(i+"x"+j+"="+table[i][j]+"\t");
            }
            System.out.println();
        }
    }
}
```

### 觀察
- 迴圈從 1 開始，所以索引 0 那一列/欄沒有使用到（預設仍為 0）。這是簡化寫法；也可以改成 9x9 陣列或調整索引公式。

---

## 3.4 矩陣相加：`MatrixAdd`

### 重點觀念
- 兩個相同大小的矩陣可逐元素相加。
- 結果存到第三個二維陣列。

### 範本程式：`MatrixAdd.java`
```java
public class MatrixAdd {
    public static void main(String args[]) {
        int a[][] = { { 1, 2, 3 },
                         { 4, 5, 6 },
                         { 7, 8, 9 } };
        int b[][] = { { 10, 11, 12 },
                { 15, 16, 17 },
                { 20, 21, 22 } };
        int[][] c = new int[3][3];
        System.out.println("\nMatrix Add");
        for (int i = 0; i < c.length; i++) {
            for (int j = 0; j < c[i].length; j++) {
                c[i][j] = a[i][j] + b[i][j];
                System.out.print("c[" + i + "][" + j + "] = " + c[i][j] + "\t");
            }
            System.out.println();
        }
    }
}
```

---

## 3.5 每列不同資料（先建列再指定欄）：`ArraySeason`

### 重點觀念
- 二維陣列本質上是「陣列的陣列」。
- 可以先建外層陣列，再為每一列分別指定內層陣列。

### 範本程式：`ArraySeason.java`
```java
public class ArraySeason {
    public static void main(String[] args) {
        int[][] years = new int[3][];
        years[0] = new int[] { 60, 70, 80, 90 };
        years[1] = new int[] { 100, 110, 120, 130 };
        years[2] = new int[] { 160, 170, 180, 190 };
        for (int i = 0; i < years.length; i++) {
            for (int j = 0; j < years[i].length; j++) {
                System.out.print("Year:"+(i+1)+" Season:"+(j+1)+" Value:"+years[i][j] + "\t");
            }
            System.out.println();
        }
    }
}
```

---

## 3.6 Jagged Array（不規則陣列）：`JaggedArray`

### 重點觀念
- Jagged array 指每一列長度可以不同的二維陣列。
- 走訪時每列都要用 `jaggedArray[i].length`，不能假設每列一樣長。

### 範本程式：`JaggedArray.java`
```java
public class JaggedArray {
    public static void main(String[] args) {
        int[][] jaggedArray = new int[3][];
        for (int i = 0; i < jaggedArray.length; i++) {
            jaggedArray[i] = new int[(i+1)*2];
            for (int j = 0; j < jaggedArray[i].length; j++) {
                jaggedArray[i][j] = (i+1)*(j+1);
                System.out.print("[Row:"+i+" Col:"+j+"]="+jaggedArray[i][j] + "\t");
            }
            System.out.println();
        }
    }   
}
```

---

## 3.7 二維陣列計算平均：`Exercise2`

### 重點觀念
- 二維陣列常用來表示「多人多筆資料」。
- 內層迴圈先加總某一列，再計算該列平均。

### 範本程式：`Exercise2.java`
```java
public class Exercise2 {
    public static void main(String[] args) {
        int[][] scoreArray = {{85, 90}, {78, 88}, {92, 87}};

        // {85,90} person 1
        // {78,88} person 2
        // {92,87} person 3
        
        for (int i = 0; i < scoreArray.length; i++) {
            int sum = 0;
            for (int j = 0; j < scoreArray[i].length; j++) {
                sum += scoreArray[i][j];
            }
            double average = 1.0*sum / scoreArray[i].length;
            System.out.println("Person " + (i + 1) + " average score: " + average);
        }
        
    }
}
```

### 觀察
- `1.0 * sum` 用來把整數運算轉成 double，避免整數除法造成小數遺失。

---

## Chapter 3 練習題

### 練習 3-1
修改 `Array2D`，建立 3x4 陣列，填入 `i + j`，並印出表格。

### 練習 3-2
修改 `Array2DTable`，改成印出完整 1~9 的九九乘法表（不要浪費第 0 列/欄，或調整索引）。

### 練習 3-3
修改 `MatrixAdd`，再寫一個矩陣相減（`a-b`）並印出結果。

### 練習 3-4
修改 `ArraySeason`，計算每一年（每列）的總和與平均。

### 練習 3-5
修改 `JaggedArray`，讓每一列長度分別是 1、3、5，並印出每列總和。

### 練習 3-6
修改 `Exercise2`：
1. 計算每個人的平均。
2. 找出平均最高的人。
3. 計算全班總平均。

---

# Chapter 4 陣列技巧：排序、傳參、main 參數、varargs

## 4.1 陣列排序：`ArraySort`

### 重點觀念
- `Arrays.sort(...)` 可對陣列做升冪排序。
- 排序前後可以分別印出，觀察差異。

### 範本程式：`ArraySort.java`
```java
import java.util.Arrays;

public class ArraySort {
    public static void main(String[] args) {
        int[] arr = new int[5];
        System.out.println("Original array:");
        for(int i = 0; i < arr.length; i++) {
            arr[i] = (int)(Math.random() * 100);
            System.out.println("Element at index " + i + ": " + arr[i]);
        }
        Arrays.sort(arr); 
        
        System.out.println("Sorted array:");
        for(int i = 0; i < arr.length; i++) {
            System.out.println("Element at index " + i + ": " + arr[i]);
        }
    }
}
```

---

## 4.2 找零錢問題（陣列應用）：`QuantityNum`

### 重點觀念
- 用陣列儲存幣值（面額），搭配迴圈逐一計算張數/枚數。
- `/` 取得商（可換幾個），`%` 取得餘數（剩多少）。

### 範本程式：`QuantityNum.java`
```java
public class QuantityNum {
   public static void main(String args[]) {
 	 int table[]={50,10,5,1};
	 int amount=137;
	 int quantity;
	 for(int i=0;i<table.length;i++) {
        quantity=amount/table[i];
        amount=amount%table[i];
        System.out.println("Value of coin= " + table[i] + " number of coins= " + quantity);
     }
   }
}
```

---

## 4.3 陣列與字串的方法參數傳遞：`ArrayArg`

### 重點觀念
- Java 方法參數是「值傳遞（pass by value）」。
- 但當傳入的是陣列/物件參考時，方法內可透過參考修改到原物件內容。
- `String` 是不可變物件；方法內把參數 `s` 指到新字串，不會改變呼叫端原本的 `str` 參考。

### 範本程式：`ArrayArg.java`
```java
public class ArrayArg {
    static void change(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            arr[i] ++;
        }
    }
    static void changeString(String s){
        s="Good Night";
    }
    public static void main(String[] args) {
        int[] numbers = {1, 2, 3};        
        change(numbers);
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("Element at index " + i + ": " + numbers[i]);
        }
        String str = "Good Evening";
        changeString(str);
        System.out.println("String after changeString method: " + str);
        
    }
}
```

### 觀察
- `numbers` 陣列內容會被改變（每個元素 +1）。
- `str` 仍是 `"Good Evening"`，因為 `changeString` 只是改了方法內區域參數 `s` 的指向。

---

## 4.4 命令列參數（main args）：`ArgsTest`

### 重點觀念
- `main(String[] args)` 的 `args` 來自命令列輸入。
- 命令列參數都是字串，需要時可用 `Integer.parseInt(...)` 轉成整數。
- 使用前應先檢查 `args.length`，避免 `ArrayIndexOutOfBoundsException`。

### 範本程式：`ArgsTest.java`
```java
public class ArgsTest {
    public static void main(String[] args) {
        if(args.length == 0) {
            System.out.println("No arguments provided.");
            return;
        }
        int v1=Integer.parseInt(args[0]);
        int v2=Integer.parseInt(args[1]);
        int sum = v1 + v2;
        System.out.println("The sum of the provided arguments is: " + sum);
    }
}
```

### 觀察
- 範本只檢查是否為 0，但實際上若只傳 1 個參數，`args[1]` 仍會出錯；這是可改進的防呆點。

---

## 4.5 可變參數（Varargs）：`DynamicArgs`

### 重點觀念
- `int... args` 表示可傳入 0 個、1 個或多個 `int` 參數。
- 方法內部可把 varargs 當成陣列走訪。
- 呼叫端寫法更彈性，不必先手動建立陣列。

### 範本程式：`DynamicArgs.java`
```java
public class DynamicArgs {
    static void sum(int... args) {
        int total = 0;
        for (int num : args) {
            total += num;
        }
        System.out.println("The sum of the provided arguments is: " + total);
    }
    public static void main(String[] args) {        
        sum(1, 2, 3, 4, 5);
        sum(1,2,3,4,5,6,7,8,9,10);
    }
}
```

---

## Chapter 4 練習題

### 練習 4-1
修改 `ArraySort`：
1. 產生 10 個隨機數。
2. 排序後印出。
3. 加分：再印出最大值、最小值（排序後會在哪裡？）。

### 練習 4-2
修改 `QuantityNum`：
1. 讓使用者輸入金額。
2. 幣值改成 `{1000, 500, 100, 50, 10, 5, 1}`。
3. 只印出需要的幣值（數量 > 0 才印）。

### 練習 4-3
修改 `ArrayArg`：
1. 新增方法 `static void doubleValues(int[] arr)` 把每個元素乘 2。
2. 再新增方法 `static int[] createNewArray(int[] arr)` 回傳一個新陣列（每個元素 +10），觀察原陣列是否改變。

### 練習 4-4
修改 `ArgsTest`：
1. 若參數少於 2 個，提示正確用法（例如 `Usage: java ArgsTest 10 20`）。
2. 加分：支援任意多個數字參數並加總。

### 練習 4-5
修改 `DynamicArgs`：
1. 新增 `average(int... args)` 方法計算平均。
2. 新增 `max(int... args)` 方法找最大值。
3. 測試多組資料。

---

# Chapter 5 ArrayList 動態陣列

## 5.1 ArrayList 基本新增與走訪：`ArrayListDemo1`

### 重點觀念
- `ArrayList` 是可動態增減大小的串列（List 實作）。
- `add(value)` 加到尾端；`add(index, value)` 插入到指定位置。
- `size()` 取得元素數量；`get(index)` 取得元素。

### 範本程式：`ArrayListDemo1.java`
```java
import java.util.ArrayList;
public class ArrayListDemo1 {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        names.add("Amy");
        names.add("Alan");
        names.add("Danny");
        names.add(1,"Mary");
        for(int i=0; i<names.size(); i++){
            System.out.println(names.get(i));
        }
        
    }
}
```

### 觀察
- 插入 `"Mary"` 到索引 1 後，原本在索引 1 的元素會往後移。

---

## 5.2 搜尋元素：`ArrayListSearch`

### 重點觀念
- `indexOf(obj)` 回傳第一個符合元素的索引，找不到回傳 `-1`。
- 搜尋前後要處理找不到的情況。

### 範本程式：`ArrayListSearch.java`
```java
import java.util.ArrayList;
public class ArrayListSearch {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        names.add("Amy");
        names.add("Alan");
        names.add("Danny");
        names.add(1,"Mary");
        int index = names.indexOf("Alan");
        if(index != -1){
            System.out.println("Alan is found at index: " + index);
        } else {
            System.out.println("Alan is not found in the list.");
        }
        
    }
}
```

---

## 5.3 更新元素：`ArrayListUpdate`

### 重點觀念
- `set(index, newValue)` 可取代指定位置的元素。
- 先用 `indexOf` 找到目標，再用 `set` 更新，是常見流程。

### 範本程式：`ArrayListUpdate.java`
```java
import java.util.ArrayList;
import java.util.Scanner;
public class ArrayListUpdate {
     public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        Scanner scanner = new Scanner(System.in);
        names.add("Amy");
        names.add("Alan");
        names.add("Danny");
        names.add(1,"Mary");
        System.out.print("Enter the name to update: ");
        String nameToUpdate = scanner.nextLine();
        int index = names.indexOf(nameToUpdate);
        System.out.print("Enter the new name: ");
        String newName = scanner.nextLine();        
        if(index != -1){
            names.set(index, newName);
            System.out.println("Name updated successfully.");
        } else {
            System.out.println("Name not found in the list.");
        }
        System.out.println("Updated list of names:");
        for(int i=0; i<names.size(); i++){
            System.out.println(names.get(i));
        }        
        scanner.close();        
    }
}
```

---

## 5.4 刪除元素（依索引刪除）：`ArrayListDelete`

### 重點觀念
- `remove(index)` 依索引移除元素。
- 先用 `indexOf` 找到索引，再判斷是否存在，避免刪錯或例外。

### 範本程式：`ArrayListDelete.java`
```java
import java.util.*;
public class ArrayListDelete {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        names.add("Amy");
        names.add("Alan");
        names.add("Danny");
        names.add(1,"Mary");
        Scanner sc=new Scanner(System.in);
        System.out.print("Enter name to Delete:");
        String n=sc.next();
        int index = names.indexOf(n);
        if(index != -1){
            names.remove(index);
            System.out.println(n+" has been removed from the list.");
        } else {
            System.out.println(n+" is not found in the list.");
        }
        System.out.println("Updated list of names:");
        for(int i=0; i<names.size(); i++){
            System.out.println(names.get(i));
        }
        
    }
}
```

---

## 5.5 刪除元素（依物件刪除）：`ListDelete2`

### 重點觀念
- `remove(Object o)` 可直接依物件內容刪除，回傳 `boolean` 表示是否刪除成功。
- 這種寫法比「先 indexOf 再 remove(index)」更簡潔。

### 範本程式：`ListDelete2.java`
```java
import java.util.*;
public class ListDelete2 {
    public static void main(String[] args) {
        ArrayList<String> names = new ArrayList<>();
        names.add("Amy");
        names.add("Alan");
        names.add("Danny");
        names.add(1,"Mary");
        Scanner sc=new Scanner(System.in);
        System.out.print("Enter name to Delete:");
        String n=sc.next();     
       
        boolean b=names.remove(n);
        System.out.println("boolean :"+b) ;
        System.out.println("Updated list of names:");
        for(int i=0; i<names.size(); i++){
            System.out.println(names.get(i));
        }
        
    }
}
```

### 觀察
- `ArrayListDelete` 與 `ListDelete2` 解同一個問題，但用不同 API：一個是「找索引再刪」，一個是「直接刪物件」。
- 兩者都要注意：`Scanner.next()` 只讀到空白前的 token；若名字有空白需改用 `nextLine()`。

---

## Chapter 5 練習題

### 練習 5-1
修改 `ArrayListDemo1`：
1. 新增 5 個名字。
2. 在最前面插入一個名字。
3. 印出最後一個名字（提示：`size()-1`）。

### 練習 5-2
修改 `ArrayListSearch`，讓使用者輸入名字並查詢，找不到時也顯示清單內容。

### 練習 5-3
修改 `ArrayListUpdate`：
1. 若找不到要修改的名字，詢問是否要新增（y/n）。
2. 若輸入 y，將新名字加入清單。

### 練習 5-4
比較 `ArrayListDelete` 與 `ListDelete2`：
1. 什麼情況用 `remove(index)` 比較適合？
2. 什麼情況用 `remove(Object)` 比較適合？
3. 若清單中有重複名字，兩種寫法各會怎樣？

### 練習 5-5
寫一個小程式整合 ArrayList CRUD：
1. 建立名字清單。
2. 提供選單：1.新增 2.查詢 3.修改 4.刪除 5.列出 0.離開。
3. 用迴圈讓使用者重複操作直到離開。

---

# 綜合挑戰題

### 挑戰 A：成績統計系統（一維陣列）
1. 讓使用者輸入 5 位學生分數（存入 `int[]`）。
2. 計算總分、平均、最高分、最低分。
3. 印出每位學生是否及格（>=60）。
4. 加分：用 `Arrays.sort()` 排序後印出名次。

### 挑戰 B：座位表（二維陣列）
1. 建立 3x4 的座位表（字串或整數皆可）。
2. 印出座位表。
3. 讓使用者輸入列/欄來選位，若已被選則提示重新選擇。

### 挑戰 C：命令列計算機
1. 修改 `ArgsTest`，支援 `java ArgsTest 10 + 20` 或 `10 - 20 * 5` 風格（可先做簡單版）。
2. 檢查參數數量與格式錯誤。
3. 加分：用 `DynamicArgs` 支援多個數字加總。

### 挑戰 D：ArrayList 名單管理
1. 使用 `ArrayList<String>` 製作簡易名單管理。
2. 支援新增、查詢、修改、刪除、列出全部。
3. 避免新增重複名字。
4. 加分：離開前將名單內容寫入文字檔（可結合前面學過的 `FileWriter`）。

---

## 學習重點總整理

| 主題 | 關鍵語法/類別 | 一句話重點 |
|---|---|---|
| 程式進入點 | `main(String[] args)` | Java 程式從 main 開始執行 |
| 輸入 | `Scanner`, `nextInt()`, `nextLine()` | 從鍵盤讀取資料 |
| 一維陣列 | `int[]`, `length`, for / for-each | 固定長度、同型別資料集合 |
| 二維陣列 | `int[][]`, 巢狀迴圈 | 表格型資料，列與欄 |
| Jagged Array | `new int[n][]` | 每一列長度可以不同 |
| 排序 | `Arrays.sort()` | 快速對陣列升冪排序 |
| 參數傳遞 | pass by value | 陣列內容可被方法修改；String 參考重新指派不影響呼叫端 |
| 命令列參數 | `args[]`, `Integer.parseInt()` | 從執行指令傳入參數 |
| Varargs | `int... args` | 可接受不固定數量參數 |
| ArrayList | `add/get/set/remove/size/indexOf` | 可動態增減的串列 |

---

## 建議練習順序

1. 先從 `First`、`Input` 確認編譯/執行流程。
2. 把一維陣列範例都跑過，練習索引與 for/for-each。
3. 再練二維陣列與 jagged array，畫表格理解索引。
4. 練習 `ArrayArg`、`ArgsTest`、`DynamicArgs`，理解方法參數。
5. 最後用 ArrayList 完成 CRUD 小程式。 
