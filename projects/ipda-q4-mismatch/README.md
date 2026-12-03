# 프로젝트 1. IPDA / Q4 프라이머·프로브 불일치

주 프로젝트이다. 상태: 계획. 코드를 쓰지 않았고, 서열을 받지 않았고, 결과가 없다. 예상 작업량은 6–10주이다. 그 주 수는 일정이 아니다. 공개 페이지: [index.html](index.html). 그 페이지의 절차 그림은 계획의 도식이고, 예측 실패율이 아니다.

## 질문

IPDA와 Q4의 프라이머·프로브가 서열 불일치 때문에 결합에 실패하는 비율은, HIV-1 아형과 지역에 따라 얼마나 다른가. 공개된 실패 사례에 맞춘 결합 실패 모형으로 그 비율을 예측할 수 있는가. 그 예측은 축퇴 프라이머(degenerate primer) 제안을 어디까지 뒷받침하는가.

실험으로 새 프라이머를 확인하는 일은 이 프로젝트에 없다. 그 확인은 습식 실험이 필요하고, 이 저장소에는 습식 실험 공동연구자가 없다.

## 왜 이 질문인가

온전한 프로바이러스 수와 재출현 시간의 연관이 약한 이유 중 하나는, 측정이 서열 다형성에서 빠지기 때문이다. 아래 숫자는 출판된 결과이다. 이 폴더가 다시 계산한 값이 아니다.

- 북미 아형 B 코호트에서 IPDA가 13/46 (28%) 실패했다. 13건 모두에서 프로브 불일치 또는 프라이머 3′ 말단 불일치가 확인되었다. 재료가 있어 시험한 11건 모두에서 복제 가능한 바이러스가 회수되었다. 실패를 빼면 IPDA와 QVOA의 상관이 ρ = 0.03 (p = 0.83)에서 ρ = 0.35 (p = 0.07)로 바뀌었다. Kinloch 등, *Nature Communications* 2021. <https://doi.org/10.1038/s41467-020-20442-3>
- 다른 39명에서는 IPDA 프라이머·프로브 실패가 7/39 (18%)였다. Gaebler 등, *Journal of Virology* 2021. <https://journals.asm.org/doi/10.1128/jvi.01986-20>
- 아형 A1/D에는 축퇴 염기를 넣은 IPDA-A1D가 필요했다. Lee 등, *Nature Communications* 2024. <https://www.nature.com/articles/s41467-024-48985-9>
- 현재의 불일치 기준이 실험적 성공을 맞힌 민감도는 18–53%였다. 정의 세 개가 53%, 47%, 18%이고, 특이도는 67%, 67%, 100%이다. 실패를 맞힌 민감도가 아니다. Arikatla 등, *Viruses* 2025. <https://pubmed.ncbi.nlm.nih.gov/41305478/>
- 표적 4개와 차세대 염기서열을 쓰는 Q4PCR / Q4ddPCR는 변이에 덜 민감하다. Q4ddPCR는 99개 시료 중 93개(94%)를 정량했다. Gaebler 등, *Journal of Experimental Medicine* 2019, <https://pubmed.ncbi.nlm.nih.gov/31350309/>. Scheck 등, *Nature Communications* 2026, <https://www.nature.com/articles/s41467-026-69413-0>

3′ 말단 불일치는 Kinloch 등의 실패에서 반복되므로, 모형은 불일치의 개수와 함께 위치, 특히 3′ 말단에 가중치를 둔다. 가중치의 숫자는 아직 정하지 않았다.

## 계획된 방법

아직 실행하지 않았다.

1. IPDA와 Q4의 프라이머·프로브 서열을 인용 논문에서 옮긴다. 이 README에 서열을 미리 적지 않는다. 옮기는 순간 출처 문장과 함께 기록한다.
2. 아래 「자료」의 공개 서열을 받는다. 원본 파일은 커밋하지 않는다. 접근 날짜와 검색 조건을 [data/README.md](data/README.md)에 적는다.
3. 각 서열의 결합 자리에서 불일치 개수와 위치를 센다. 3′ 말단을 따로 표시한다.
4. 위치와 개수에 가중치를 두는 결합 실패 모형을 만든다. 맞추는 데 쓸 공개 실패 사례와 확인에 쓸 사례를, 모형을 보기 전에 문서로 고정한다. 지금은 그 분할을 정하지 않았다.
5. 확인에 쓰는 사례는 위의 Kinloch, Gaebler 2021, Lee, Arikatla 보고이다. 이 목록 밖의 실패율을 검증 정답처럼 만들지 않는다.
6. 아형과 지역별 예측 실패율을 표로 정리한다. 그림은 그 표가 생긴 뒤에만 만든다.
7. 축퇴 프라이머 서열을 제안으로 적는다. 제안은 계산 결과로 표시하고, 실험으로 확인된 프라이머로 표시하지 않는다.

코드 파일은 아직 없다. `requirements.txt`의 패키지는 주석이며, 설치하거나 실행하지 않았다.

## 자료

완전히 공개된 자료에서 시작한다.

- [Los Alamos HIV Sequence Database](https://www.hiv.lanl.gov/)
- Scheck 등(2026)이 보고한 GenBank 거의 전장 프로바이러스 서열. 접근 번호 범위: MN090187–MN090943, MT189273–MT191008, MT191115–MT191120, MW059111–MW059266, MW059441–MW059533, MW059602–MW059688, MW060242–MW063069
- Lu 등(2018)이 보고한 범위: MK114635–MK116224. <https://pmc.ncbi.nlm.nih.gov/articles/PMC6275529/>

받지 않는 자료:

- ACTG A5345 개인 수준 자료. SDAC에 요청하고 ACTG 승인이 필요하다.
- Einkauf 등(2022) 프로바이러스 서열. 공개되어 있지 않고 코드화된 조직 협약이 필요하다. 통합 위치 표는 논문 보충표에 있다.

소속이 없으면 기관 서명을 받기 어려울 수 있다. 그래서 그 두 자료는 시작 조건이 아니다.

같이 적어 두는 공개 자원이다. 이 프로젝트의 입력으로 이미 골랐다는 뜻은 아니다.

- [Retrovirus Integration Database](https://rid.cancer.gov/)
- GEO: [GSE144334](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE144334), [GSE168337](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE168337), [GSE187515](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE187515), [GSE268010](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268010), [GSE290636](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE290636)

## 한계

- 예측 실패율은, 나오게 되면, 서열 불일치의 계산이다. 실험에서 그 서열이 빠지는지는 습식 실험으로만 알 수 있다. 그 예측은 아직 없다.
- 혈액에서 온 공개 서열이 조직 저장소를 대표하지 않는다. 림프구의 1–2%만 순환하고, 98% 넘는 림프구는 조직에 있다 (Massanella와 Richman, *JCI* 2016, <https://pmc.ncbi.nlm.nih.gov/articles/PMC4731179/>).
- 실험실마다 ‘온전한’의 정의가 다르다 (White 등, *PLoS Pathogens* 2022, <https://pubmed.ncbi.nlm.nih.gov/36074794/>).
- 이 분석이 재출현 시간을 예측하는 식을 만들지는 않는다. 그 질문의 이론적 상한은 [프로젝트 2](../rebound-ceiling/README.md)이다.
