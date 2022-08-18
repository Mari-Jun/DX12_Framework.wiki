# Soble Edge Level

* [실행 영상](https://youtu.be/paFWVtWilIQ)

***

Sobel Edge는 윤곽선 검출을 통해서 만들어진다.

윤곽선을 검출하는 방법은 각 픽셀의 색상 변화를 통해서 추정하는데, 색상 변화가 클 경우는 이미지의 윤곽선일 가능성이 크다는 것이다.
반대로 말하면 색상 변화가 작은 경우는 이웃 픽셀들과 비슷한 색이기 때문에 윤곽선일 가능성이 낮다는 것이다.

이를 검출하기 위해서는 이웃 픽셀들의 색상 값을 알아야 한다. 

따라서 Sobel Edge 효과도 Compute Shader를 통해서 만들게 되면 효과적이다.

검출을 위해서는 본인 픽셀 기준 본인 + 주위 8개의 Pixel값을 얻어야 한다. 그리고 아래 그림과 같은 식을 통해서 편미분계수를 구하게 된다.

![image](https://user-images.githubusercontent.com/34498116/185301460-7d5bde51-2bb5-43f9-b4e5-ff734fbf4a38.png) - [출처](https://homepages.inf.ed.ac.uk/rbf/HIPR2/sobel.htm)

그 후 수평과, 수직을 혼합하여 최종 결과 값을 얻게 된다.
sqrt(Gx * Gx + Gy * Gy)

최종 값은 색상 변화가 클 경우 1.0f에 가깝게 나오고 색상 변화가 작을 경우 0.f에 가깝게 나온다.
하지만 Sobel Edge 활용하려면 윤곽선이 검은색이 필요하다. 즉 색상 변화가 클수록 0.f에 가까워야 한다.

따라서 최종 결과 값을 result = 1.0f - result와 같이 변환해 주어야 윤곽선 효과를 볼 수 있다.

***
![image](https://user-images.githubusercontent.com/34498116/185302762-1043a54c-75c8-4ae6-9765-f4d2883a814a.png)

