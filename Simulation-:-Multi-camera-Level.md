# Multi camera Level

* [실행 영상](https://youtu.be/Wr45MwaKM58)

***

DirectX12에서는 Mesh를 그리기 위해서는 정점 정보를 파이프라인에 제출해야 한다.

여기서 Instancing을 사용하지 않는다면 같은 Mesh를 사용하는 1,000개의 Actor가 있다면 Actor 1개당 1번씩 정점 정보를 제출하는 낭비가 심한 행동을 한다.

이를 위해서 Mesh의 정점 정보를 한번만 제출하고 각 Actor의 World Matrix를 곱하여 Level을 Rendering하는 Instancing을 사용하는 것이 효율적일 것이다.

***
이 Level은 Instancing을 사용하여 약 20,000개의 정점(LOD 사용 최소 약 2,000개 정점)을 가진 Dragon을 1개 ~ 125,000개 까지 그릴 수 있다.

Instancing을 하는 것을 보여주는 것에 중점을 두기 위해서 그림자는 비활성화 하였다.

![image](https://user-images.githubusercontent.com/34498116/171094117-fd7442bd-1c96-4534-86a7-be6fa18ceb12.png)