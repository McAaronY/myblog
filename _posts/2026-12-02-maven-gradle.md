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

### 3. 配置仓库镜像（国内加速）

默认仓库是 `repo.maven.apache.org`，国内访问经常超时。先配镜像，构建速度能差一个量级。

#### Maven：`settings.xml`

`settings.xml` 放在用户目录 `~/.m2/settings.xml`（不是项目里，团队共享镜像时才放项目根目录），写一个阿里云镜像：

```xml
<!-- ~/.m2/settings.xml -->
<settings>
    <mirrors>
        <mirror>
            <id>aliyunmaven</id>
            <name>阿里云 Maven 镜像</name>
            <url>https://maven.aliyun.com/repository/public</url>
            <mirrorOf>central</mirrorOf>
        </mirror>
    </mirrors>
</settings>
```

验证镜像是否生效：

```bash
mvn help:effective-settings | grep -A3 aliyun
```

常用镜像地址对照：

| 镜像 | 地址 | 说明 |
| --- | --- | --- |
| 阿里云 | `https://maven.aliyun.com/repository/public` | 国内最常用，覆盖 central |
| 华为云 | `https://repo.huaweicloud.com/repository/maven/` | 同步较完整 |
| 腾讯云 | `https://mirrors.cloud.tencent.com/nexus/repository/maven-public/` | 覆盖 central |
| Maven Central（官方） | `https://repo.maven.apache.org/maven2` | 默认，无需配置 |

#### Gradle：`init.gradle`

Gradle 的镜像配置放在 `~/.gradle/init.gradle`（全局）或项目根目录 `init.gradle`（只对当前项目生效）：

```groovy
// ~/.gradle/init.gradle
allprojects {
    repositories {
        maven { url 'https://maven.aliyun.com/repository/public' }
        maven { url 'https://maven.aliyun.com/repository/gradle-plugin' }
        mavenCentral()
    }
}
```

验证：

```bash
./gradlew dependencies --configuration runtimeClasspath
```

### 4. 指定 JDK 版本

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

## 五、代码检查与依赖漏洞扫描

先分清三类检查，工具和命令不同：

| 检查类型 | 查什么 | 典型工具 |
| --- | --- | --- |
| 代码质量 | 空指针风险、资源未关闭、未使用变量、复杂度过高 | Checkstyle、SpotBugs、ErrorProne、PMD |
| 代码风格 | 缩进、命名、import 顺序 | Checkstyle、Spotless、google-java-format |
| 依赖漏洞 | 依赖包存在已知 CVE | OWASP Dependency-Check、Snyk、Dependabot |

### 1. Maven：Checkstyle + SpotBugs

在 `pom.xml` 里声明插件，构建时自动执行：

```xml
<build>
    <plugins>
        <!-- 代码风格检查 -->
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-checkstyle-plugin</artifactId>
            <version>3.6.0</version>
            <configuration>
                <configLocation>checkstyle.xml</configLocation>
            </configuration>
            <executions>
                <execution>
                    <id>checkstyle</id>
                    <phase>verify</phase>
                    <goals><goal>check</goal></goals>
                </execution>
            </executions>
        </plugin>

        <!-- 字节码级缺陷检测（空指针、资源泄漏、线程问题） -->
        <plugin>
            <groupId>com.github.spotbugs</groupId>
            <artifactId>spotbugs-maven-plugin</artifactId>
            <version>4.8.6.0</version>
            <executions>
                <execution>
                    <phase>verify</phase>
                    <goals><goal>check</goal></goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

单独运行（不绑定生命周期时）：

```bash
mvn checkstyle:check        # 报告：target/checkstyle-result.xml
mvn spotbugs:check          # 报告：target/spotbugsXml.xml
mvn verify                  # 上面两个都绑定到 verify 阶段，一起跑
```

### 2. Gradle：checkstyle + spotbugs + spotless

```groovy
// build.gradle
plugins {
    id 'java'
    id 'checkstyle'          // 内置插件
    id 'com.github.spotbugs' version '6.0.15'
    id 'com.diffplug.spotless' version '6.25.0'
}

checkstyle {
    toolVersion = '10.17.0'
    configFile = file('config/checkstyle/checkstyle.xml')
    ignoreFailures = false    // 有违规就让构建失败
}

spotbugs {
    toolVersion = '4.8.6'
    ignoreFailures = false
}

spotless {
    java {
        googleJavaFormat('1.17.0')   // 自动格式化
    }
}
```

```bash
./gradlew checkstyleMain checkstyleTest   # 报告：build/reports/checkstyle/
./gradlew spotbugsMain spotbugsTest       # 报告：build/reports/spotbugs/
./gradlew spotlessCheck                   # 只检查不改
./gradlew spotlessApply                   # 自动格式化
./gradlew check                           # checkstyle + spotbugs + 测试一起跑
```

### 3. 依赖漏洞扫描

#### Maven：OWASP Dependency-Check

```xml
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>10.0.2</version>
    <configuration>
        <failBuildOnCVSS>7</failBuildOnCVSS>   <!-- CVSS >= 7 的漏洞让构建失败 -->
    </configuration>
</plugin>
```

```bash
mvn dependency-check:check
# 报告：target/dependency-check-report.html
```

首次运行会下载 NVD 数据库（约 1 GB），之后增量更新。

#### Gradle：dependency-check

```groovy
plugins {
    id 'org.owasp.dependencycheck' version '10.0.2'
}

dependencyCheck {
    failBuildOnCVSS = 7
    analyzers {
        ossIndex.enabled = true
    }
}
```

```bash
./gradlew dependencyCheckAnalyze
# 报告：build/reports/dependency-check-report.html
```

#### 轻量替代：`mvn versions` 与人工核对

没有扫描工具时，先看依赖有没有旧版本：

```bash
# Maven：列出可升级的依赖版本
mvn versions:display-dependency-updates

# Gradle：看依赖树里同名不同版本
./gradlew dependencies --configuration runtimeClasspath | grep -i conflict
```

### 4. 常见问题与处理

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| Checkstyle 大量误报 | 规则与团队规范不匹配 | 用 `checkstyle.xml` 自定义规则，或 `ignoreFailures` 先放行 |
| SpotBugs 报告太多 | 误报率较高 | 按规则逐个确认，确认误报后在 `findbugs-exclude.xml` 里排除 |
| Dependency-Check 下载失败 | NVD 站点被墙 | 配置 `nvdApiKey`，或先跑一次更新数据库 |
| Gradle `check` 任务不存在 | 没应用 `checkstyle` 插件 | `plugins` 块里加 `id 'checkstyle'` |
| 修复漏洞后构建变慢 | 扫描每次都联网查数据库 | 只在 CI 里跑扫描，本地 `check` 不跑 |

> 漏洞扫描要放在 CI 里跑，不要每次本地构建都跑：首次下载 NVD 数据库约 1 GB，增量更新也要几十秒，本地 `check` 只跑 Checkstyle 和 SpotBugs 即可。
{: .prompt-tip }

## 六、创建项目

### 1. Maven：archetype 生成

`maven-archetype-quickstart` 是官方默认模板，生成一个带 `App.java` 和测试的最小工程：

```bash
# 交互式：按提示填写 groupId、artifactId、version
mvn archetype:generate \
  -DgroupId=com.example \
  -DartifactId=demo-app \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DarchetypeVersion=1.5

cd demo-app
mvn test
mvn package
java -jar target/demo-app-1.0-SNAPSHOT.jar
```

指定 JDK 版本的模板用 `quickstart` 的 `1.5` 以上版本即可，Java 版本在 `pom.xml` 里改 `maven.compiler.source` / `target`：

```xml
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
</properties>
```

### 2. Gradle：init 生成

```bash
# Java 应用（application 插件，提供 run 任务）
./gradlew init --type java-application --project-name demo-app --package com.example

# Java 库（纯 jar，不带主类）
./gradlew init --type java-library --project-name demo-lib

# 查看所有模板
./gradlew init --list-types
```

生成后结构：

```text
demo-app/
├── app/                 # Java 应用模块
│   ├── src/main/java/
│   ├── src/test/java/
│   └── build.gradle
├── build.gradle
├── settings.gradle
├── gradlew              # Wrapper 脚本
└── gradle/wrapper/      # 锁定 Gradle 版本
```

### 3. Spring Initializr

Spring Boot 项目推荐用 [start.spring.io](https://start.spring.io/) 或 CLI 工具生成骨架，比手写依赖省事：

```bash
# Spring Boot CLI（需先安装 spring boot cli）
spring init --dependencies=web,data-jpa demo-app

# 或命令行直接生成
curl https://start.spring.io/starter.zip \
  -d dependencies=web,data-jpa \
  -d build=maven -d type=maven-project -d language=java -d bootVersion=3.3.0 \
  -o demo-app.zip && unzip demo-app.zip -d demo-app
```

## 七、多模块项目

多模块 = 一个父工程管多个子工程，子工程之间可以互相依赖。

```mermaid
flowchart TB
  P["父工程 pom.xml / build.gradle"] --> C1["common（公共工具）"]
  P --> C2["service（业务逻辑）"]
  P --> C3["web（启动入口）"]
  C2 --> C1
  C3 --> C2
```

### 1. Maven：父 POM + 子模块

父工程 `pom.xml`（`packaging` 设为 `pom`，只做管理不打包）：

```xml
<project>
    <modelVersion>4.0.0</modelVersion>
    <groupId>com.example</groupId>
    <artifactId>parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <modules>
        <module>common</module>
        <module>service</module>
        <module>web</module>
    </modules>

    <properties>
        <java.version>17</java.version>
        <spring-boot.version>3.3.0</spring-boot.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <!-- 统一版本，子模块只写 groupId + artifactId -->
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
</project>
```

子模块 `service/pom.xml` 通过 `parent` 继承父工程：

```xml
<parent>
    <groupId>com.example</groupId>
    <artifactId>parent</artifactId>
    <version>1.0.0-SNAPSHOT</version>
</parent>
<artifactId>service</artifactId>

<dependencies>
    <dependency>
        <groupId>com.example</groupId>
        <artifactId>common</artifactId>
        <version>${project.version}</version>
    </dependency>
</dependencies>
```

### 2. Gradle：settings.gradle + 子项目

`settings.gradle` 声明模块：

```groovy
rootProject.name = 'parent'
include 'common', 'service', 'web'
```

子模块 `service/build.gradle` 声明对 `common` 的依赖：

```groovy
dependencies {
    implementation project(':common')
}
```

根工程 `build.gradle` 用 `allprojects` 统一配置（Java 版本、仓库）：

```groovy
allprojects {
    group = 'com.example'
    version = '1.0.0-SNAPSHOT'

    repositories {
        mavenCentral()
    }
}

subprojects {
    apply plugin: 'java'
    java {
        toolchain {
            languageVersion = JavaVersion.VERSION_17
        }
    }
}
```

### 3. 多模块构建命令

```bash
# Maven：构建全部，顺序由依赖决定
mvn clean package

# 只构建某个模块及其依赖
mvn -pl web -am clean package     # -pl 指定模块，-am 同时构建它依赖的模块

# 只构建某个模块，不构建依赖（依赖需已发布到本地仓库）
mvn -pl web clean package

# Gradle：构建全部
./gradlew clean build

# 只构建某个模块
./gradlew :web:build
./gradlew :web:build :service:test   # 多个任务一次跑
```

> 多模块的依赖方向必须单向：`web → service → common`。循环依赖在构建时就会报错，不要用「互相引用」绕过去。
{: .prompt-warning }

## 八、插件

插件是构建能力的扩展：编译、打包、测试、代码检查都靠插件。

### 1. Maven 插件

常用插件及默认绑定：

| 插件 | 作用 | 常用命令 |
| --- | --- | --- |
| `maven-compiler-plugin` | 编译源码 | `mvn compiler:compile` |
| `maven-surefire-plugin` | 跑单元测试 | `mvn test` |
| `maven-jar-plugin` | 打 jar 包 | `mvn jar:jar` |
| `maven-install-plugin` | 安装到本地仓库 | `mvn install` |
| `maven-deploy-plugin` | 部署到远程仓库 | `mvn deploy` |
| `spring-boot-maven-plugin` | 打可执行 jar、启动 | `mvn spring-boot:run` |
| `maven-dependency-plugin` | 依赖树、排除 | `mvn dependency:tree` |
| `maven-site-plugin` | 生成项目文档站点 | `mvn site` |

在 `pom.xml` 里声明插件版本：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.13.0</version>
            <configuration>
                <release>17</release>
            </configuration>
        </plugin>
    </plugins>
</build>
```

### 2. Gradle 插件

```groovy
// build.gradle：plugins 块声明插件，version 写在 id 后面
plugins {
    id 'java'
    id 'org.springframework.boot' version '3.3.0'
    id 'io.spring.dependency-management' version '1.1.4'
    id 'jacoco'                       // 覆盖率
}
```

Gradle 插件的常见区别：

| 插件 | 作用 |
| --- | --- |
| `java` | 编译、测试、打包为 jar |
| `java-library` | 构建可被其他项目依赖的库 |
| `application` | 提供 `run` 任务，生成可执行应用 |
| `org.springframework.boot` | 打可执行 jar、`bootRun` 任务 |
| `jacoco` | 测试覆盖率报告 |
| `checkstyle` / `spotless` | 代码风格检查与自动格式化 |

### 3. 插件版本管理

- **Maven**：版本写在 `<pluginManagement>` 或插件本体里，团队统一版本靠父 POM 继承。
- **Gradle**：用 `buildscript` 或 `plugins` 块声明；多模块统一版本可用 `dependencyManagement` 插件或 `versions` catalog：

```toml
# gradle/libs.versions.toml：版本集中管理
[versions]
spring-boot = "3.3.0"

[libraries]
spring-boot-starter-web = { module = "org.springframework.boot:spring-boot-starter-web", version.ref = "spring-boot" }
```

## 九、项目结构与配置文件

### 1. Maven 核心文件

| 文件 | 说明 |
| --- | --- |
| `pom.xml` | 项目配置：依赖、插件、版本 |
| `settings.xml` | 用户级配置：仓库镜像、代理，放在 `~/.m2/settings.xml` |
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
| `~/.gradle/init.gradle` | 全局镜像配置，见第一节 |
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

## 十、日常组合命令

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

## 十一、常见错误排查

错误分两类：**依赖下载类**（仓库不可达、版本不存在、本地仓库损坏）和**构建执行类**（编译失败、任务不存在、版本冲突、内存不足）。先分清再查。

### 1. Maven 常见错误

| 错误信息 | 含义 | 排查与处理 |
| --- | --- | --- |
| `Could not resolve dependencies` | 依赖下载失败或版本不存在 | 检查 `settings.xml` 镜像、`mvn -U` 强制更新；确认版本在仓库里 |
| `Non-resolvable parent POM` | 父 POM 找不到 | 检查父工程的 `groupId` / `artifactId` / `version` 是否与父工程一致 |
| `BUILD FAILURE` 但无明细 | 日志被截断 | 加 `-e` 看堆栈，`-X` 看调试信息 |
| `The plugin ... does not exist` | 插件未下载 | `mvn -U` 强制更新，或删掉 `~/.m2/repository` 里对应目录重试 |
| `No plugin found for prefix` | 插件前缀未解析 | 换成全限定名，如 `org.apache.maven.plugins:maven-clean-plugin:clean` |
| `There are test failures` | 测试失败 | 看 `target/surefire-reports/*.txt`，`mvn test -Dtest=类名` 单独重跑 |
| `OutOfMemoryError: Java heap space` | 堆内存不足 | `MAVEN_OPTS="-Xmx2g" mvn ...`，或在 `~/.mavenrc` 里设置 |
| `java.lang.NoClassDefFoundError` | 运行时缺类 | 构建期 `mvn dependency:tree` 看依赖是否被 `provided` / `test` 作用域过滤 |
| `BUILD FAILURE` 且 `ERROR: COMPILATION ERROR` | 源码编译错误 | 看错误行号，常见是 JDK 版本与 `maven.compiler.source` 不一致 |
| `The project ... has 1 error` | POM 语法错误 | `xmllint` 校验或用 IDE 打开定位未闭合标签 |

### 2. Gradle 常见错误

| 错误信息 | 含义 | 排查与处理 |
| --- | --- | --- |
| `Could not resolve ...` | 依赖下载失败 | 检查 `~/.gradle/init.gradle` 镜像，`./gradlew --refresh-dependencies` |
| `Task 'xxx' not found in root project` | 任务名写错或插件未应用 | `./gradlew tasks` 列出全部任务；确认 `plugins` 块里有对应插件 |
| `Plugin [id: 'xxx'] was not found` | 插件未下载或版本不存在 | 检查网络与镜像，确认 `plugins` 块里版本号写法正确 |
| `Execution failed for task ':compileJava'` | 编译失败 | 看 `> Compilation failed` 后面的具体行号 |
| `Caused by: java.lang.OutOfMemoryError` | Gradle 守护进程内存不足 | `gradle.properties` 里设 `org.gradle.jvmargs=-Xmx2g` |
| `Unsupported class file major version` | JDK 版本与源码版本不匹配 | 统一 `toolchain` 的 `languageVersion`，或切换 `JAVA_HOME` |
| `A problem occurred evaluating root project` | `build.gradle` 语法错误 | 看报错行号，常见是括号未闭合 |
| `Could not determine the dependencies` | 依赖配置错误 | 检查 `dependencies` 块里坐标格式 `group:artifact:version` |
| `BUILD FAILED in Xs` 且无明细 | 日志被截断 | 加 `--info` 看详细日志，`--stacktrace` 看堆栈 |
| `Gradle build daemon disappeared` | 守护进程崩溃 | `./gradlew --stop` 重启，或删掉 `~/.gradle/daemon/` |

### 3. 通用排查步骤

```bash
# 1. 先看完整堆栈，再决定动哪一层
mvn -e clean package
./gradlew --stacktrace build

# 2. 干净重来：清产物 + 清缓存
mvn clean
rm -rf ~/.m2/repository/你的依赖路径

./gradlew clean
rm -rf ~/.gradle/caches

# 3. 确认环境版本
mvn -v
./gradlew -v
```

### 4. 依赖冲突的定位方法

```bash
# Maven：看依赖树里同名不同版本
mvn dependency:tree | grep -i "artifactId"

# Gradle：看冲突提示
./gradlew dependencies --configuration runtimeClasspath | grep -i conflict

# 强制统一版本（Maven）：在 dependencyManagement 里写死版本
```

## 十二、日常速查表

### 1. Maven 高频命令速查

| 场景 | 命令 |
| --- | --- |
| 干净构建 | `mvn clean package` |
| 跳过测试 | `mvn clean package -DskipTests` |
| 只编译 | `mvn compile` |
| 运行测试 | `mvn test` |
| 单个测试类 | `mvn test -Dtest=UserServiceTest` |
| 安装到本地仓库 | `mvn install` |
| 依赖树 | `mvn dependency:tree` |
| 强制更新依赖 | `mvn -U clean package` |
| 离线构建 | `mvn -o clean package` |
| 调试日志 | `mvn -X clean package` |

### 2. Gradle 高频命令速查

| 场景 | 命令 |
| --- | --- |
| 干净构建 | `./gradlew clean build` |
| 跳过测试 | `./gradlew clean build -x test` |
| 只编译 | `./gradlew compileJava` |
| 运行测试 | `./gradlew test` |
| 单个测试 | `./gradlew test --tests "com.example.UserServiceTest.testLogin"` |
| 列出任务 | `./gradlew tasks` |
| 依赖树 | `./gradlew dependencies --configuration runtimeClasspath` |
| 离线构建 | `./gradlew --offline build` |
| 详细日志 | `./gradlew --info build` |
| 堆栈追踪 | `./gradlew --stacktrace build` |

### 3. 其他常见问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| 本地仓库损坏 | 依赖下载中断 | 删掉对应目录重新构建，或 `dependency:purge-local-repository` |
| 多模块循环依赖 | 模块互相引用 | 拆出公共模块，依赖只走单向 |
| `archetype:generate` 交互卡住 | 等待输入 | 用 `-D` 参数一次性传齐 groupId、artifactId、version |
| Checkstyle 大量误报 | 规则与团队规范不匹配 | 自定义 `checkstyle.xml`，或先用 `ignoreFailures` 放行 |
| Dependency-Check 下载失败 | NVD 站点被墙 | 配置 `nvdApiKey`，或先跑一次更新数据库 |
| 漏洞扫描拖慢本地构建 | 每次联网查 NVD 数据库 | 扫描只放 CI，本地 `check` 只跑 Checkstyle / SpotBugs |

> Gradle Wrapper 是保证团队版本一致的唯一手段，提交 `gradle/wrapper/` 目录与 `gradlew`，不要只提交 `build.gradle`。
{: .prompt-tip }