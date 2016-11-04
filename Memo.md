## 定数が大量になってしまった場合、定数クラスを作る
// ここ後で追記

## switchの値をenumにする
```java
private static final String WAAI = "waai";
private static final String SHOBOON = "shoboon";
```
```java
switch (feel) {
    case WAAI:		
        imageName = R.drawable.waai;		
        break;		
    case SHOBOON:		
        imageName = R.drawable.shoboon;		
        break;		
}
```
の場合、`WAAI`と`SHOBOON`をenumにしちゃうとgood。
