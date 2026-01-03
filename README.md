# 전라남도 & 광주 지역 배관막힘 업체 안내 사이트

## 프로젝트 구조

이 리포지토리는 전라남도 및 광주광역시 지역별 배관막힘 업체 안내 사이트를 관리합니다.

```
homepageJeollanam-do/
├── gwangju/          # 광주광역시
├── mokpo/            # 목포시 (예정)
├── yeosu/            # 여수시 (예정)
├── suncheon/         # 순천시 (예정)
└── ...               # 기타 지역
```

## 각 지역별 Netlify 사이트

- **광주광역시**: https://bananagwangju.netlify.app
- **목포시**: (예정)
- **여수시**: (예정)
- **순천시**: (예정)

## 개발 방법

### 로컬 개발

```bash
cd gwangju  # 또는 다른 지역 폴더
npm install
npm run dev
```

### 빌드

```bash
npm run build
```

### Netlify 배포

각 지역별로 Netlify 사이트를 생성하고, 이 리포지토리를 연결합니다.
- Base directory: `gwangju` (또는 해당 지역 폴더)
- Build command: `npm run build`
- Publish directory: `out`

## 기술 스택

- Next.js 16
- React 19
- TypeScript
- Tailwind CSS 4
- Netlify
