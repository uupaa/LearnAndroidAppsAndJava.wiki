# Android Studio

Android Studio における JavaSE7, JavaSE8 を使用する際に必要となる設定について説明しまのす。

- Android Studio 3.2.1 以降では、build.gradle (Module:App) に以下のブロックを追加することで、JavaSE8相当の構文を利用することができます。

  ```diff
  apply plugin: 'com.android.application'

  android {
    compileSdkVersion 27
    defaultConfig {
      ...
    }
    buildTypes {
      ...
    }
  + compileOptions {
  +   sourceCompatibility JavaVersion.VERSION_1_8
  +   targetCompatibility JavaVersion.VERSION_1_8
  + }
  }
  ```

# try-with-resources

JavaSE7 で [try-with-resource](https://docs.oracle.com/javase/jp/7/technotes/guides/language/try-with-resources.html) 構文が追加されました。
- Android では [SDK Version 19 以上で利用できます(in Revision 22.6 comments)](https://developer.android.com/studio/releases/sdk-tools)。

`try (...)`ブロック内でリソースを定義しておくと、例外発生時に tryブロックから抜ける前に(catchの前に) 自動的に確保したリソースの close() が呼ばれる事が保証されるため、スマートなコードになります。

JavaSE8 からは Stream API でも try-with-resource 構文が利用可能になりました。

> via: [【Java】try-with-resources構文について](https://www.task-notes.com/entry/20150504/1430708400)

```java
// before
InputStream is = null;

try {
  is = new InputStream();
  String tmp = "";
  // do task
} catch (IOException e) {
  e.printStackTrace();
} finally {
  try {
    if (is != null) {
      is.close();
    }
  } catch (IOException e) {
    e.printStackTrace();
  }
}
```

```java
// after
try (InputStream is = new InputStream(); String tmp = "";) {
  // do task
} catch (IOException e) {
  e.printStackTrace();
}
```

`try (...)` ブロックの中で変数宣言をせず、あるコンストラクタの結果を他のコンストラクタに与えると、リソースの開放漏れが発生するケースがあります。


> via: [Qiita try-with-resourcesでリソース解放されないパターン](https://qiita.com/nesheep5/items/6a68d862c5902e5994a4)

```java
// 例外発生時に開放漏れが発生する書き方
File file = new File("out.txt");

try (PrintWriter pw = new PrintWriter(new BufferedWriter(new FileWriter(file)));) {
  // do task
}
```

```java
// 例外発生時に開放漏れが発生しない望ましい書き方(個別に変数を用意する)
File file = new File("out.txt");

try (FileWriter    fw = new FileWriterWrapper(file);
    BufferedWriter bw = new BufferedWriterWrapper(fw);
    PrintWriter    pw = new PrintWriterWrapper(bw);) {
  // do task
}
```
