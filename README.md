# 자연어 이미지 검색기

빨간 원을 찾을 때 색이 같은 사각형과 모양이 같은 파란 원 중 무엇을 더 헷갈릴까?

## 데이터

색·도형·위치를 조합한 64×64 그림과 한국어 설명을 만든다. 일부 조합은 평가에만 쓴다.

## 설계

이미지 패치와 문장 → 소형 ViT와 텍스트 인코더 → 벡터 정규화 → 유사도 순위

## 평가

Recall@1과 Recall@5를 양방향으로 측정한다. 여러 정답이 있는 경우 일치하는 조합을 모두 정답으로 인정한다.

## 개발 환경

Python 3.12 환경에서 아래 명령으로 시작한다.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

실험은 `notebooks/`, 모델 코드는 `src/`, 검증 코드는 `tests/`에 둔다. `data/`와 `checkpoints/`에는 로컬 데이터와 학습 가중치만 보관한다.
