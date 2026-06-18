# 메디힘 오피스 청결 관리 안내

메디힘 오피스의 쾌적한 환경을 함께 만들기 위한 청결 관리 안내 페이지입니다.

## 파일 구조

```text
medihim-office-cleanliness/
├─ index.html
├─ assets/
│  └─ medihim-logo.png
├─ README.md
├─ .gitignore
└─ 404.html
```

## GitHub Pages 배포 방법

1. GitHub에서 새 저장소를 생성합니다.
2. 이 폴더의 파일을 저장소 최상위에 업로드합니다.
3. 저장소의 `Settings`로 이동합니다.
4. 왼쪽 메뉴에서 `Pages`를 선택합니다.
5. `Build and deployment`의 Source를 `Deploy from a branch`로 설정합니다.
6. Branch는 `main`, Folder는 `/ (root)`를 선택합니다.
7. `Save`를 누릅니다.
8. 잠시 후 생성된 GitHub Pages 주소로 접속합니다.

## 수정 방법

- 문구 수정: `index.html`
- 로고 교체: `assets/medihim-logo.png`
- 대표 브랜드 컬러: `index.html`의 `:root` 안 `--primary`

현재 대표 브랜드 컬러는 `#16A2B5`입니다.

## 로컬 미리보기

`index.html` 파일을 브라우저에서 직접 열면 확인할 수 있습니다.
