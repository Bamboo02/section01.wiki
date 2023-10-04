1. shp파일을 가져오기

나는 부산의 개발제한구역에 대한 궁금증이 있어서 부산의 개발제한 구역에 대한 정보를 부산연구원 아카이브에서 
2022 개발제한구역을 다운로드 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/098a7783-4989-417d-a9ea-8d195e286f09)
다행히 shp파일이 있음을 확인했고, 
그리고는 이 file을 Qgis로 불러왔다.
레이어를 추가하였고, 기본 map은 openstreetmap을 사용했다.

![image](https://github.com/Bamboo02/section01/assets/144216203/3f36e05e-5bb3-4e14-b662-78e69c824e0f)

좌표계 맞춰주기.


2. spread sheet파일 가져오기

나는 이러한 개발제한 구역과의 인접성이 공동주택의 미분양과의 상관성이 있는지에 대한 궁금증이 생겼다. 
그래서 부산공공데이터포털 > 데이터셋 > 부산광역시_공동주택 미분양 현황 에서 xls파일을 다운로드 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/3f1e32e8-fbd4-4524-b95c-e1666fbb5288)

이후
QGIS에 불러오기 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/6f79d56f-c41f-4b29-b0e8-a1deaa25ec4e)


결과는 다음과 같았다.
![image](https://github.com/Bamboo02/section01/assets/144216203/88ea5e04-5d88-4104-bee8-740d9caf2298)

개발제한개한구역과 가깝다고 하여서 
~한 건 아닌 것 같다.

3. 지오레퍼런스 해보기.

~지도를 투영해보기.
