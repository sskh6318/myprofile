# 윤성수 | 커리어 소개 페이지

제일기획 정보전략팀에서 시스템 관리 업무를 담당하고 있습니다.

- 페이지 주소: (GitHub Pages 활성화 후 여기에 링크를 적어주세요)
- 파일 구성: `index.html` 하나로 끝. 별도 빌드나 외부 라이브러리가 없습니다.

## 로컬에서 확인

```bash
open index.html
```

## GitHub Pages로 배포

1. GitHub에서 새 저장소를 만듭니다. (예: `myprofile`)
2. 이 폴더를 올립니다.

   ```bash
   git init
   git add .
   git commit -m "커리어 소개 페이지 추가"
   git branch -M main
   git remote add origin https://github.com/<사용자명>/<저장소명>.git
   git push -u origin main
   ```

3. 저장소 **Settings → Pages → Build and deployment**에서
   Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 지정하고 저장합니다.
4. 1~2분 뒤 `https://<사용자명>.github.io/<저장소명>/` 에서 열립니다.

> 저장소 이름을 `<사용자명>.github.io`로 만들면 주소가 `https://<사용자명>.github.io/` 로 짧아집니다.

## 테마

우측 상단 버튼으로 다크 / 라이트 모드를 전환할 수 있습니다.
처음 방문 시에는 OS 설정을 따르고, 버튼으로 한 번 고르면 그 선택이 브라우저에 저장됩니다.
