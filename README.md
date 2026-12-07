# market-view

주식 · 리서치 대시보드의 정적 배포본입니다. GitHub Pages: https://jaewonsong09-beep.github.io/market-view/

- `index.html` — 대시보드 화면 (자체 완결형, 외부 빌드 없음)
- `data.json` — 화면이 먼저 읽는 정적 스냅샷 (지수·금리·섹터·수급·리포트·시장 리뷰)
- `.nojekyll` — Jekyll 처리 생략

이 폴더의 파일은 대시보드 빌드(`web-dashboard/scripts/build_docs.py`, `update_docs_data.py`)가 만들어 내는 산출물이며, 직접 고치지 않습니다.
