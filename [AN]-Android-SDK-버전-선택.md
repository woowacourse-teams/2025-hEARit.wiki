## Android SDK 버전 선택 및 이유 정리
### minSDK

**minSDK (API 29 - Android 10)**

- Android 10부터는 외부 저장소 접근이 제한되며, 앱은 MediaStore API를 통해서만 오디오, 이미지, 영상 등 필요한 미디어 파일에 제한적으로 접근할 수 있습니다.
    
    이러한 저장소 정책 변화는 오디오 기반 팟캐스트 앱에서 중요한 기능을 안전하게 구현하는 데 필수적인 기반이 됩니다.
    
- Media3(ExoPlayer)나 RoomDB 등은 Android 10 환경을 기준으로 더 나은 기능을 제공합니다.

### targetSDK

**targetSDK (API 36 - Android 16)**

- Google 스토어에 앱 업로드 최소로 요구하는 API 레벨이 있어서 해당 레벨을 맞추지 못하면 앱 심사에서 반려가 됩니다.
- [Android Developers 공식 문서에서 최신 SDK를 타겟팅하도록 권장](https://developer.android.com/google/play/requirements/target-sdk?hl=ko#why-target)합니다.
    - 최신 API 수준을 타겟팅하도록 앱을 구성하면 사용자가 이러한 개선사항의 혜택을 받을 수 있으며, 이전 Android 버전에서도 계속해서 앱을 실행할 수 있다. 최신 API 수준을 타겟팅하면 앱에서 플랫폼의 [최신 기능](https://developer.android.com/google/play/requirements/target-sdk?hl=ko#modernize)을 활용해 사용자 환경을 개선할 수 있습니다.