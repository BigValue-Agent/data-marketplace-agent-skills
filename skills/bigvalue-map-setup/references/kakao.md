# 카카오 지도 키 발급·설정

웹 지도는 **JavaScript 키**, 서버에서 카카오맵 REST API를 호출하면 **REST API 키**를 사용한다. 기존에 사용할 앱과 키가 있으면 해당 설정을 재사용한다.

## 웹 지도 안내

1. [카카오디벨로퍼스 앱 관리](https://developers.kakao.com/console/app)에 접속해 카카오 계정으로 로그인한다. 처음 사용하면 개발자 등록 후 앱을 생성한다.
2. 사용할 앱의 **카카오맵 → 사용 설정 → 상태 ON**을 확인한다.
3. **앱 설정 → 앱 → 플랫폼 키**에서 사용할 **JavaScript 키**를 선택한다.
4. 해당 키의 **JavaScript SDK 도메인**에 지도를 열 주소를 등록한다. 예를 들어 로컬 주소가 `http://localhost:3000`이면 그 주소를, 배포했다면 실제 공개 주소를 안내한다.
5. JavaScript 키를 복사해 프로젝트가 지도 SDK에 전달하는 설정에 입력한다. SDK의 키 파라미터는 `appkey`이며 REST API 키나 어드민 키가 아니다.

발급·도메인 등록 절차 근거: [웹 API 준비하기](https://apis.map.kakao.com/web/guide/). 활성화 절차 근거: [카카오맵 사용 방법](https://developers.kakao.com/docs/ko/kakaomap/common).

## 서버 API 안내

1. 같은 [앱 관리](https://developers.kakao.com/console/app)에서 사용할 앱과 카카오맵 활성화 상태를 확인한다.
2. **앱 설정 → 앱 → 플랫폼 키 → REST API 키**에서 사용할 키를 확인한다.
3. 프로젝트의 서버 환경변수·Secret에 설정한다. 카카오맵 REST API는 `Authorization: KakaoAK {REST_API_KEY}` 헤더로 인증한다.

REST 호출 자체를 위해 JavaScript SDK 도메인이나 로그인 리다이렉트 URI를 등록할 필요는 없다. 호출 허용 IP는 선택 설정이며 사용할 경우 실제 서버의 발신 IP를 확인한다. 고정 발신 IP를 확인할 수 없다면 등록부터 권하지 않는다.

근거: [REST API 키 설정](https://developers.kakao.com/docs/ko/app-setting/app), [카카오맵 REST API](https://developers.kakao.com/docs/ko/kakaomap/rest-api). 다른 카카오 제품의 API를 사용한다면 그 제품의 활성화·인증 조건을 확인한다.

## 프로젝트 적용

키를 읽는 실제 파일·변수명을 찾아 고객에게 제시한다. 웹 지도용 빅밸류 템플릿이라면 `js/config.js`의 `KAKAO_MAP_KEY`지만, 서버 REST API 키를 여기에 넣거나 다른 프로젝트에 이 경로를 강제하지 않는다.

배포 주소만 바뀐 경우 기존 JavaScript 키의 도메인 설정부터 확인한다. 설정 후 해당 주소에서 지도 표시를 확인하고, 확인할 수 없으면 그 상태를 알린다.

## 이용 신청 시 참고

2026년 11월 9일 확인 기준, 개발자 계정에서 카카오맵을 처음 활성화한 앱에 무료 쿼터가 적용된다. 다른 앱이나 무료량 초과 이용에는 비즈월렛·유료 API 설정이 필요할 수 있다. 고객에게 무조건 무료라고 안내하지 않고 해당 앱의 적용 상태를 확인하도록 안내한다. [공식 이용 정책](https://developers.kakao.com/docs/ko/kakaomap/common)
