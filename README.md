# 연구자용 심리측정 앱 워크숍 실습 폴더

코딩 에이전트(Google Antigravity)로 **연구자용 심리측정 분석 앱**을 만드는 워크숍의 시작 폴더다. 앱 코드는 들어 있지 않다. 참여자가 PRD와 구현계획서를 쓰고, 에이전트에게 작업을 하나씩 맡겨 만든다.

## 준비물

- Git, [uv](https://docs.astral.sh/uv/), R
- Google Antigravity

## 시작하기

폴더를 먼저 받고, 그 안에 가상환경을 만든다. `.venv`가 있는 다른 폴더 안에서는 받지 않는다.

```bash
git clone https://github.com/qmakescl/gw_psy_analysis_ws.git research-app
cd research-app
uv venv --python 3.12
uv pip install -r requirements.txt
```

설치를 확인한다. 처음에는 30초쯤 걸릴 수 있고, 오류 문구 없이 끝나면 된다.

```bash
.venv/bin/python -c "import pingouin"        # macOS
.venv\Scripts\python -c "import pingouin"    # Windows
```

그다음 Antigravity에서 `research-app` 폴더 **전체**를 연다.

## 들어 있는 것

| 위치 | 내용 |
| --- | --- |
| `AGENTS.md` | 에이전트가 항상 따르는 작업 규칙 |
| `.agents/skills/psy-research-app/` | PRD와 구현계획서를 만드는 전용 스킬 |
| `data/` | 실습 자료와 문항표. 설명은 `data/README.md` |
| `reference/` | R로 미리 계산한 기준값. 설명은 `reference/README.md` |
| `docs/앱요약.md` | 1단계에서 채우는 양식. PRD, 구현계획서, 검증 기록도 `docs/`에 만든다 |
| `requirements.txt` | 필요한 Python 패키지 |

워크숍을 진행하면 `app.py`, `engine/`, `tests/`가 생긴다.

## 주의

- **실제 연구 자료를 이 폴더에 넣지 않는다.** 에이전트가 읽어 외부 서버로 보낼 수 있다.
- `data/codebook_bfi.csv`의 `reverse` 칸은 처음에는 비어 있다. 워크숍의 활동 2-1에서 연구자가 직접 채운다.
- `reference/`의 기존 파일은 고치지 않는다. 새 기준값은 새 파일로 더한다.

## 자료 출처

`bfi.csv`는 R 패키지 `psych`의 `bfi` 자료(SAPA 프로젝트, IPIP 문항)다. `service_sample.csv`는 사전과정 검사 앱의 합성 자료다.
