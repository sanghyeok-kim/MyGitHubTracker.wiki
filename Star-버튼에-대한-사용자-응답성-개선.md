### 관련 커밋
- [refactor: StarringButtonDidTap에 대한 사용자 응답성 개선](https://github.com/sanghyeok-kim/MyGitHubTracker/commit/5bb4c4d31adb89a738116f00dc9415cbf8733aea)

<br>

### 기존 방식
1. 버튼 탭
2. Repository 정보 요청(Repository Owner Name, Repository Name)
3. OwnerName과 Name을 쿼리 파라미터로 해당 Repository가 User에 의해 Star 되었는지 여부 확인
4. Star 여부에 따라 토글 (이미 Star 되어있는 경우엔 Unstar, Star 되어있지 않은 경우엔 Star)
5. 화면의 StarMark Image 토글 여부를 갱신
6. 갱신된 StarCount 값을 서버에 요청
7. 화면의 StarCount 값을 갱신

https://user-images.githubusercontent.com/57667738/231916294-cf68f8b2-759f-4cb8-a58b-582c30ab506a.mp4

<br>

→ Star 토글에 대한 서버 요청과 응답 결과를 받은 뒤, 이후 갱신된 StarCount에 대한 서버 요청과 응답을 받아 화면을 갱신합니다  
→ 즉, 2번에 걸친 서버 요청과 응답을 통해 결과를 화면에 나타냅니다. 따라서 사용자 응답성 저하되는 문제가 있습니다.

<br>
<br>

### 개선된 방식

1. 일단 사용자가 버튼을 탭하면 곧바로 화면을 갱신 (StarMark Image 토글, StarCount 증감)
2. 이후 서버에 Star 토글 여부와 StarCount값 요청
3. 서버에서 반환된 값이 사용자에게 보여준 것과 같다면 그대로 끝, 그렇지 않다면 서버 값으로 다시 갱신

https://user-images.githubusercontent.com/57667738/231916921-c8dbbc0c-32ee-4ec6-a627-16c7710611aa.mp4

→ 일단 사용자에게는 즉각적인 피드백으로 화면을 갱신해주므로, 사용자 응답성을 개선할 수 있습니다.

<br>

https://user-images.githubusercontent.com/57667738/231917158-3afa78a2-6e71-48b8-af46-93bcd4dfdddd.mp4

→ 만약 이후에 서버로부터 도착한 값이 사용자에게 즉각적으로 보여준 값과 다를 경우에만, 서버의 값으로 화면을 다시 갱신합니다.



