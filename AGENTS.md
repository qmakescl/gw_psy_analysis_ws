# 작업 지침 (research-app)

- 설명은 한국어로, 심리학 대학원생이 알아듣게 한다. 전문 용어는 처음 나올 때 한 줄로 풀이한다.
- 구현은 `docs/PRD.md`와 `docs/implementation-plan.md`를 따른다. 두 문서에 없는 기능과 패키지는 넣지 말고 먼저 묻는다.
- 한 번에 작업 하나(T1, T2 …)만 하고 멈춘다.
- 계산을 만들거나 바꿀 때는 `reference/`의 기준값과 비교하는 테스트를 먼저 쓴다.
- 가상환경은 이 폴더의 `.venv`만 쓴다. 없으면 이 폴더에서 `uv venv --python 3.12`로 만들고 `uv pip install -r requirements.txt`로 설치한다. `uv init`은 쓰지 않는다.
- 테스트는 `.venv/bin/python -m pytest`, 앱은 `.venv/bin/python -m streamlit run app.py`로 실행한다. Windows에서는 `.venv/bin/python`을 `.venv\Scripts\python`으로 바꾼다.
- 테스트를 통과시키려고 `data/`, `reference/`, 허용 오차를 고치지 않는다.
- 잘못된 자료로 시험할 때는 테스트 안에서 사본을 만든다. `data/`에 파일을 더하지 않는다.
- `data/codebook_bfi.csv`의 `reverse` 칸은 연구자가 직접 채운다. 대신 채우거나 답을 먼저 제안하지 않는다. 비어 있으면 알린다.
- 결측 처리, 역채점, 점수 계산 방식을 스스로 정하지 않는다. 문서에 없으면 묻는다.
- 코드 작업을 마치면 바꾼 것과 확인한 값을 3줄로 요약한다.
