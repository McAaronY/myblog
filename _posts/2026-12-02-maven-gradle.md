---
title: Maven 与 Gradle 常用脚本命令手册
date: 2026-12-02 08:00 +0800
categories: [Build]
tags: [Maven, Gradle, Java]
mermaid: true
---

# Maven 与 Gradle 常用脚本命令手册

Maven 与 Gradle 都是 Java 的构建工具：Maven 用 XML 配置（`pom.xml`），Gradle 用 DSL（`build.gradle` / `build.gradle.kts`）。日常开发里真正用到的命令并不多，本文把高频命令按场景列出来，附上两个工具的对照关系。

## 一、安装与检查

### 1. 查看版本

```bash
# Maven
mvn -v

# Gradle（全局安装）
gradle -v

# Gradle Wrapper（推荐，不依赖全局安装）
./gradlew -v          # Linux / macOS
gradlew.bat -v        # Windows
```

`gradlew` 是项目自带的启动脚本，Gradle 官方推荐一律用它，保证每个人用同一个 Gradle 版本。Maven 没有等价物，团队统一版本靠 CI 配置或 `maven-wrapper` 插件。

### 2. 安装到本地

```bash
# Debian / Ubuntu
sudo apt update && sudo apt install -y maven openjdk-17-jdk

# macOS（Homebrew）
brew install maven
brew install --cask zulu@17        # 示例：17 系列 JDK

# Gradle 官方二进制（仅建议学习用，项目里用 wrapper）
sdk install gradle 8.11
```

### 3. 指定 JDK 版本

```bash
# Maven：通过 JAVA_HOME 或 -D 参数
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
mvn -v                     # 确认 Java version

# Gradle：通过 toolchain（build.gradle.kts 示例）
java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(17))
    }
}
```

## 二、构建与运行

### 1. 构建打包

```bash
# Maven：编译 + 测试 + 打包，产物在 target/
mvn clean package

# Gradle：编译 + 测试 + 打包，产物在 build/libs/
./gradlew clean build
```

两个工具都分「清理」和「打包」两个动作，`clean` 删掉上次构建产物，`build`/`package` 重新生成。

### 2. 跳过测试打包

```bash
# Maven
mvn clean package -DskipTests          # 跳过执行测试
mvn clean package -Dmaven.test.skip=true  # 不编译测试代码

# Gradle
./gradlew clean build -x test          # 排除 test 任务
./gradlew clean assemble               # 只打包，不跑测试
```

### 3. 常用构建参数对照

| 需求 | Maven | Gradle |
| --- | --- | --- |
| 跳过测试 | `-DskipTests` | `-x test` |
| 干净构建 | `clean package` | `clean build` |
| 只编译不打包 | `compile` | `compileJava` |
| 离线模式 | `-o` | `--offline` |
| 详细日志 | `-X` | `--info` / `--debug` |
| 强制联网更新依赖 | `-U` | `--refresh-dependencies` |
| 只跑单个测试类 | `-Dtest=UserServiceTest` | `--tests "com.example.UserServiceTest"` |
| 只跑单个方法 | `-Dtest=UserServiceTest#testLogin` | `--tests "com.example.UserServiceTest.testLogin"` |

### 4. 运行 Spring Boot 应用

```bash
# Maven：用插件启动
mvn spring-boot:run

# Gradle：用 bootRun 任务
./gradlew bootRun
```

## 三、依赖管理

### 1. 查看依赖树

```bash
# Maven
mvn dependency:tree

# Gradle
./gradlew dependencies --configuration runtimeClasspath
```

### 2. 排除传递依赖

```xml
<!-- Maven：pom.xml -->
<dependency>
    <groupId>com.example</groupId>
    <artifactId>library</artifactId>
    <version>1.0.0</version>
    <exclusions>
        <exclusion>
            <groupId>org.slf4j</groupId>
            <artifactId>slf4j-api</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```

```groovy
// Gradle：build.gradle
dependencies {
    implementation('com.example:library:1.0.0') {
        exclude group: 'org.slf4j', module: 'slf4j-api'
    }
}
```

### 3. 刷新依赖与清理缓存

```bash
# Maven
mvn dependency:purge-local-repository       # 清理本地仓库后重新下载
mvn -U clean package                       # 强制更新快照依赖

# Gradle
./gradlew clean build --refresh-dependencies
rm -rf ~/.gradle/caches                    # 清理全局缓存（谨慎）
```

## 四、测试

### 1. 运行测试

```bash
# Maven：只跑单元测试
mvn test

# Gradle：跑测试并生成报告（build/reports/tests/test）
./gradlew test
```

### 2. 指定测试范围

```bash
# Maven
mvn test -Dtest=UserServiceTest                # 单个类
mvn test -Dtest="**/*ServiceTest"             # 按通配符匹配
mvn test -DfailIfNoTests=false                # 找不到测试不报错

# Gradle
./gradlew test --tests "com.example.*ServiceTest"
./gradlew test --tests "com.example.UserServiceTest.testLogin"
```

### 3. 生成覆盖率报告

```bash
# Maven（JaCoCo）
mvn test jacoco:report
# 报告：target/site/jacoco/index.html

# Gradle（JaCoCo）
./gradlew test jacocoTestReport
# 报告：build/reports/jacoco/test/html/index.html
```

## 五、项目结构与配置文件

### 1. Maven 核心文件

| 文件 | 说明 |
| --- | --- |
| `pom.xml` | 项目配置：依赖、插件、版本 |
| `settings.xml` | 用户级配置：仓库镜像、代理 |
| `~/.m2/repository/` | 本地依赖仓库 |

```xml
<!-- pom.xml 骨架 -->
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>1.0.0-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
    </dependencies>
</project>
```

### 2. Gradle 核心文件

| 文件 | 说明 |
| --- | --- |
| `build.gradle` / `build.gradle.kts` | 构建配置 |
| `settings.gradle` | 项目名与模块定义 |
| `gradle.properties` | 全局属性，如 `org.gradle.jvmargs` |
| `~/.gradle/` | 全局缓存与配置 |

```groovy
// build.gradle（Groovy DSL）
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.0'
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}

java {
    toolchain {
        languageVersion = JavaVersion.VERSION_17
    }
}
```

## 六、日常组合命令

```bash
# 一键：清理缓存 → 构建 → 跑测试
mvn clean verify

# 只编译不执行测试（快速检查语法）
mvn compile -DskipTests

# Gradle 组合：构建 + 测试 + 报告
./gradlew clean build jacocoTestReport
```

```mermaid
flowchart LR
  A["写代码"] --> B["mvn compile / gradlew compileJava"]
  B --> C["mvn test / gradlew test"]
  C --> D["mvn package / gradlew build"]
  D --> E["target/*.jar 或 build/libs/*.jar"]
```

## 七、常见问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| `Could not resolve dependencies` | 仓库不可达或依赖版本不存在 | 检查 `settings.xml` 镜像与代理，`mvn -U` 强制更新 |
| `BUILD FAILURE` 但无明细 | 日志被截断 | 加 `-e` 看堆栈，`-X` 看调试信息 |
| Gradle 任务不存在 | 任务名写错 | `./gradlew tasks` 列出全部任务 |
| 依赖版本冲突 | 传递依赖拉进多个版本 | `mvn dependency:tree` / `./gradlew dependencies` 定位 |
| 本地仓库损坏 | 依赖下载中断 | 删掉对应目录重新构建，或 `dependency:purge-local-repository` |

> Gradle Wrapper 是保证团队版本一致的唯一手段，提交 `gradle/wrapper/` 目录与 `gradlew`，不要只提交 `build.gradle`。
{: .prompt-tip }