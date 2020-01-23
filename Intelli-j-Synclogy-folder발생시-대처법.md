오늘 알고리즘을 풀려고 하니 갑자기 Intellij에서 output file을 지워야 한다고 한다.
그 부분에 대해서는 하나도 모르고 있었는데..

그래서 빌드를 해놓고 있다. 꽤 시간이 오래 걸린다. 
알고리즘 부분은 테스트만 하고 빌드할 일이 없으니 하질 않았다.
그런데 이게 다른 프로젝트에도 영향을 준다. 따라서 아무리 테스트만 쓰는 프로젝트라도 가끔 빌드를 해줘라.
결국 위의 방법으로 하다 끝이 안나서 찾아본 결과

endless indexing loop - how can i work around this? 이런 이슈에

I think you need to invalidate caches and restart intellij again : File -> Invalidate Caches / Restart -> Invalidate and Restart.

이렇게 하라고... 처음엔 맞지 않겠지 했지만 속는 셈 치고 하니 바로 되었다.

[링크](https://intellij-support.jetbrains.com/hc/en-us/community/posts/206806115-endless-indexing-loop-how-can-i-work-around-this-)