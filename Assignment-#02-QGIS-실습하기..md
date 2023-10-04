1. shp파일을 가져오기

나는 부산의 개발제한구역에 대한 궁금증이 있어서 부산의 개발제한 구역에 대한 정보를 부산연구원 아카이브에서 
2022 개발제한구역을 다운로드 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/098a7783-4989-417d-a9ea-8d195e286f09)
다행히 shp파일이 있음을 확인했고, 
그리고는 이 file을 Qgis로 불러왔다.
레이어를 추가하였고, 기본 map은 openstreetmap을 사용했다.

![image](https://github.com/Bamboo02/section01/assets/144216203/3f36e05e-5bb3-4e14-b662-78e69c824e0f)

좌표계 맞춰주기.

![image](https://github.com/Bamboo02/section01/assets/144216203/901be69c-4d88-4fc1-9bc6-239621717fc3)

속성테이블은 다음과 같다. 총 객체의 수는 44개이다.


2. spread sheet파일 가져오기

나는 이러한 개발제한 구역과의 인접성이 공동주택의 미분양과의 상관성이 있는지에 대한 궁금증이 생겼다. 
그래서 부산공공데이터포털 > 데이터셋 > 부산광역시_공동주택 미분양 현황 에서 xls파일을 다운로드 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/3f1e32e8-fbd4-4524-b95c-e1666fbb5288)

이 자료는 
행정규격에 따른 시도와 시공사,시행사를 표시하였고, 민간인지 공공인지, 임대인지 분양인지도 표시되어있다.
규모별 자료도 포함되어 있으며 총분양가구수,미분양가구수, 분양청약일, 계약 마감일, 입주예절(준공)월 , 택지종류, 등의 자료가 있다.
마지막으로 데이터 기준일자와 위도와 경도를 포함하고 있다.


![image](https://github.com/Bamboo02/section01/assets/144216203/9e07763e-d899-4132-8443-9fccd9d7dfec)
![image](https://github.com/Bamboo02/section01/assets/144216203/c3b329fc-00d7-45be-84cb-29450bc877c5)


이후
QGIS에 불러오기 하였다.
![image](https://github.com/Bamboo02/section01/assets/144216203/6f79d56f-c41f-4b29-b0e8-a1deaa25ec4e)


결과는 다음과 같았다.
![image](https://github.com/Bamboo02/section01/assets/144216203/d7899467-5ecf-43d0-8371-a4c7086bb4cd)


개발제한개한구역과의 거리가 미분양에 영향을 중요하게 끼치지는 않는 것 같다.

3. 지오레퍼런스 해보기.

~지도를 투영해보기.
