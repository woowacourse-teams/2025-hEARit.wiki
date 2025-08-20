## Backend 시스템 아키텍처

<div align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7fbfa8d2-0231-4b82-b324-90605579bc45" />
</div>

### 인프라 아키텍처

<div align="center">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/92b5f744-8fed-4c97-9d3b-33ea47c25b51" />
</div>

### CI/CD Flow

<div align="center">
<img width="1000" height="1439" alt="image" src="https://github.com/user-attachments/assets/93f3c3be-de30-4097-acb7-b5cbc8e39b0a" />
</div>

## ERD 설계 이유 및 구조 설명

이번 프로젝트의 ERD는 오디오 컨텐츠(hearit)을 중심으로, 회원(member), 카테고리(category), 키워드(keyword), 북마크(bookmark) 등과의 관계를 정규화된 형태로 설계했다.

> 관계형 데이터베이스 장점을 활용하여 데이터 무결성과 확장성을 고려하여 **최대한 중복을 줄이는 테이블 구조를 설계**
> 

<div align="center">
<img width="800" alt="스크린샷 2025-08-19 18 17 30" src="https://github.com/user-attachments/assets/3c3a2f3e-a900-4148-97b0-a9de3c422044" />
</div>

[dbdiagram.io 링크](https://dbdiagram.io/d/6842dc26a845fcbe14aa2c82)


### Member 

: 사용자 정보 테이블
- 로컬 로그인 유저
    - local_id & password를 통해 로그인할 수 있다.
- 소셜 로그인 유저
    - social_id를 통해 로그인할 수 있다.
- deleted_at을 두어 **소프트 삭제**가 가능하다.

### Hearit 

: 오디오 콘텐츠 정보
- short_audio_url, original_audio_rul, script_url의 정적 리소스 접근 URL로 클라이언트에서 직접 접근 가능하다.
    - 따라서 파일 자체를 저장하기 보다 url을 저장하도록 했다.
    - url은 고정된 길이이므로 스키마 설계의 고정에도 유용하다.
- category_id로 콘텐츠 분류가 가능하다.

### Keyword & HearitKeyword
: Hearit에 대한 키워드 정보
- 하나의 hearit 콘텐츠가 여러 키워드를 가질 수 있도록 중간 테이블(HearitKeyword)을 사용했다.
- 검색, 추천 시스템 등에서 키워드 기반 확장을 고려했다.

### Bookmark
: 사용자별 북마크 관리
- 유저가 어떤 컨텐츠를 북마크 했는지 관리할 수 있다.
- member_id와 hearit_id를 통해 N:N 관계를 구현 (각 유저가 여러 콘텐츠를, 콘텐츠는 여러 유저에게 북마크 가능)

### Category
: 콘텐츠 분류
- 콘텐츠에 주제별 카테고리를 부여할 수 있다.
- color_code 필드를 두어 프론트엔드의 UI 표현에 직접 활용이 가능하다.