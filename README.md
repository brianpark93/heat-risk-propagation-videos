# 시설 간 위험 전파 모형: 영상 모음

열이 뜨거운 곳에서 차가운 곳으로 퍼지듯, 재난으로 인한 고장이 시설에서 시설로 퍼지는 **시각**을 계산하는 모형의 결과 영상입니다. 퍼지는 속도는 과거 사고에 맞춘 값이 아니라 거리, 수심, 부피 같은 물리량으로 정합니다.

### ▶ [재생바를 움직이며 보기](https://brianpark93.github.io/heat-risk-propagation-videos/) · [Watch in English](https://brianpark93.github.io/heat-risk-propagation-videos/?lang=en)

이 페이지의 움직이는 그림은 미리보기(GIF)라 멈추거나 되돌릴 수 없습니다. 그림을 누르면 재생바가 있는 영상으로 갑니다. 위에서부터 차례로 보면 이야기가 이어집니다.

| | 영상 | 한국어 | English |
|---|---|---|---|
| 1 | [한눈에 보는 원리](#v1) | [mp4](ko/01_concept.mp4) · [gif](ko/01_concept.gif) | [mp4](en/01_concept.mp4) · [gif](en/01_concept.gif) |
| 2 | [오송, 실제 위성사진](#v2) | [mp4](ko/10_satellite.mp4) · [gif](ko/10_satellite.gif) | [mp4](en/10_satellite.mp4) · [gif](en/10_satellite.gif) |
| 3 | [오송, 지형 위로 퍼지는 물](#v3) | [mp4](ko/03_osong_map.mp4) · [gif](ko/03_osong_map.gif) | [mp4](en/03_osong_map.mp4) · [gif](en/03_osong_map.gif) |
| 4 | [오송, 강에서 지하차도까지](#v4) | [mp4](ko/04_osong_chain.mp4) · [gif](ko/04_osong_chain.gif) | [mp4](en/04_osong_chain.mp4) · [gif](en/04_osong_chain.gif) |
| 5 | [5,000번 돌려보기](#v5) | [mp4](ko/05_osong_draws.mp4) · [gif](ko/05_osong_draws.gif) | [mp4](en/05_osong_draws.mp4) · [gif](en/05_osong_draws.gif) |
| 6 | [티턴 댐 붕괴 (미국, 1976)](#v6) | [mp4](ko/06_teton.mp4) · [gif](ko/06_teton.gif) | [mp4](en/06_teton.mp4) · [gif](en/06_teton.gif) |
| 7 | [세인트프랜시스 댐 붕괴 (미국, 1928)](#v7) | [mp4](ko/07_stfrancis.mp4) · [gif](ko/07_stfrancis.gif) | [mp4](en/07_stfrancis.mp4) · [gif](en/07_stfrancis.gif) |
| 8 | [17개 사고, 35개 도달 시각](#v8) | [mp4](ko/08_transfer.mp4) · [gif](ko/08_transfer.gif) | [mp4](en/08_transfer.mp4) · [gif](en/08_transfer.gif) |
| 9 | [강남역 시설망 시연](#v9) | [mp4](ko/09_gangnam.mp4) · [gif](ko/09_gangnam.gif) | [mp4](en/09_gangnam.mp4) · [gif](en/09_gangnam.gif) |
| 10 | [격자에서 앞머리 모양 (방법 점검)](#v10) | [mp4](ko/02_lattice.mp4) · [gif](ko/02_lattice.gif) | [mp4](en/02_lattice.mp4) · [gif](en/02_lattice.gif) |

<a id="v1"></a>
## 1. 한눈에 보는 원리

시설은 점, 연결은 선입니다. 하수관이 먼저 고장 나면 선을 따라 빨간 막대가 차오르고, 이웃의 상태 u가 0.5에 닿는 순간 그 시설도 고장 나서 다음 시설로 퍼뜨립니다. 지하철역과 건물은 양쪽에서 동시에 영향을 받아 혼자일 때보다 빨리 무너집니다. 여기 나오는 분 단위 숫자만 **예시 값**입니다.

[![한눈에 보는 원리](ko/01_concept.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v1)

<a id="v2"></a>
## 2. 오송, 실제 위성사진

같은 장소를 찍은 실제 위성사진 두 장이 번갈아 나옵니다. 2023년 6월 16일(홍수 전)과 7월 21일(홍수 6일 뒤)입니다. 노란 동그라미 안을 보면 강가의 초록(풀)이 갈색(흙)으로 바뀝니다. 주황 선이 궁평2지하차도, X가 임시제방이 무너진 곳입니다.

[![오송, 실제 위성사진](ko/10_satellite.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v2)

<a id="v3"></a>
## 3. 오송, 지형 위로 퍼지는 물

30 m 칸 5,354개를 모두 노드로 보고 같은 식을 돌린 결과입니다. 모형에는 08:09 제방 붕괴만 알려줬습니다. 지하차도 유입은 모형 11분 / 실제 18분, 완전 침수는 모형 34분 / 실제 31분입니다. 식에 물의 총량이 없어서 침수 면적은 계속 넓어집니다. **퍼지는 순서와 시각**을 보는 지도이지 최종 침수 범위가 아닙니다.

[![오송, 지형 위로 퍼지는 물](ko/03_osong_map.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v3)

<a id="v4"></a>
## 4. 오송, 강에서 지하차도까지

같은 사고를 노드 10개짜리 한 줄로 단순하게 본 것입니다. 유입 중앙값 15분(실제 18분), 완전 침수 중앙값 40분(실제 31분)이고, 회색 띠가 입력 불확실성입니다. 노드 위치는 직선으로 단순화해 그렸습니다.

[![오송, 강에서 지하차도까지](ko/04_osong_chain.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v4)

<a id="v5"></a>
## 5. 5,000번 돌려보기

거칠기, 수심, 경사처럼 정확히 모르는 값을 범위 안에서 무작위로 뽑아 5,000번 계산합니다. 답이 얼마나 흔들리는지, 실제 기록(빨간 선)이 그 안에 드는지 볼 수 있습니다.

[![5,000번 돌려보기](ko/05_osong_draws.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v5)

<a id="v6"></a>
## 6. 티턴 댐 붕괴 (미국, 1976)

홍수가 251 km를 내려간 사고입니다. 파랑이 모형, 빨강이 실제입니다. 10곳 모두 실제의 2배 이내로 맞았습니다. 회색 점선은 과거 사고로 맞춘 비율을 썼을 때인데, 먼 곳일수록 크게 빗나갑니다.

[![티턴 댐 붕괴 (미국, 1976)](ko/06_teton.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v6)

<a id="v7"></a>
## 7. 세인트프랜시스 댐 붕괴 (미국, 1928)

78 km 구간입니다. 7곳 중 6곳이 2배 이내이고, 댐 바로 아래 첫 지점은 모형이 너무 빨랐습니다. 이 사고는 비교 방법도 6곳을 맞혔습니다.

[![세인트프랜시스 댐 붕괴 (미국, 1928)](ko/07_stfrancis.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v7)

<a id="v8"></a>
## 8. 17개 사고, 35개 도달 시각

침수, 댐 붕괴, 터널 연기, 유해가스, 산불을 한 장에 모았습니다. 실제의 2배 이내로 맞힌 개수가 이 논문 27/35, 비교 방법 10/35입니다. 산불과 가스에서는 빗나간 것도 그대로 보입니다.

[![17개 사고, 35개 도달 시각](ko/08_transfer.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v8)

<a id="v9"></a>
## 9. 강남역 시설망 시연

시설 224개, 물 연결 264개에 적용한 모습입니다. 지도의 모든 건물을 계산한 것이 아닙니다. 하수관 수위계에서 300 m 안(점선 원)에 있고 지하층이 있는 강남구 건물만 넣었습니다. 원의 왼쪽 절반이 비어 있는 것은 그쪽이 서초구라 자료에 없기 때문이지, 안전하다는 뜻이 아닙니다. **검증이 아니라 시연**입니다. 색은 모형의 계산값이며, 그 건물이나 역이 실제로 피해를 입었다는 기록이 아닙니다. 끝까지 색이 안 변하는 도로는 시설망에서 하수관과 연결되어 있지 않은 곳입니다.

[![강남역 시설망 시연](ko/09_gangnam.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v9)

<a id="v10"></a>
## 10. 격자에서 앞머리 모양 (방법 점검)

격자로 계산하면 방향에 따라 속도가 달라집니다. 이 논문의 식은 대각선에서 최대 약 1.3배 빠르고, 최단경로 방식은 약 0.7배로 느립니다. 실제 값(점선 원)은 둘 사이에 있습니다.

[![격자에서 앞머리 모양 (방법 점검)](ko/02_lattice.gif)](https://brianpark93.github.io/heat-risk-propagation-videos/#v10)

## 자료 출처

- 오송 사고 시각: 국무조정실 감찰 결과(2023-07-28). 미호강 수위: WAMIS 3011665
- 위성사진: Contains modified Copernicus Sentinel data 2023 (10번 파일), Esri World Imagery (03, 04번 파일)
- 지형: Copernicus GLO-30 (오송), AWS Terrain Tiles (티턴, 세인트프랜시스)
- 도로·철도·건물: © OpenStreetMap contributors
