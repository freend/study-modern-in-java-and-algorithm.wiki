오늘 알고리즘을 풀려고 하니 갑자기 Intellij에서 output file을 지워야 한다고 한다.
그 부분에 대해서는 하나도 모르고 있었는데..

그러다 synchronize directory... 가 발생하고 진행이 안되고 있었다. 이게 문제가 IntelliJ 모든 프로젝트에 Run이 안된다는 문제가 있었다.

endless indexing loop - how can i work around this? 이런 이슈에

I think you need to invalidate caches and restart intellij again : File -> Invalidate Caches / Restart -> Invalidate and Restart.

이렇게 하라고... 처음엔 맞지 않겠지 했지만 속는 셈 치고 하니 바로 되었다.

[링크](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206806115-endless-indexing-loop-how-can-i-work-around-this-)