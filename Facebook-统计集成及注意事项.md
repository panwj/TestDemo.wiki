##集成方法

### 1
````java
在您的项目中，打开 <your_app> | Gradle Scripts | build.gradle (Project) 并添加以下代码到buildscript { repositories {}} 部分，以便从 Maven 中央存储库下载 SDK：
mavenCentral()
````