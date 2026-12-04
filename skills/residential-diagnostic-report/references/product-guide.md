# Product Guide

이 문서는 진단 질문을 빅밸류 공개 상품에 연결하기 위한 선택 가이드다. 필드·필터·한도는
복제하지 않는다. 실제 호출 전에는 `https://datamarket.bigvalue.ai/llms.txt`와 연결된 최신
문서를 읽거나, 현재 세션의 MCP 도구 입력 계약을 따른다.

## 빠른 선택표

| 필요한 근거 | 공개 상품 문서 | MCP 도구 | 행 단위와 쓰임 |
|---|---|---|---|
| 이름으로 지역·단지 식별 | `residential-location-search.md` | `search_residential_locations` | 지역 또는 단지 후보 1행. `result_type`을 확인하고 단지는 `result_key`를 `complex_key`로 쓴다. |
| 단지 상태 또는 지역 내 단지 목록 | `residential-complexes.md` | `complex_profile`, `complexes_by_region` | 단지 1행이며 `residential_type`은 대표유형이다. 전체 포함 유형 목록은 제공하지 않으며, 최근 6개월 값은 유형별이 아닌 단지 전체 실거래 요약으로 쓴다. |
| 선택 지역의 경계와 주거 유형 구성 | `region-legaldongs.md` | `legaldong_search` | 법정동 1행. `polygon_available=true`인 지역 키로 실제 경계와 아파트/오피스텔/연립다세대 단지 수를 얻는다. |
| 지도상의 대표유형별 단지 현황 | `residential-complex-type-markers.md` | `residential_type_markers` | 단지 마커 1행이며 `residential_type`은 대표유형이다. bbox 기반 지도나 공간 분포가 결과에 필요할 때만 쓴다. |
| 단지 경계 | `residential-complex-shapes.md` | `complex_area` | 단지 경계 1행. 지도 시각화가 없으면 호출하지 않는다. |
| 동·건물 규모 | `residential-buildings.md` | `building_summaries` | 건물(`ppk`) 1행. 동 이름·층수·호실 수를 보고 호실 조회에 필요한 키를 얻는다. |
| 호·층·면적 상세 | `residential-units.md` | `unit_details` | 호(`jpk`) 1행. 질문이 실제 호·층·세부 면적을 요구할 때만 내려간다. |
| 과거 계약 | `residential-realdeal.md` | `realdeal_history` | 실거래 계약 1행. 매매·전세·월세 흐름과 면적별 거래 수준을 분석한다. |
| 현재 산출시세 | `residential-estimated-prices.md` | `estimated_prices` | 호별 최신 월 산출시세 1행. 현재 추정 범위나 특정 면적/호 가격 근거에 쓴다. |
| 공시 기준값 | `residential-notice-prices.md` | `notice_prices` | 호별 당해 연도 공시가격 1행. 시장가격이 아니라 공시 기준을 설명할 때 쓴다. |

`complex_profile`과 `complexes_by_region`은 같은 `residential-complexes` 상품을 서로 다른
진입 방식으로 사용한다. 따라서 MCP 도구 수와 공개 상품 수가 달라도 별도 데이터 상품으로
중복 계산하지 않는다.

## 대상 해석과 식별자

```text
지역명·단지명 ── search_residential_locations ── result_type
                                     ├─ complex ── result_key → complex_key
                                     │                └─ profile / shape / buildings / prices / realdeal
                                     └─ region  ── bbox로 이동
                                                      ├─ 경계 있음: result_key → legaldong_search
                                                      └─ 지역 범위 키 → complexes_by_region
```

- `complex_key`, `pnu`, `ppk`, `jpk`, 법정동 코드는 선행 0을 보존하는 문자열이다.
- 검색 결과가 여러 개면 `result_type`·보조 지역명·주거 유형·사용자 문맥으로 식별한다. 첫 행을 자동으로
  정답 처리하지 않는다.
- 단지 질문에 지역 상품을 반드시 거치거나, 지역 질문에 임의의 대표 단지를 먼저 고르지
  않는다.
- `ppk`와 `jpk`는 상세 질문의 연결 키다. 단지·지역 수준 진단에서 기본 요구사항이 아니다.

## 질문별 최소 출발점

| 질문의 중심 | 기본 출발점 | 추가 상품을 붙이는 조건 |
|---|---|---|
| 규모·연식·주차·학교·주변시설 | 단지 상세 | 위치 그림이 필요할 때만 경계/마커 |
| 단지 거래 분위기 | 단지 상세 + 실거래 | 가격 수준·변화를 말하려면 실제 전용면적 범위를 맞춤 |
| 지역의 주거 구성·시장 상태 | 통합검색 + 법정동 상세 + 지역 단지 목록 | 지정 기간의 가격·거래량을 보려면 지역 실거래를 조회 |
| 가격 수준 | 실거래, 필요 시 산출시세·공시가격 | 공급 평형만 지정되면 실제 전용면적 근거를 확인하거나 전용면적 조건을 질문 |
| 지도·공간 분포 | 법정동 경계 또는 유형 마커/단지 경계 | 텍스트 진단만이면 생략 |

한 상품으로 충분한 질문에 여러 가격 상품을 장식처럼 추가하지 않는다. 반대로 결론의
핵심 범위를 정하려면 식별용 상품 호출을 비용 낭비로 보지 않는다.

## 기준시점과 범위

- 단지 상세와 법정동 상품의 `standard_ym`은 프로필·구성의 기준월이다.
- 단지 상세의 최근 6개월 실거래 값은 단지 전체를 미리 요약한 값이다.
- 실거래 상품은 공개 계약의 최근 36개월 창 안에서 계약일별 행을 제공한다.
- 산출시세는 최신 한 달 스냅샷이고, 공시가격은 현재 공시연도 스냅샷이다.
- 서로 다른 기준월의 값은 각 시점을 표기해 병렬 근거로 쓸 수 있지만, 같은 시계열의
  연속 관측처럼 증감률을 만들지 않는다.

## 페이지와 집계

- `response.data`가 행 목록이고 `response.has_next`가 다음 페이지 여부인 MCP 응답에서는
  각 도구의 허용 `limit`·`offset` 안에서 페이징한다.
- 지역 전체 합계, 분포, 중앙값처럼 모집단을 주장하려면 가능한 페이지를 모두 수집한다.
  한 페이지만 썼다면 `상위 N개`, `조회된 N건`처럼 범위를 낮춘다.
- 법정동의 유형별 단지 수는 이미 계산된 값이다. 동일 법정동 행을 중복 합산하지 않는다.
- 단지 목록의 6개월 매매 요약은 미리 집계한 값으로, 오늘 기준 최근 6개월과 기간이 다를 수 있다. 지정한 기간의 실적은 `realdeal_history`에서 계약일로 조회한다.
- 지역 거래는 법정동이면 `legaldong_code` 10자리, 시군구면 `legaldong_code_prefix` 5자리 중 하나와 `date_from`·`date_to`(최대 12개월)를 보낸다. 다음 offset이 2000을 넘으면 계약월이나 거래구분으로 나누어 전체를 조회한다.
- 빈 값은 0으로 바꾸지 않는다. 정렬 결과의 null-last도 데이터 없음이지 최하위 성과가
  아니다.

## 해석 충돌 방지

- 공급 평형을 전용면적으로 환산하지 않는다. 실제 호의 평형·면적을 확인했더라도 그 호의
  면적을 해당 공급 평형 전체의 면적 집합으로 확대하지 않는다. 실거래는 전용면적 기준으로 설명한다.
- 단지 전체 평균 실거래가는 평당가가 아니다. 면적 혼합값을 특정 평형 가격으로 바꾸지
  않는다.
- 가까운 지하철·학교·병원·공원 값은 접근성의 제한된 대리 지표다. 이동시간, 만족도,
  학군 우열 또는 생활 품질 점수를 직접 뜻하지 않는다.
