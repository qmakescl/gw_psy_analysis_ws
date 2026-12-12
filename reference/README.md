# 기준값

R의 `psych` 패키지로 미리 계산한 값이다. 앱의 결과가 맞는지 확인할 때 쓰며 고치지 않는다.

| 파일 | 내용 |
| --- | --- |
| `item_stats.csv` | 문항별 응답 수, 결측 수, 평균, 표준편차(n−1). **역채점하기 전** 값 |
| `reliability.csv` | 척도별 Cronbach α. `alpha_listwise`는 그 척도의 문항에 모두 답한 사람만, `alpha_pairwise`는 문항 쌍마다 있는 응답을 모두 사용. `alpha_without_reverse`는 역채점을 빠뜨렸을 때의 값(listwise) |
| `item_total.csv` | 문항-나머지 상관(`r_item_rest`)과 문항 제거 시 α. 역채점 후, listwise |

척도 점수는 `service_sample.csv`의 `score_mean` 열과 대조한다.

응답 분포와 `bfi.csv`의 척도 점수는 기준값이 없다. 워크숍의 T5에서 R로 직접 구해 `user_item_freq.csv`, `user_scale_score.csv`라는 **새 파일**로 넣는다.
