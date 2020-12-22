# FFAVPlayer
A media player for Android based on Flipflop sdk

## 요구사항
* Android API 21 이상
* Kotlin

## 설치
### 최상위 build.gradle에 다음 항목을 추가한다.
    allprojects {
        repositories {
            maven { url 'https://jitpack.io' }
            maven { url 'https://dl.bintray.com/jocoos/flipflop/' }
        }
    }
### 프로젝트의 build.gradle에 다음 항목을 추가한다.
    implementation('com.jocoos.flipflop:flipflop-core:0.7.40@aar') {
        transitive = true
    }

## 사용법
### 라이브러리 초기화

https://wwww.flipflop.tv 에서 발급받은 appKey 와 appSecret을 입력해주세요. Application instance의 onCreate()에서 호출하는 것을 추천합니다.

```kotlin
// Initialize SDK
fun FlipFlop.initialize(appKey: String, appSecret: String)
```

### 라이브러리 인증

중복되지 않은 userId를 입력하세요. 
username과 profileUrl은 선택사항입니다. 
인증에 성공하게 되면 사용할 수 있는 라이브러리 인스턴스를 반환합니다. 

```kotlin
suspend fun FlipFlop.authorize(userId: String, username: String, profileUrl: String? = null): FFResult<FlipFlop, FlipFlopException>
```

### 비디오 재생
prepare 함수를 호출해준다. view는 FFView(com.jocoos.flipflop.view.FFView)를 넣어준다.
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    val player = flipFlopInstance.getAVPlayer(context, "media data source url").apply {
    listener = this@Activity
    prepare(this@Activity, view)
}
```

### Lifecycle
라이프 싸이클에 맞게 아래의 함수를 호출해 주어야 한다.
(이 작업을 간단하게 하고 싶으면 샘플 앱의 FFAVPlayerLifecycleWrapper를 참고한다.)
```kotlin
fun onStart() {
        player.onStart()
    }

fun onResume() {
    player.onResume()
}

fun onPause() {
    player.onPause()
}

fun onStop() {
    player.onStop()
}

fun onDestroy() {
    player.onDestroy()
}
```

### Player Listener
```kotlin
interface FFAVPlayerListener {
    fun onPrepared(player: FFAVPlayer)
    fun onStarted(player: FFAVPlayer)
    fun onStopped(player: FFAVPlayer)
    fun onCompleted(player: FFAVPlayer)
    fun onSeek(player: FFAVPlayer, positionMs: Long)
    fun onBuffering(player: FFAVPlayer)
    fun onError(player: FFAVPlayer, error: FlipFlopException)
}
```

### 음소거
default false
```kotlin
player.setMute(true) 
```

### 비디오 반복
default true
```kotlin
player.repeat = true
```

### 비디오 총 재생시간
초단위
```kotlin
val duration = player.duration
```

### 일시 정지 및 다시 재생
```kotlin
// 일시정지
player.play(false)
// 다시 재생
player.play(true)
```

### 검색
플레이어 seek
```kotlin
player.seekTo(1000) // 1초 재생시간으로 seek
```
