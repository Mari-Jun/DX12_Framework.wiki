# G-Buffer Level

* [실행 영상](https://youtu.be/dSnNIYz0rLg)

***

G-Buffer는 지연 쉐이딩(Deferred Shading)에 사용한다.

지연 쉐이딩이란 조명 계산을 먼저(Forward Shading) 하지 않고 나중에 장면을 다 그린 후 조명 처리를 하는 것을 말한다.

이렇게 지연 쉐이딩을 하게 되면 물체가 많고 조명이 많은 Level에서 프레임 향상을 이끌어 낼 수 있다.

물체가 많은 레벨에서 조명 계산을 Forward로 하게 된다면 각 물체를 그릴 때, Pixel Shader에서 조명 계산을 하게 된다.

하지만 이 물체가 그려지고 난 후, 이 물체 앞에 또 Object가 그려지게 된다면 같은 Pixel에 조명 계산을 여러 번 하게 된다.

이런 것들이 모여서 보여지는 Pixel보다 더 많은 계산을 하게 된다.

***

지연 쉐이딩을 하기 위해서는 Multi Render Target이 필요하다. 대표적으로 Color, Normal, Depth값을 저장하게 된다.

이 정보들을 통해 모든 Level의 객체가 그려지고 난 후, 마지막 한번만 모든 픽셀에 조명 처리를 하게 된다면 매우 큰 효과를 볼 수 있다.

![image](https://user-images.githubusercontent.com/34498116/185292098-75d5a9ba-6796-4891-a171-2b6185467d8d.png)

***
조명 처리를 하기 전 각 Color Render Target에 그려진 장면
![image](https://user-images.githubusercontent.com/34498116/185294632-c7ecc933-0183-4003-ad0b-83a9c1b4474b.png)

지연 조명 처리를 하고 난 후의 장면 (이전 장면 후, 명령 실행)
![image](https://user-images.githubusercontent.com/34498116/185294740-2e489264-8662-4fc8-8ef7-d6550948cf63.png)

