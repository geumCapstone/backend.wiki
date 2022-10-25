배치 프로세스를 만들면서 아래와 같은 문제에 정착했다.
%3d -> = (equal), %253D --> = (equal)

이는 자바의 String에서 인코딩, 디코딩을 하는 문제로 아래와 같이 해결하면 된다.

`UriComponentBuilder` -> `UriComponents`

참고 : https://blog.naver.com/PostView.naver?blogId=aservmz&logNo=222322019981&parentCategoryNo=&categoryNo=&viewDate=&isShowPopularPosts=false&from=postView