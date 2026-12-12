# 구현계획서 틀

```markdown
# 구현계획서: <앱 이름>

- 기준 문서: docs/PRD.md <버전> · 작성일: YYYY-MM-DD

## 1. 기술 구성
| 역할 | 선택 | 이유 |
| --- | --- | --- |

## 2. 파일 구조
- app.py — 화면
- engine/ — 자료 읽기와 계산. 화면 코드를 쓰지 않는다
- tests/ — 기준값 대조

### 준비와 실행
- 설치: `uv venv --python 3.12`, `uv pip install -r requirements.txt` (이미 `.venv`가 있으면 건너뛴다)
- 테스트: `.venv/bin/python -m pytest` (`pytest`만 쓰면 engine 폴더를 찾지 못할 수 있다)
- 앱 열기: `.venv/bin/python -m streamlit run app.py`
- Windows에서는 `.venv/bin/python`을 `.venv\Scripts\python`으로 바꾼다

## 3. 작업 목록
### T1. <사용자가 보게 되는 결과로 이름 짓기>
- PRD: FR-1
- 만드는 것: <파일과 기능>
- 사용할 함수: <패키지.함수>
- 확인 방법: <입력 파일> → <값> = <reference/의 파일과 열>, 오차 <±0.001>
- 하지 않는 것: <다음 작업으로 넘기는 것>

## 4. PRD와 작업 대응
| PRD 요구사항·완료 기준 | 작업 |
| --- | --- |

## 5. 금지 사항
- 작업 하나를 마치면 멈춘다
- PRD 8절의 기능을 만들지 않는다
- 테스트를 통과시키려고 기준값 파일이나 허용 오차를 고치지 않는다
- 기준값으로 확인하지 않은 계산식을 화면에 내지 않는다
- 문항표의 `reverse`를 에이전트가 채우거나 바꾸지 않는다

## 6. 정해야 할 것
```

## 기본 기술 구성 (사용자가 정하지 않았을 때 제안)

| 역할 | 제안 | 이유 |
| --- | --- | --- |
| 화면 | Streamlit | Python 파일 하나로 업로드·표·내려받기 화면을 만든다 |
| 자료 처리, 평균·상관 | pandas | 널리 쓰이고 R과 대조하기 쉽다 |
| Cronbach α | `pingouin.cronbach_alpha` | 검증된 함수. 결측 처리는 `nan_policy`로 **반드시 직접 지정**한다(기본값은 pairwise) |
| 테스트 | pytest | 기준값 대조를 명령 하나로 반복한다 |

`pingouin`에는 문항-나머지 상관 함수가 없다. 역채점한 문항과 나머지 문항 합을 만들어 `pandas.Series.corr`로 구하고 기준값과 대조한다. 문항 제거 시 α는 문항을 하나씩 빼고 `cronbach_alpha`를 다시 부른다.

문항표의 `reverse`가 아직 비어 있어 α를 확인할 수 없으면, 모두 0으로 둔 **사본**으로 계산해 `reference/reliability.csv`의 `alpha_without_reverse`와 대조한다. 결측 처리가 맞는지는 이것으로 먼저 확인할 수 있다.

## 첫 작업 지시문

보고할 때 아래 형식으로 준다. `/plan`은 Antigravity에서 코드를 바꾸기 전에 계획을 보여 주고 멈추게 하는 명령이다. 다른 에이전트라면 그 도구의 계획 모드를 쓴다.

```text
/plan docs/PRD.md와 docs/implementation-plan.md를 읽고 T1만 구현할 계획을 세워 줘.
T2 이후는 하지 마. 테스트를 먼저 쓰고, 그 다음 코드를 써.
완료 기준: <T1의 확인 방법>
```

다음 작업도 같은 형식으로 지시한다고 알려 준다. 작업 번호와 완료 기준을 바꾸고, "앞 작업의 테스트도 그대로 통과해야 해"를 더한다.
