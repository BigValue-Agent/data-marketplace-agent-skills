# 네이버 지도 키 발급·설정

웹 지도는 네이버 클라우드 Maps의 **Client ID**, 서버 REST API는 **Client ID·Client Secret**을 사용한다. 두 값은 Application 등록 시 함께 생성되므로 기존 인증 정보를 사용할 수 있는지 먼저 확인한다. 네이버 로그인·검색 API를 발급하는 네이버 개발자센터와 구분한다.

## 웹 지도 안내

1. [네이버 클라우드 콘솔](https://console.ncloud.com/)에 로그인한다.
2. **VPC 환경 → Menu → All Services → Application Services → Maps**로 이동한다. 처음 사용한다면 **Subscription → 이용 신청**에서 약관을 확인한다. [이용 신청 안내](https://guide.ncloud-docs.com/docs/application-maps-start-vpc)
3. **Application → Application 등록**에서 앱 이름을 입력하고 **Dynamic Map**을 선택한다. 기존 앱이 있으면 수정 화면에서 확인한다.
4. **서비스 환경 등록 → Web 서비스 URL**에 지도를 열 웹사이트 주소를 등록한 뒤 **등록**을 누른다.
5. Application 목록의 **인증 정보**에서 **Client ID**를 확인해 프로젝트에 입력한다. 함께 표시되는 Client Secret은 웹 지도 SDK 설정에 넣지 않는다.

등록·인증 정보 확인 근거: [Application 공식 안내](https://guide.ncloud-docs.com/docs/application-maps-app-vpc). Dynamic Map 선택 근거: [클라이언트 아이디 발급](https://navermaps.github.io/maps.js.ncp/docs/tutorial-1-Getting-Client-ID.html).

## 서버 API 안내

1. 같은 [NCP 콘솔](https://console.ncloud.com/)의 **Maps → Application**에서 앱을 선택한다. 처음 사용하면 위의 Maps 이용 신청 후 Application을 등록한다.
2. 등록·수정 화면에서 **Geocoding·Reverse Geocoding·Directions** 등 실제 호출하는 API를 선택한다. 서버 REST API만 사용한다면 Dynamic Map을 추가로 선택할 필요는 없다.
3. **인증 정보**의 Client ID·Client Secret을 프로젝트의 서버 환경변수·Secret에 설정한다. 요청 시 각각 `X-NCP-APIGW-API-KEY-ID`, `X-NCP-APIGW-API-KEY` 헤더로 전달한다.

일반적인 서버 REST 인증에는 웹 지도용 도메인 등록을 요구하지 않는다. Static Map처럼 인증 방식에 따라 Web 서비스 URL 설정을 사용하는 API는 해당 API 문서를 확인한다. [REST API 공통 인증](https://api.ncloud-docs.com/docs/application-maps-overview), [Static Map](https://api.ncloud-docs.com/docs/application-maps-static)

## 프로젝트 적용

현재 웹 SDK는 Client ID를 `ncpKeyId`로 전달한다. 실제 프로젝트의 SDK 설정을 확인해 입력 위치를 안내한다. 빅밸류 지도 템플릿은 `js/config.js`의 `NAVER_MAP_CLIENT_ID`를 사용하지만 다른 프로젝트의 변수명은 유지한다. [웹 SDK 시작 안내](https://navermaps.github.io/maps.js.en/docs/tutorial-1-Getting-Client-ID.html)

웹 지도는 실제 실행 주소를 확인한 뒤 콘솔의 Web 서비스 URL 등록 규칙에 맞춰 안내한다. 카카오의 도메인 검사 규칙을 그대로 적용하지 않는다. 주소만 바뀌었다면 기존 Application의 URL 설정을 수정한다. 웹 지도는 실제 표시, 서버 API는 필요한 요청의 성공 여부로 확인한다.

## 이용 신청 시 참고

2026년 11월 9일 확인 기준, Maps 무료 이용량은 대표 계정에 제공된다. 신규 이용 신청 시 고객이 대표 계정 여부와 과금 조건을 확인하도록 안내한다. [공식 계정·이용량 안내](https://guide.ncloud-docs.com/docs/application-maps-app-vpc)
