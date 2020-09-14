# FlipFlop SDK for Android

FlipFlop SDK

## 소개

 - 라이브 커머스 SDK
 - 빠르고 편하게 자사 서비스에 동영상 관련 기능을 추가할 수 있도록 해준다.

## 설치

 - 최상위 build.gradle에 다음 항목을 추가한다.
```
allprojects {
    repositories {
        maven { url 'https://dl.bintray.com/jocoos/flipflop/' }
    }
}
```
 - 프로젝트의 build.gradle에 다음 항목을 추가한다.
```
implementation('com.jocoos.flipflop:flipflop-core:0.7.35@aar') {
    transitive = true
}
```

## 사용방법

1. AndroidManifest.xml에 아래의 내용을 추가하여 권한이 허용되도록 한다.

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

2. Amazon 관련 서비스가 동작할 수 있도록 아래의 내용을 AndroidManifest.xml에 추가한다.

```
<service
    android:name="com.amazonaws.mobileconnectors.s3.transferutility.TransferService"
    android:enabled="true"/>
```

3. SDK 초기화

 - 웹에서 회원가입 후 생성된 client id와 client secret을 사용하여 SDK 초기화를 한다.
 - Application instance의 onCreate()에서 호출하는 것을 추천한다.

```
fun FlipFlop.initialize(clientId: String, clientSecret: String)
```

4. 사용자 인증

 - FlipFlop SDK를 사용하려면 위의 초기화 후 사용자 정보를 SDK에 넣어서 인증을 해주어야 한다.
 - 여기서 얻은 FlipFlop instance를 사용해서 SDK가 제공하는 기능을 사용하게 된다.
 - userId와 username은 필수이고 비어 있어서도 안된다.
 - profileUrl은 선택이다.

```
suspend fun authorize(userId: String, username: String, profileUrl: String? = null): FFResult<FlipFlop, FlipFlopException>
```

5. 마무리

 - SDK에서 제공하는 기능을 사용하는 앱을 개발한다.
