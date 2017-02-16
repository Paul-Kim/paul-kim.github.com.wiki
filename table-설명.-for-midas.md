
## baby 테이블
_id : auto increase id 입니다.  
Aid : 전송받은 기기 device ID  
baby_id : 해당 기기에서 사용하는 아기 번호.  
* Aid + baby_id 이용해서 아이들을 구별합니다.  
  
weight : 아이 몸무게입니다. 주의)string으로 저장됩니다.  
gender : 0이 남자, 1이 여자  
born_to_day : 태어난지 몇일 되었는지 나타냅니다.  주의)
  
## disease 테이블  
질병 번호별로 질병 이름을 나타냅니다. 
dzNum : memo에 쓸 번호  
dzName : 질병이름
* 별 내용 없습니다. 내용 이게 다임. 
0	기관지염
1	(모)세기관지염
2	폐렴
3	아데노 바이러스 감염
4	후두염/크룹
5	인두염/편도염
6	열감기
7	독감
8	구내염(단순포진)
9	구내염(헤르페안지나)
10	구협염
11	수족구
12	장염/식중독
13	뇌수막염
14	중이염
15	요로감염
16	볼거리
17	성홍열
18	수두
19	홍역
20	돌발진
21	진단명 미확정
22	기타
  
fever
location
memo
notice
reducer
region
report


## appdata 테이블  
- 우리 앱 버전정보 및 공지용 정보 들어있습니다. 무시하셔도 됩니다.   
  
## _meta_global_disease_sum 
- 질병통계 합산해서 저장하는 캐시용 테이블  
