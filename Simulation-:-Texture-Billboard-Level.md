# Texture Billboard Level

* [실행 영상](https://youtu.be/0wYTpOjF1k0)

***

Billboard 물체란 카메라가 바라보는 기준으로 물체가 정렬되어 있는 것을 뜻한다.

이를 위해서 Billboard 물체 자체의 World Matrix를 수정하여 그리는 방법이 있지만 이렇게 할 경우
비용이 꽤 많이 든다.

따라서 Billboard 객체를 그릴 때는 Geometry Shader 즉 기하 셰이더를 사용하는 것이 좋다.

기하 셰이더를 사용하게 되면 Billboard 객체의 위치(Position), 즉 점 1개로 그리는 것이 가능하다.

그렇게 모든 Billboard 객체의 위치를 한 곳에 저장(버퍼에 저장)한 후 그 버퍼를 통해서 그리게 되면 꽤 좋은 최적화가 될 것이다.

이 Simulation은 그렇게 그려지는 Billboard Texture를 보여준다.

***
Size조정 기능과, Billboard 객체의 위치 조정 기능, 그리고 Offset과 Tilling기능이 있다.
Offset기능은 Texture자체의 Offset을 설정하고, Tilling은 2, 2를 설정하게 되면 그림이 4개로 변하는 것을 확인할 수 있다.

![image](https://user-images.githubusercontent.com/34498116/185337343-803d8219-a89a-488c-bf70-9ca587b1a1bd.png)
![image](https://user-images.githubusercontent.com/34498116/185337637-eb2e212e-430c-4c46-b097-b8d33ca2b3b2.png)

그리고 Fix up vector 기능이 있는데, y축에 대해서는 (0, 1, 0)을 고정으로 한 Billboard로 설정하는 기능이다.
즉 나무와 같은 Billboard를 예로 들면 땅에 박혀서 Yaw 기준으로 회전만 하게 하고 싶을 때, 이 기능을 사용하면 된다.

***
번외 - 기하셰이더를 사용하여 그려지는 Billboard Texture들
![image](https://user-images.githubusercontent.com/34498116/185335139-91699439-e6bb-4082-a57d-07c49a515382.png)


