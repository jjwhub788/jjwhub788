# 안녕하세요, jiwony입니다 👋

사용자가 원하는 정보를 더 쉽게 찾을 수 있도록 검색 품질을 개선하는 데 관심이 있습니다. Python으로 다국어 데이터를 다루고, 검색 결과가 달라지는 원인을 실험으로 확인합니다.

## [K-Search Gap · 다국어 관광정보 검색 개선](https://github.com/jjwhub788/multilingual-search-optimization)

한국어 설명에만 있는 관광지 특징을 영어와 일본어 설명에도 추가하면, 그 특징으로 검색했을 때 원하는 장소를 더 잘 찾을 수 있을까요?

**제가 맡은 부분**은 한국관광공사 TourAPI를 활용한 연구 전 과정입니다. 팀원은 AI Hub 데이터를 담당했습니다.

- **데이터 구축** · 한국어·영어·일본어 관광정보를 수집하고 정제한 뒤, 같은 관광지를 소개하는 문서를 언어별로 연결했습니다.
- **검색 평가** · 문서 18,038건을 대상으로 BGE-M3 기반 검색을 구현하고, 관광지 100곳에 대한 검색어 600개로 성능을 평가했습니다.
- **개선 실험** · 누락된 정보만 골라 보완하는 방식과 전체 번역, 두 방식을 섞어 쓰는 전략을 비교했습니다.

### 정보 보완 전후 검색 결과

누락된 정보를 선별해 보완한 뒤, 정답 관광지가 검색 결과 1위에 나온 비율(R@1)을 비교했습니다.

| 자체 평가 대상 | 보완 전 | 보완 후 |
| --- | ---: | ---: |
| 전체 검색어 600개 | 54.67% | 56.17% |
| 그중 정보가 부족한 집단 219개 | 24.66% | 33.33% |

정보가 부족한 집단에서 1위 성공률이 **8.68%p** 올랐습니다. 이 결과를 바탕으로 번역 분량이 제한될 때 어떤 문서를 먼저 보완하면 좋을지도 실험했습니다.

[실험 설계와 결과](https://github.com/jjwhub788/multilingual-search-optimization#readme) · [TourAPI 데이터 처리 코드](https://github.com/jjwhub788/multilingual-search-optimization/tree/HEAD/data/raw/tourapi) · [검색 및 평가 코드](https://github.com/jjwhub788/multilingual-search-optimization/tree/HEAD/src)

## 알고리즘 연습

Java로 풀어 본 [백준 문제 풀이](https://github.com/jjwhub788/coding_test)를 기록하고 있습니다.
