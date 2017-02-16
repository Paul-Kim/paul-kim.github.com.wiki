
## baby 테이블
_id : auto increase id 입니다.  
Aid : 전송받은 기기 device ID  
baby_id : 해당 기기에서 사용하는 아기 번호.  
* Aid + baby_id 이용해서 아이들을 구별합니다.  
  
weight : 아이 몸무게입니다. 주의)string으로 저장됩니다.  
gender : 1이 남자, 0이 여자  
born_to_day : 태어난지 몇일 되었는지 나타냅니다.  
  
## disease 테이블  
질병 번호별로 질병 이름을 나타냅니다. 
  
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
