## 定数が大量になってしまった場合、定数クラスを作る
```java
public class FeelConst {
    public static final int FEEL_START_MS = 0;
    public static final int FEEL_INTERVAL_MS = 10000;
}
```
↑みたいに、ただ別クラスを作ってそこに入れるわけじゃなくて、クラス本体をfinalにする。
```java
public final class FeelConst {
    public static int FEEL_START_MS = 0;
    public static int FEEL_INTERVAL_MS = 10000;
}
```
ユーティリティクラスなどはインスタンス化を不可能にするためにprivateコンストラクタを実装する。
```java
private FeelConst() {
    // 中身は空
}
```
そうすることで、インスタンス(`FeelConst const = new FeelConst();`)を作ったり継承ができなくなって、FeelConstクラスのインスタンスはアプリ内で1つのみになる。

## シングルトン
// 後で追記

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

## API Keyの外部化
// 後で追記