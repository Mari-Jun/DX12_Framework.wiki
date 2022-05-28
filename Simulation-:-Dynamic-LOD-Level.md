# Dynamic LOD Level

* [실행 영상](https://www.youtube.com/watch?v=5yt_oEIlk-w)

***

이번 Level에서 사용되는 Mesh는 아래의 그림과 같다.

![제목 없음-1 (1)](https://user-images.githubusercontent.com/34498116/170822168-6e00ed28-cde9-4bc3-bbc0-eb8a0d4768b2.png)

첫 번째 Mesh인 LOD0의 삼각형 수는 6,395개, 정점 수는 19,185개이다. 

만약 이 Mesh가 화면 상에 1,000개가 그려지는데 보이는 크기와 관계 없이 모두 LOD0 Mesh를 쓰게 되면 어떨까?

물론 현재 GPU에서는 1,000개 정도야 무리 없이 그리겠지만 여간 비효율적인 것이 아니다.

따라서 화면 상에 작게 보이면, 형체가 비슷하되 정점의 수가 낮은 Mesh를 써서 GPU의 부담을 줄이는 것이 좋을 것이다.

***

프레임워크는 LOD Mesh가 존재한다면 자동으로 내부에서 적절한 값을 부여하여 LOD를 조절한다.

![image](https://user-images.githubusercontent.com/34498116/170822515-266fb0df-6dc3-4464-9f22-cf9169aad527.png)
![image](https://user-images.githubusercontent.com/34498116/170822547-fe45cf04-e3ae-4796-b2cc-f5d47d285594.png)

캡처화면과 같이 Mesh가 가까이 있는 경우 LOD0를 선택되었고, 멀리 있는 경우 LOD3이 선택된 모습을 확인할 수 있다.




