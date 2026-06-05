# 🛒 쇼핑 리스트 앱

바닐라 JavaScript로 만든 심플한 쇼핑 리스트 웹앱입니다. 빌드 과정이나 의존성 없이 HTML 파일 하나로 동작합니다.

🔗 **배포 주소:** https://shopping-listapp-rho-seven.vercel.app/

## 기능

- ➕ 항목 추가 (입력 후 `추가` 버튼 또는 Enter)
- ✅ 항목 체크 / 체크 해제
- ❌ 항목 삭제
- 🧹 완료된 항목 한 번에 비우기
- 📊 전체 / 남은 항목 개수 표시
- 💾 `localStorage`에 자동 저장 — 새로고침해도 목록 유지

## 사용 방법

`index.html` 파일을 브라우저에서 열기만 하면 됩니다.

```bash
# 또는 로컬 서버로 실행
python -m http.server
```

## 배포 (Vercel)

이 저장소를 Vercel에 연결하면 자동으로 정적 사이트로 배포됩니다.
Vercel은 루트 URL에서 `index.html`을 진입점으로 사용하므로 별도 설정이 필요 없습니다.

## 기술 스택

- HTML / CSS / Vanilla JavaScript
- 브라우저 `localStorage` (데이터 영속화)
