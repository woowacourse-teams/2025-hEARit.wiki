## 기술 스택 선택

구분 | 사용 기술
-- | --
Language | Kotlin, XML
Architecture | MVVM
Network | Retrofit, OkHttp
Serialization | Kotlinx Serialization
Async | Coroutines
Jetpack | ViewModel, DataBinding, Notification, ViewPager2, Media3, LiveData, RecyclerView, Navigation
ThirdParty | Lottie, Flexbox, Coil
LocalDB | RoomDB, DataStore
Test | Junit5, Junit4, Espresso, AssertJ, MockK

<br>

## 기술 스택 선정 이유

<h3>Language</h3>
<ul>
<li>
<p>Kotlin</p>
<ul>
<li>Kotlin은 Java보다 문법이 간결하기 때문에 보다 짧고 가독성 높은 코드를 작성할 수 있게 해준다.</li>
<li>Nullable과 NonNull 타입을 명확히 구분하여, 컴파일 타임에 NullPointerException을 방지할 수 있다.</li>
<li>람다, 고차 함수, map/filter 등의 컬렉션 처리 기능을 통해 유연하고 선언적인 코드 작성이 가능하다.</li>
<li>Android 공식 권장 언어 : 구글이 안드로이드 개발을 위해 Kotlin을 기본 언어로 권장하며, Jetpack 및 Compose 등 최신 도구들이 Kotlin을 중심으로 설계되어 있다.</li>
</ul>
</li>
<li>
<p>XML</p>
<ul>
<li>XML은 오랜 기간 사용되어 왔고, 버그나 이슈가 적은 안정적인 방식이다. 대부분의 라이브러리, 툴, 컴포넌트가 XML 기반으로 잘 동작한다.</li>
<li>팀원 대부분이 XML 기반 개발에 익숙하기 때문에, Compose보다 XML로 빠르고 안정적으로 개발할 수 있다.</li>
<li>일부 서드파티 UI 라이브러리(안드로이드 기본 SDK에서 제공하지 않는 UI 컴포넌트나 기능을 외부에서 개발해 배포한 라이브러리)는 아직 Compose를 지원하지 않거나 제한적으로만 지원한다.
<ul>
<li>현재 서비스에서 사용하고자 하는 Lottie가 서드파티 UI 라이브러리에 속함</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Architecture</h3>
<ul>
<li>MVVM
<ul>
<li>MVVM의 ViewModel은 안드로이드 생명주기를 인식하여 화면 회전 등 구성 변경 시에도 데이터를 유지할 수 있다는 장점이 있다.</li>
<li>MVVM은 LiveData 등의 옵저버블 데이터와 자연스럽게 연동되어 데이터 변화에 따라 UI가 자동으로 업데이트된다. 따라서 MVP보다 반응형 UI 구현에 유리하다.</li>
</ul>
</li>
</ul>
<h3>Network</h3>
<ul>
<li>
<p>Retrofit</p>
<ul>
<li>Retrofit은 직렬화 라이브러리(Gson, Moshi, Kotlinx Serialization 등)를 함께 설정해주면, JSON 응답을 자동으로 객체로 변환해준다.</li>
<li>Retrofit은 비동기 처리를 기본으로 해준다.</li>
<li><code>Response&lt;T&gt;</code> 형태로 응답이 오기 때문에 <code>response.code()</code>, <code>response.isSuccessful</code> 등을 통해 HTTP 상태 코드 기반 분기 처리가 쉽다.</li>
</ul>
</li>
<li>
<p>OkHttp</p>
<ul>
<li><code>Retrofit</code>은 내부적으로 네트워크 요청을 <code>OkHttp</code>로 보낸다.
<ul>
<li><code>Retrofit</code> = API 선언 &amp; 응답 처리 도구</li>
<li><code>OkHttp</code> = 실제 HTTP 요청을 처리하는 저수준 도구</li>
<li>OkHttp는 네트워크를 안정적이고 빠르게, Retrofit은 코드 구조를 깔끔하고 유지보수 좋게 해준다. 두 라이브러리는 서로 보완적이기 때문에 함께 쓰는 것이 가장 일반적이다.</li>
</ul>
</li>
<li>요청/응답 전후에 공통 처리를 할 수 있는 Intercepter 기능을 제공한다.</li>
<li>Google도 내부적으로 많이 사용하며, 성능이 입증된 라이브러리이다.</li>
<li>HTTPS, 캐싱, 타임아웃 등을 지원한다.</li>
<li>Retrofit은 REST API 설계에 맞춘 선언적 방식(Interface + Annotation)으로 클린한 코드 작성이 가능하다.
<ul>
<li><code>@GET</code>, <code>@POST</code>, <code>@Query</code>, <code>@Path</code> 등을 통해 쉽게 요청 구성이 가능</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Serialization</h3>
<ul>
<li>Kotlinx Serialization
<ul>
<li>Kotlin에 최적화 되어있다.</li>
<li>컴파일 타임에 오류 검출 기능을 제공한다(nullable 체크 및 누락된 필드 관련)</li>
<li>reflection을 사용하지 않아 GC에 부하를 덜 주기 때문에 사용한다.</li>
</ul>
</li>
</ul>
<h3>Async</h3>
<ul>
<li>Coroutines
<ul>
<li>Kotlin 언어 레벨에서 지원해주는 경량 스레드 라이브러리이기 때문에 Kotlin과 사용할 때 최적화된다.</li>
<li>안드로이드에서는 View를 다루는 작업이 많은데, 뷰를 다루는 스레드가 하나만 존재하기 때문에 ANR을 방지하기 위해서는 비동기처리가 필수적이다. 또한, API와 데이터베이스 같은 연결을 하기 위해서는 코루틴을 사용하는 것이 유리하다.</li>
<li>Coroutine은 RxJava에 비해 읽기 편한 코드를 제공하고, 많은 Jetpack 라이브러리에 코루틴을 완전히 지원하는 확장 프로그램이 포함되어 있기 때문에 코루틴을 사용하는 것이 더 유리하다.</li>
</ul>
</li>
</ul>
<h3>Jetpack</h3>
<ul>
<li>
<p>Jetpack ViewModel</p>
<ul>
<li>UI 관련 데이터를 안정적으로 오래 보존하면서, 화면 회전 등 생명주기 변화에도 안전하게 유지하기 위해서 사용한다.</li>
<li>LiveData와 함께 사용하면 UI 상태 변화를 관찰하고 자동 반영하는 것이 쉬워진다.</li>
<li>ViewModel은 viewModelScope를 제공해, Coroutine을 생명주기 안전하게 관리할 수 있다.</li>
</ul>
</li>
<li>
<p>DataBinding</p>
<ul>
<li>XML에 표현식을 통해 간편하게 데이터를 전달할 수 있다.</li>
<li><code>LiveData</code>, <code>Observable</code>과 함께 사용하면 뷰의 상태를 자동으로 갱신할 수 있다.</li>
<li>데이터를 양방향으로 전달할 수 있어 요소의 상태를 확인할 수 있다.</li>
<li>BindingAdapter를 사용해서 재사용이 간편해진다.</li>
</ul>
</li>
<li>
<p>Notification</p>
<ul>
<li>앱 내에서 ‘히어릿’이 생성되었는지 파악할 수 있도록 알림을 보낸다.
<ul>
<li>앱 외부에 나갔을 때도, 새로운 ‘히어릿’ 생성 여부를 사용자에게 알려줄 수 있을 것 같음</li>
<li>생성중/생성완료</li>
</ul>
</li>
<li>하루에 한 번 관련 히어릿 정보를 제공 알림을 보낸다.</li>
<li>단순 정보 제공이 아니라 사용자 흐름의 다음 단계로 자연스럽게 유도하는 피드백 구조를 제공할 수 있음 (생성-청취-공유)</li>
</ul>
</li>
<li>
<p>ViewPager2</p>
<ul>
<li>카드 슬라이드형 UI(Carousel)에서 사용할 수 있다.
<ul>
<li>기본적으로 RecyclerView 기반이라 퍼포먼스가 좋고, 세로 방향에서 정확히 한페이지 단위로 스냅되도록 하기 위해서는 ViewPager2을 사용한다.</li>
<li>히어릿을 위 아래로 스와이프 하면서 릴스처럼 보기 위해 사용한다.</li>
</ul>
</li>
</ul>
</li>
<li>
<p>RecyclerView + SnapHelper/PagerSnapHelper</p>
<ul>
<li>가운데 아이템을 강조하고 양 옆을 살짝 보여주는 스타일을 위해, RecyclerView + SnapHelper/PagerSnapHelper를 사용한다.
<ul>
<li>중앙 아이템 확대 효과(scale up)을 커스텀할 수 있음</li>
<li>하나의 화면에서 여러개의 아이템을 보여줄 수 있음</li>
</ul>
</li>
</ul>
</li>
<li>
<p>Media3</p>
<ul>
<li>ExoPlayer는 UI를 완전히 커스텀할 수 있어, 앱의 디자인 및 사용자 경험을 고려하여 맞춤형 플레이어 UI를 적용할 수 있다.</li>
<li>스트리밍 지원, 다양한 미디어 포맷 지원 등의 다양한 장점이 있음 + 미디어 파일 재생 뿐만 아니라 오디오 트랙전환, 자막 등의 기능도 제공한다.</li>
<li>생성된 히어릿을 재생하기 위해서 사용한다.</li>
</ul>
</li>
</ul>

### ThirdParty

- Lottie
    - 탐색 화면에서 음파가 움직이는 UI를 위해서 Lottie를 사용한다.
    - 복잡한 벡터 애니메이션을 JSON 파일로 관리하며 성능 부담 없이 부드러운 인터랙션을 제공한다.
    
- Flexbox
    - 검색 화면에서 ‘오늘 추천하는 히어릿’ 부분의 키워드를 유동적으로 배치하기 위해 사용한다.
    - 다양한 길이의 키워드가 화면 크기에 맞춰 자동 줄바꿈되며, 중앙 정렬된다.

- Coil
    - Coli은 전적으로 Kotlin으로 구축되었으며 코루틴과 같은 Kotlin의 언어 기능을 광범위하게 사용한다.
    - 비동기 작업에 Kotlin 코루틴을 활용하여 기존 콜백 방법에 비해 더 현대적인 접근 방식을 제공한다.
    - Coli은 메서드 수와 크기가 작아 Glide보다 가볍다.
    - 사용자 프로필 이미지를 표시하는 곳에서만 사용하기 때문에 가벼운 Coil을 사용한다.

<h3>LocalDB</h3>
<ul>
<li>
<p>RoomDB</p>
<ul>
<li>사용자가 컨텐츠를 작성하다 나가는 경우 임시 저장 기능을 제공할때 사용한다.</li>
<li>이전에 듣고 있던 오디오(히어릿)이 있는경우 해당 오디오가 어디까지 실행되었는지를 저장하고 있다가 다시 해당 위치부터 들을 수 있도록 할 수 있도록 한다.</li>
</ul>
</li>
<li>
<p>DataStore</p>
<ul>
<li>사용자 정보를 담기 위해서 DataStore를 사용한다.
<ul>
<li>SharedPreference 대신에 DataStore를 사용해 공부할 예정</li>
</ul>
</li>
</ul>
</li>
</ul>
<h3>Test</h3>
<ul>
<li>
<p>JUnit5</p>
<ul>
<li>JUnit5는 JUnit4의 문제점을 보완하고 새로운 기능을 추가 했습니다.
<ul>
<li>테스트 인스턴스 라이프사이클을 지원하고, 동적 테스트를 지원하며, 테스트 파라미터화 기능도 추가되었습니다.</li>
<li>또한 모듈화가 가능하여 필요한 모듈만 사용할 수 있습니다.</li>
</ul>
</li>
<li>ViewModel 테스트를 위해 사용한다.</li>
</ul>
</li>
<li>
<p>JUnit4</p>
<ul>
<li>Espresso Test와의 호환성을 위해 필요하다.</li>
<li>UI 테스트에서 JUnit4 기반 Android JUnit4 사용이 필수적이다.</li>
</ul>
</li>
<li>
<p>Espresso</p>
<ul>
<li>실제 사용자의 동작과 유사한 방식으로 UI 상호작용 테스트를 할 수 있다.</li>
</ul>
</li>
<li>
<p>AssertJ</p>
<ul>
<li><code>assertThat.isEqualTo()</code>같은 자연어 스타일로 결과를 검증할 수 있다.</li>
<li>리스트, 맵, 예외 등 다양한 검증식을 지원하기 때문에 테스트 결과를 더 읽기 쉽게 표현하고 싶을 때 유용하다.</li>
</ul>
</li>
<li>
<p>MockK</p>
<ul>
<li>ViewModel 테스트 시 Repository등을 mock 처리를 하기 위해 사용한다.</li>
</ul>
</li>
</ul>
<!-- notionvc: bf5c876f-5de5-4b27-be43-1037c0d41b42 -->