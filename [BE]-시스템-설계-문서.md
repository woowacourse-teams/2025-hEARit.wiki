## Backend 시스템 아키텍처

<div align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/c31cb568-c0b0-4a0c-9216-14868c119bcc" />
</div>

### 모니터링 시스템 아키텍처

<div align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/08526b9e-01d3-43f3-8a6e-56d9a9b6c794" />
</div>

### CI/CD Flow

<div align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0f9eb8b0-8425-47b9-a903-9ce3e015adf1" />
</div>

## ERD 설계 이유 및 구조 설명

이번 프로젝트의 ERD는 오디오 컨텐츠(hearit)을 중심으로, 회원(member), 카테고리(category), 키워드(keyword), 북마크(bookmark) 등과의 관계를 정규화된 형태로 설계했다.

> 관계형 데이터베이스 장점을 활용하여 데이터 무결성과 확장성을 고려하여 **최대한 중복을 줄이는 테이블 구조를 설계**
> 

<div align="center">
<img alt="image" src="https://github.com/user-attachments/assets/fa46feb8-a6a6-42a0-a8fe-9c50ede954c9" />
</div>

- hearit : 핵심 도메인입니다. 팟캐스트 메타데이터(제목, 파일 url, 재생시간 등)를 포함하고 있습니다.
- category : 팟캐스트 카테고리입니다. 제목과 카테고리 색상코드를 포함하고 있습니다.
- hearit_source : 팟캐스트의 출처입니다. 출처 이름과 URL을 포함하고 있습니다. 하나의 팟캐스트에 여러개의 출처가 저장될 수 있습니다.
- hearit_keyword, keyword : keyword는 실제 키워드 값을 포함하고, hearit_keyword는 hearit과 keyword의 중간테이블 입니다. 키워드가 여러개의 팟캐스트를 가질 수 있고, 팟캐스트가 여러개의 키워드를 알 수 있기 때문입니다.
- explore_score: 숏폼 추천을 위해 회원 별로 가중치 점수를 가지고 있습니다.
- recommend_hearit: 매일 다른 팟캐스트를 추천해주기 위해 추천 날짜와 팟캐스트 아이디를 가지고 있습니다.
- bookmark : 멤버가 북마크한 팟캐스트를 저장합니다. 생성한 날짜를 포함하고 있습니다.
- playing_history : 어떤 멤버가 어떤 히어릿을 얼만큼 들었는지, 끝까지 들었는지, 최근 들은 날짜를 저장합니다.
- member, refresh_token : 회원 정보와 리프레시 토큰을 저장합니다.
- admin : 관리자 페이지 로그인을 위한 테이블입니다.