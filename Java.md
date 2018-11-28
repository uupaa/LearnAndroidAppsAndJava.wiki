

# try-with-resources

Java 7 で try-with-resource 構文が追加されました。この構文を利用すると、tryブロック内で例外が発生した際に、catchされる前に 自動的に close() が行われる事が保証されるため、よりスマートなコードになります。

> via: https://www.task-notes.com/entry/20150504/1430708400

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
