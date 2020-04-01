# VOD 보기

  - FFPlayer를 통해 VOD를 볼 수 있다.
  - 라이브 볼 때 사용하는 FFPlayer와 거의 같은 방식으로 사용한다.(자세한 설명 및 인터페이스는 '[라이브 보기](https://github.com/jocoos-dev/FlipFlopSDK-Android/wiki/%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%B3%B4%EA%B8%B0)' 항목을 참조한다.)
  - FFPlayer는 FlipFlop의 다음의 함수를 통해 얻어올 수 있다.

```
fun createPlayer(
    context: Context,
    video: Video,
    lifecycle: Lifecycle? = null
): FFPlayer?
```