# Texture Billboard Animation Level

* [실행 영상](https://youtu.be/4ILjTukrfps)

***

[Texture Billboard](https://github.com/Mari-Jun/DX12_Framework/wiki/Simulation-:-Texture-Billboard-Level)의 Offset과 Tilling으로 무엇을 할 수 있을까?

바로 Animation 재생 효과를 만들 수 있다.

![image](https://user-images.githubusercontent.com/34498116/185340592-323b0551-9add-41aa-96ab-6fc2d033cec8.png)

이렇게 생긴 Animation Sprite가 있다. (4X4)

이를 Tilling값을 (0.25, 0.25)로 설정하게 된다면 4X4의 이미지 중 1개의 이미지만 나오게 될 것이다.

그리고 이를 통해서 Offset 값을 조정하게 된다면 ([X = 0, Y = 0] -> [X = 1, Y = 0]으로 Offset값을 변경 즉 Offset X값을 0.25로 변경)
애니메이션 효과를 볼 수 있다.

![image](https://user-images.githubusercontent.com/34498116/185342275-0e96b4a4-7efa-4dfa-bc1d-45287199bb7a.png)
![2022-08-18 17-02-05](https://user-images.githubusercontent.com/34498116/185342860-1679aa9a-e751-4614-a075-8d3d677baf1f.gif)

