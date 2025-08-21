# 최신버전
- 1.0.7
- Target sdk version 35 지원

# 지원 환경
- Gradle Plugin 4.1.3 이상
- minSdkVersion 23 이상

# build.gradle 설정

build.gradle 파일에 아래의 내용을 추가합니다.

(Project script)
<pre><code>allprojects {
    repositories {
        ...
        maven {
            url "https://nexus.adbc.io/repository/StampSDK_AOS/"
        }
    }
}</code></pre>

(Module script)
<pre><code>dependencies {
    implementation 'com.adbc.stampsdk:stamp_sdk:1.0.7'
}</code></pre>

# Proguard 설정

<pre>-dontwarn com.adbc.stampsdk.** 
-keep class com.adbc.stampsdk.** { *; }</pre>

# StampSDK 사용법

### SDK 초기화

앱 실행 시 아래의 코드를 1회 호출하여 SDK 를 초기화합니다.

<pre>@ Params
- Context context
- String mKey (발급받은 mKey)
- String mcKey (발급받은 mcKey)
- String userId (매체에서 가입한 사용자의 ID)</pre>

<pre>StampSDK.init(context, "mKey", "mcKey", "userID");</pre>

### Stamp 실행

필요한 시점에 호출하여 Stamp 페이지를 노출합니다.

<pre>StampSDK.showStampActivity(context);</pre>
