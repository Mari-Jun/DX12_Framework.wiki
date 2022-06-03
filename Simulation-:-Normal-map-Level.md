#  Normal map Level

* [실행 영상](https://youtu.be/WfwJ8x1TF9k)

***

normal은 조명과 같은 곳에 쓰인다.

보통 normal값은 Mesh의 정점에 있기 마련인데, 게임은 최적화를 위해 Low polygon을 많이 사용하고, Texture를 통해서 Detail한 정보를 보여준다.

low polygon의 정점은 한정적이고 이 정보를 통해서 interpolation을 하고 pixel shader에서 조명 계산을 한다. 
따라서 Texture로 표현한 Mesh는 보다 밋밋하게 보일 수 있다.

그래서 normal map이 존재한다. 이 normal map을 사용하게 되면 정점의 texture좌표 정보를 통해서 이 map에 참조하여 normal 값을 얻어온 뒤 그 normal값으로 조명 계산을 한다.

***
다음 사진은 Normal map을 사용하지 않은 mesh(왼쪽) 과 사용한 mesh(오른쪽)을 비교한 모습이다.

![image](https://user-images.githubusercontent.com/34498116/171792863-782347d4-725d-43ff-b4a4-3c42c858478b.png)