Android Studio について理解を深めるには、以下のドキュメントを参照してください。

- [Android Studio](https://developer.android.com/studio/intro/)について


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
