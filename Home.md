# SDK 사용 방법을 위해 [FlipFlop](https://www.flipflop.tv/)의 Document 메뉴 참고

---
# Deprecated

# FlipFlop SDK for Android

FlipFlop SDK

## 소개

 - 라이브 커머스 FLIPFLOP SDK

## 요구사항

 - 최소 Android SDK 21 이상

## 설치전 필수 사항

 - 웹에서 회원가입을 한다: https://www.flipflop.tv
 - 로그인 후 애플리케이션을 생성한다.
 - 애플리케이션의 설정에서 App Key와 App Secret을 확인한다.(이후 SDK 초기화에 필요)

## SDK 사용을 위한 사전작업

### sdk 가져오기

 - 최상위 build.gradle에 다음 항목을 추가한다.
```
allprojects {
    repositories {
        maven { url 'https://jocoos2.jfrog.io/artifactory/default-maven-local/' }
    }
}
```
 - 프로젝트의 build.gradle에 다음 항목을 추가한다.
```
implementation('com.jocoos.flipflop:flipflop-core:0.11.10@aar') {
    transitive = true
}
implementation 'com.amazonaws:aws-android-sdk-s3:2.6.31' {
    transitive = true
}
```

### 권한 허용하기

```
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"/>
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="28"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.RECORD_AUDIO"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>

<uses-feature android:name="android.hardware.camera.autofocus"/>
```

### Amazon 관련 서비스가 동작할 수 있도록 아래의 내용을 AndroidManifest.xml에 추가한다.

```
<service
    android:name="com.amazonaws.mobileconnectors.s3.transferutility.TransferService"
    android:enabled="true"/>
```

### SDK 초기화

 - 대시보드에서 생성한 애플리케이션의 app key와 app secret을 사용하여 초기화를 한다.
 - Application instance의 onCreate()에서 호출해준다.

```kotlin
FlipFlop.initialize(appKey: String, appSecret: String)
```

 - 초기화 후 사용자 정보를 SDK에 넣어서 인증을 해준다.
 - 앱 시작시 또는 라이브 하거나 보기전에 호출해준다.
 - userId와 username은 필수이고, profilePhotoUrl은 선택이다.
 - userId는 숫자 또는 영문자만 입력 가능하고(a-zA-Z0-9), 특수문자는 사용할 수 없다.

```kotlin
val instance = FlipFlop.authorize(userId, username, profilePhotoUrl)
```

## 라이브 하기

1. 카메라 화면을 보기 위한 View 지정
- com.jocoos.flipflop.view.FFView 를 사용한다.

2. 라이브를 하기 위한 instance 생성하기

```kotlin
val streamer = instance.getStreamer()?.apply {
    listener = this@Activity // 송출 관련 리스너 연결
    prepare(context, view, FFStreamerConfig(videoBitrate = 3000 * 1024) // 송출 준비
}
```

- prepare의 세번째 parameter인 FFStreamerConfig를 통해 영상의 값을 조절할 수 있다 : width, height, videoBitrate, cameraPos 등등

3. 라이브 송출 시작하기

```kotlin
streamer.start(title, content)
```

4. 라이브 송출 중단하기
- 송출 중단 후 명시적으로 FLIPFLOP에 라이브가 중단되었음을 알려주어야 한다.
- 알려주지 않으면 지정된 시간(기본 10분)이 지나야 라이브가 끝난 것으로 처리된다.
```kotlin
streamer.reset() // 송출 중단
val videoKey = streamer.getVideoKey()
instance.stopVideo(videoKey)
```

5. 송출 관련 리스너
- FFStreamerListener
  - onPrepared : prepare가 정상적으로 이루어졌을 때 호출된다.
  - onStarted : 라이브 송출이 정상적으로 이루어졌을 때 호출된다.
  - onChatMessageReceived : 채팅 메시지가 들어오면 호출된다.
  - onStopped : 라이브 송출이 중단되었을 때 호출된다.
  - onError : 라이브 송출 중 에러가 발생했을 떄 호출된다.

6. 채팅 메시지
- 메시지 보내기
```kotlin
val message = "chat message"
streamer.sendMessage(message)
```
- 메시지 받기
  - FFStreamerListener의 onChatMessageReceived를 통해 들어온 메시지를 처리한다.
- 통계 정보
  - 동접자 수와 전체 참여자 수를 알 수 있다.
  - FFMessage의 participantCount와 totalWatchCount의 값을 통해 알 수 있다.

7. 부가 기능
- 카메라 전면/후면 전환 : switchCamera()
- 카메라 좌우 반전 : videoMirror(mirror: Boolean)
- 카메라 줌 : zoom(factor: Float)
- 카메라 포커스
  - 선택지점 포커스 : setPointOfInterest(x: Float, y: Float)
  - 오토 포커스 on/off : continuousAutoFocus
- 영상 필터 적용
  - 5가지 필터 사용 가능 : warm, dark, dramatic cool, vivid warm, vivid dark
  - setFilter(filterType: FFFilterType)
- 영상에 이미지 합성하기 : setOverlayImage(inputStream: InputStream? = null, scaleMode: FFScaleMode = FFScaleMode.NONE)
- audio 여부 : mute(on: Boolean)
- PIP 모드
  - 백그라운드에 이미지 적용. 카메라 영상은 화면에 작게
  - setBackground(bitmap: Bitmap? = null)
  - setBackgroundScaleMode(scaleMode: FFScaleMode)
  - setPipMode(enabled: Boolean, topPx: Int = 20, rightPx: Int = 20, pipRatio: Float = 0.2f)
- 비트레이트 변경
  - videoBitrateOnFly: Int
- adaptive video bitrate 설정
  - adaptiveBitrate: Boolean = true or false

8. 재시작

- 네트워크가 끊기거나 홈으로 이동하는 경우 송출이 중단된다. 이러한 경우 앱에서 재시작을 해주어야 한다.
- 네트워크가 끊긴 경우
  - retryStreaming 함수 호출
- 홈으로 나갔다 돌아오는 경우
  - reset 호출 후 instance 생성을 다시 한 후 start를 호출해준다.

9. 에러 처리
- onError의 FlipFlopException를 확인한다.

```kotlin
class FlipFlopException(val code: Int, message: String)
```

- code
  - 라이브 연결에 실패한 경우 : FFErrorCode.ERROR_LIVE_CONNECT
  - 채팅 연결에 실패한 경우 : FFErrorCode.ERROR_CHAT_CONNECT
  - 라이브 송출이 끊어진 경우 : FFErrorCode.ERROR_LIVE_SEND_FAIL

## 라이브 보기

1. 라이브를 보기 위한 View 지정
> com.jocoos.flipflop.view.FFView 를 사용한다.

2. 라이브를 보기 위한 instance를 생성한다.
```kotlin
val player = instance.createPlayer(context, video)
player.listener = this // 플레이어 관련 리스너를 연결한다.
player.prepare(context, view) // 라이브를 보여줄 View를 연결한다.
```
> video : 라이브 정보

3. 라이브를 볼 때 안드로이드 라이프 사이클에 맞게 관련 함수 호출을 해주어야 한다.
```kotlin
fun onStart() {
    player?.start()
}

fun onResume() {
    player?.resume()
}

fun onPause() {
    player?.pause()
}

fun onStop() {
    player?.stop()
}

fun onDestroy() {
    player?.reset()
}
```

4. FFPlayerListener

- onPrepared : prepare가 정상적으로 이루어졌을 때 호출됨
- onStarted : 라이브 플레이가 정상적으로 이루어졌을 때 호출됨
- onChatMessageReceived : 채팅 메시지가 들어오면 호출됨
- onChatStatReceived: 채팅 관련 통계 정보가 들어오면 호출됨
- onStopped : 라이브가 중단되었을 때 호출됨
- onError : 라이브 보는 중 에러가 발생했을 때 호출됨

## VOD 보기

1. VOD를 보기 위한 View 지정
- com.jocoos.flipflop.view.FFView 를 사용한다.

2. VOD를 보기 위한 instance를 생성한다.
```kotlin
val player = instance.createPlayer(context, video)
player.listener = this // 플레이어 관련 리스너를 연결한다.
player.prepare(context, view) // VOD를 보여줄 View를 연결한다.
```
- video : 라이브 정보

3. VOD를 볼 때 안드로이드 라이프 사이클에 맞게 관련 함수 호출을 해주어야 한다.
```kotlin
fun onStart() {
    player?.start()
}

fun onResume() {
    player?.resume()
}

fun onPause() {
    player?.pause()
}

fun onStop() {
    player?.stop()
}

fun onDestroy() {
    player?.reset()
}
```

4. FFPlayerListener

- onPrepared : prepare가 정상적으로 이루어졌을 때 호출됨
- onStarted : VOD가 정상적으로 플레이 되었을 때 호출됨
- onChatMessageReceived : 채팅 메시지가 들어오면 호출됨
- onChatStatReceived: 채팅 관련 통계 정보가 들어오면 호출됨
- onStopped : VOD가 중단되었을 때 호출됨
- onCompleted : VOD가 끝났을 때 호출됨
- onSeek : 영상 위치 이동시 호출됨
- onError : VOD 중 에러가 발생했을 때 호출됨
