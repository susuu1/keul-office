# 클 비서실 (keul-office)

비서실 대시보드를 휴대폰에 설치해 쓰기 위한 정적 웹앱입니다.
공개 저장소이므로 대시보드의 스타일·본문·스크립트는 **PIN 기반으로 암호화**되어 있고
(`index.html` 안의 `B64` 값), 브라우저에서 PIN을 입력해야만 Web Crypto로 복호화되어 화면에 나타납니다.
저장소 안의 어떤 파일에도 평문 개인정보가 들어 있지 않습니다.

- 배포 주소: https://susuu1.github.io/keul-office/
- 구성: `index.html`(암호화된 대시보드 + 잠금 화면), `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`
- GitHub Pages 게시 브랜치: `gh-pages` (저장소 설정 → Pages → Deploy from a branch → gh-pages / (root))

## 업데이트 방법

원본 대시보드가 바뀌면 암호문을 다시 만들어 두 브랜치(`main`, `gh-pages`)에 함께 올립니다.

```
python3 work/keul-office-build/build.py     # index.html, manifest.json, sw.js, 아이콘 재생성
cd work/keul-office && git add -A && git commit -m "대시보드 갱신"
git push origin main && git push origin main:gh-pages
```
