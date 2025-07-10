안드로이드의 기본적인 코드 컨벤션은 [PRND](https://github.com/PRNDcompany/android-style-guide), [Kotlin style guide](https://developer.android.com/kotlin/style-guide)를 따른다.

## 1. 공통 스타일 가이드

### LiveData 네이밍 가이드

- xml에서 클릭시 사용되는 LiveData의 변수명은 xxxEvent로 선언: [Google blueprint 코드 참고](https://github.com/android/architecture-samples/blob/272cd63c8e6e37eecc0398a19415f7c4dc6950d5/app/src/main/java/com/example/android/architecture/blueprints/todoapp/taskdetail/TaskDetailViewModel.kt#L60)

### 메서드 네이밍 가이드

- API 관련 Service에서는 METHOD명으로 함수명을 작성한다.
- ViewModel에서는 delete, get, save, fetch, update를 사용해서 함수명을 작성한다.
    - delete: 삭제하는 경우에 사용
    - get: return이 있는 데이터를 불러오는 경우에 사용 ex) getHearitsById()
    - save: 서버에 저장하는 경우에 사용
    - update: 업데이트하는 경우에 사용
    - fetch: init시에 사용 ex) viewModel.fetchData()
### 메서드 작성 순서

1. **생명주기 관련 메서드**
    - onCreate(), onStart(), onResume(), etc.
2. **초기화 관련 메서드**
    - initView(), initObserver(), initListener(), etc.
3. **UI 이벤트 핸들러**
    - 버튼 클릭, 스크롤 이벤트 등
    - onClickXxx(), onItemSelected(), etc.
4. **데이터 처리 로직 / ViewModel 호출**
    - API 요청, 결과 처리, 상태 업데이트 등
5. **커스텀 메서드 (헬퍼 함수 등)**
    - 내부에서만 쓰이는 기능 분리 함수 등
6. **Override 메서드 (기본 생명주기 외)**
    - onRequestPermissionsResult(), onActivityResult(), etc.
7. **Companion object / static 메서드**
    - newInstance(), 상수 등

### **테스트 네이밍**

- 테스트 케이스명은 JUnit4를 사용할 때와 JUnit5를 사용할 때 모두 함수명으로 작성하는 것으로 통일한다.
- BDD 스타일로 테스트를 작성한다.
    - given / when / then

### 접근제어자 순서

- `public > protected > internal > private`
    - 가장 넓은 범위의 공개 메서드/필드부터 접근 범위가 좁아지는 순으로 정렬한다.
- View 단위의 경우
    
    ```kotlin
    class MyFragment : Fragment() {
    
        private val viewModel: MyViewModel by viewModels()
        private lateinit var binding: FragmentMyBinding
    
        private fun observeViewModel() {
            viewModel.uiState.observe(viewLifecycleOwner) { ... }
        }
    }
    ```
    
- Repository/DataSource의 경우
    
    ```kotlin
    class UserRepository {
    
        suspend fun getUser(id: String): Result<User> {
            return remoteDataSource.fetchUser(id)
        }
    
        private fun mapToEntity(dto: UserDTO): User { ... }
    }
    ```

### **Model Mapping 정의/구조**

- Model은 각각의 layer에 만들어져서 mapping되도록 구성한다
- 예) User라는 개념의 model에 대한 각각 layer에서의 정의
    - Domain
        
        ```kotlin
        data class User(){}
        ```
        
    - Presentation
        
        ```kotlin
        data class UserModel(){}
         
        fun User.toPresentation(): UserModel
        fun UserModel.toDomain(): User
        ```
        
    - Data
        
        ```kotlin
        data class UserEntity(){}
         
        fun UserEntity.toDomain(): User
        fun User.toData(): UserEntity
        ```
<h2>2. Resource 스타일 가이드</h2>
<h3>String</h3>
<ul>
<li><code>&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code></li>
<li>특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 all_&lt;DESCRIPTION&gt;로 이름을 짓는다.</li>
<li>화면 별로 사용되는 리소스들을 주석처리로 구분하여 작성한다.
<ul>
<li><code>&lt;!-- HearitActivity--&gt;</code></li>
</ul>
</li>
</ul>
<h3>Drawable</h3>
<ul>
<li>
<p><code>&lt;WHAT&gt;(_&lt;WHERE&gt;)_&lt;DESCRIPTION&gt;(_&lt;SIZE&gt;)</code></p>
</li>
<li>
<p>이미지가 여러 군데에서 활용될 경우, <code>&lt;WHERE&gt;</code>는 생략 가능하다.</p>

Prefix | 설명
-- | --
btn_ | 버튼으로 쓰이는 이미지
ic_ | 버튼이 아닌 화면에 보여지는 이미지
bg_ | 버튼이 아닌 화면에 보여지는 이미지
img_ | 실제사진이거나 아이콘형태가 아닌 일러스트형태의 이미지


</li>
</ul>
<h3>Background</h3>
<ul>
<li>배경이 purple색의 16dp로 테두리를 그리는 경우는 bg_purple_radius_16dp.xml로 한다.</li>
</ul>
<h2>3. 기타</h2>
<ul>
<li><code>img_xxx</code>의 경우 파일의 크기가 큰경우가 많으므로 <a href="https://tinypng.com/">tinypng</a>에서 파일크기를 줄인 뒤에 추가 해주어야 한다. (GitHub <a href="https://github.com/marketplace/imgbot">imgbot</a>을 사용한다면 생략 가능)
<ul>
<li>대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.</li>
</ul>
</li>
</ul>
<!-- notionvc: 82488d6e-bf5f-4836-9567-697e3cb62b60 -->