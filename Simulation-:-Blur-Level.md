# Blur Level

* [실행 영상](https://youtu.be/jlBI424e8K0)

***

Blur를 사용하게 되면 장면을 흐리게 만들 수 있다.

Blur효과는 DirectX12의 Compute Shader를 사용하면 구현할 수 있다.

Blur효과는 가우시안 블러를 통해 구현했으며, 가우시안 블러란 한 픽셀 중심으로 X축 좌우로 N개, Y축 상하로 N개씩의 픽셀 값들에 가중치 (가우시안 공식 활용, 가중치의 합은 1이어야함)을 곱한 값들을 더한 값을 그 픽셀의 최종 값으로 활용하게 된다.

***
Simulation에서는 시그마 값과 Blur 횟수를 설정한다.

시그마 값이 커지면 [가우스 함수 G(x) = exp((-x*x) / 2 * sigma * sigma)] G(x) 그래프가 평평해 진다. 즉 이웃 픽셀들에 대해서 더 큰 가중치가 부여된다.
따라서 시그마 값이 커지면 더 흐려지는 효과를 볼 수 있다.

아래 그림은 Sigma를 2.5, Blur 횟수를 4로 설정하였다.
즉 2.5의 Sigma로 Blur를 4번 한다는 소리이다. 
![image](https://user-images.githubusercontent.com/34498116/185297414-19daa0c1-5636-4c37-be9d-dca7cd418d27.png)

2번째 그림에서는 Sigma를 10, Blur 횟수를 4로 설정하였다.
처음 이미지와 비교했을 때 매우 흐려진 것을 확인할 수 있다.
![image](https://user-images.githubusercontent.com/34498116/185298742-3c33be2a-c048-4ee2-b03c-2343957edcdc.png)

마지막으로 Blur 횟수를 높인 결과다. 가장 흐려지는 것을 볼 수 있다.
![image](https://user-images.githubusercontent.com/34498116/185297454-2b9c5095-502c-4d50-afc4-a3e47931c166.png)

