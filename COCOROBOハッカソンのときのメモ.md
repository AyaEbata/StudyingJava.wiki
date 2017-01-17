## 定数が大量になってしまった場合、定数クラスを作る
```java
public class FeelConst {
    public static final int FEEL_START_MS = 0;
    public static final int FEEL_INTERVAL_MS = 10000;
}
```
↑みたいに、ただ別クラスを作ってそこに入れるわけじゃなくて、クラス本体を`final`にすると、継承(`extends`)できなくなる。
```java
public final class FeelConst {
    public static final int FEEL_START_MS = 0;
    public static final int FEEL_INTERVAL_MS = 10000;
}
```
ユーティリティクラスなどはインスタンス化を不可能にするためにprivateコンストラクタを実装する。→[Singletonパターン](https://ja.wikipedia.org/wiki/Singleton_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)  
そうすると、インスタンス(`FeelConst feelConst = new FeelConst();`)を作れなくなる。
```java
private FeelConst() {
    // 中身は空
}
```
これにより、FeelConstクラスのインスタンスはアプリ内で1つのみになる。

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
- API Keyをコミットしたくないため
- API Keyが変更になった場合もソースコード修正しなくても変更できるようにするため

方法としては、

1. 画面から入力したAPI Keyをセットして使うようにする
2. ビルド時にJava環境変数で渡す
3. 外部のプロパティファイルなどから読み込む

### 外部のプロパティファイルなどから読み込む場合
例えば、  
**/src/main/resources/config/application.yml**に、
```yml
javajo:
    cocorobo:
        apiKey: user
```
とか書いて、
```java
@Value("${javajo.cocorobo.apiKey}")
private String API_KEY;
```
で渡す。とか。