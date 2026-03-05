# 모어댄하우스 공간정보 수집 폼

## Vercel 배포 방법 (따라하기)

### 1단계: GitHub에 올리기

1. [github.com](https://github.com) 로그인
2. 우측 상단 **+** → **New repository**
3. 이름: `mth-collect` → **Create repository**
4. 이 폴더의 파일들을 업로드:
   - GitHub 저장소 페이지에서 **"uploading an existing file"** 클릭
   - 이 폴더 안의 모든 파일/폴더를 드래그앤드롭
   - **Commit changes** 클릭

### 2단계: Vercel 배포

1. [vercel.com](https://vercel.com) 접속 → GitHub으로 로그인
2. **Add New → Project**
3. `mth-collect` 저장소 선택 → **Import**
4. 설정은 건드리지 말고 → **Deploy** 클릭
5. 2~3분 기다리면 완료!
6. URL 받기: `https://mth-collect-xxxxx.vercel.app`

### 3단계: 스마트폰에서 앱처럼 쓰기

- **iPhone**: Safari에서 URL 접속 → 공유(□↑) → "홈 화면에 추가"
- **Android**: Chrome에서 URL 접속 → 메뉴(⋮) → "홈 화면에 추가"

## 파일 구조

```
mth-collect/
├── package.json          # 프로젝트 설정
├── public/
│   └── index.html        # HTML 템플릿
├── src/
│   ├── index.js          # 진입점
│   └── App.jsx           # 폼 전체 코드
├── .gitignore
└── README.md
```

## 임시저장

- 브라우저 localStorage에 자동 저장됩니다
- 같은 브라우저에서 접속하면 이어서 작성 가능
- 비밀번호로 보호됩니다
