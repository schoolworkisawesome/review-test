# PLAY LOG

게임 리뷰를 공유하는 홈페이지입니다. (HTML/CSS/JavaScript, 파일 1개)

## 폴더 구성
- `index.html` : 홈페이지 전체 (빌드 과정 없음)
- `README.md` : 이 안내 파일

## GitHub에 올리기
1. GitHub에서 새 저장소(Repository)를 만듭니다. (예: `play-log`)
2. 저장소 화면에서 **uploading an existing file**을 눌러 `index.html`, `README.md`를 끌어다 놓습니다.
3. **Commit changes**를 누르면 업로드가 끝납니다.

## Vercel로 배포하기
1. https://vercel.com 에 GitHub 계정으로 로그인합니다.
2. **Add New → Project**를 누르고 방금 만든 저장소를 **Import** 합니다.
3. 설정은 건드리지 않고 **Deploy**를 누릅니다. (Framework Preset: Other, Build Command/Output Directory는 비워 둡니다.)
4. 1분 안에 `https://저장소이름.vercel.app` 주소가 만들어집니다.

## 수정하는 방법
GitHub에서 `index.html`을 수정하고 Commit 하면 Vercel이 자동으로 다시 배포합니다.
