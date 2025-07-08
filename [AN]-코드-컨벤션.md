안드로이드의 기본적인 코드 컨벤션은 [PRND](https://github.com/PRNDcompany/android-style-guide), [Kotlin style guide](https://developer.android.com/kotlin/style-guide)를 따른다.

## 함수명
- API 관련 Service에서는 METHOD명으로 함수명을 작성한다.
- ViewModel에서는 delete, get, save, fetch, update를 사용해서 함수명을 작성한다.
    - delete: 삭제하는 경우에 사용 
    - get: return이 있는 데이터를 불러오는 경우에 사용 ex) getHearitsById()
    - save: 서버에 저장하는 경우에 사용
    - update: 업데이트하는 경우에 사용
    - fetch: init시에 사용 ex) viewModel.fetchData()

## String
- `<WHERE>_<DESCRIPTION>`
- 특정화면에서 쓰이는 텍스트 아니라 여러군데에서 공통으로 재사용될 텍스트라면 all_<DESCRIPTION>로 이름을 짓는다.
- 화면 별로 사용되는 리소스들을 주석처리로 구분하여 작성한다.
    - `<!--    HearitActivity-->`

## Drawable
- `<WHAT>(_<WHERE>)_<DESCRIPTION>(_<SIZE>)`
- 이미지가 여러 군데에서 활용될 경우, `<WHERE>`는 생략 가능하다.

Prefix | 설명
-- | --
btn_ | 버튼으로 쓰이는 이미지
ic_ | 버튼이 아닌 화면에 보여지는 이미지
bg_ | 버튼이 아닌 화면에 보여지는 이미지
img_ | 실제사진이거나 아이콘형태가 아닌 일러스트형태의 이미지

## Background
- 배경이 purple색의 16dp로 테두리를 그리는 경우는 bg_purple_radius_16dp.xml로 한다. 

## 기타
- `img_xxx`의 경우 파일의 크기가 큰경우가 많으므로 [tinypng](https://tinypng.com/)에서 파일크기를 줄인 뒤에 추가 해주어야 한다. (GitHub [imgbot](https://github.com/marketplace/imgbot)을 사용한다면 생략 가능)
    - 대부분 용량이 큰 파일이어서 xxxhdpi에만 넣는다.

## 디렉토리 구조
