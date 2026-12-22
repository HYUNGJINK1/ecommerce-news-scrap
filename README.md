# 이커머스 신문 스크랩

온라인과 오프라인 유통 기사를 매일 골라 핵심 숫자와 짧은 요약으로 정리하는 정적 웹사이트입니다.

- `days/YYYY-MM-DD.json`: 하루치 스크랩
- `base.css`: 디자인
- `build.py`: `days/`를 읽어 `docs/`에 웹사이트를 만듭니다
- `docs/`: GitHub Pages가 보여주는 결과물 (직접 고치지 않습니다)

```bash
python3 build.py https://hyungjink1.github.io/ecommerce-news-scrap
```

GitHub Pages 설정: Settings → Pages → Deploy from a branch → `main`, `/docs`

기사 제목은 원문 그대로 옮기고 요약은 AI(Claude)가 새로 씁니다. 기사의 저작권은 각 언론사에 있습니다.
