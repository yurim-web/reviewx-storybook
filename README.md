# ReviewX Storybook

ReviewX 프로젝트의 UI 컴포넌트 문서화 Storybook입니다.

## 구성

- **Tech Stack** : Next.js 15 · React 19 · TypeScript · CSS Modules
- **Storybook** : v8.6.14

## 컴포넌트 구조

| 영역 | 설명 |
|------|------|
| `Manager/GA` | 일반 관리자 대시보드, 캠페인 반려/신고, 회원 관리 |
| `Manager/SA` | 최고 관리자 대시보드, 정산, 회원 관리 |
| `Manager/Common` | 공통 테이블, 차트, 태그 컴포넌트 |
| `Partner` | 파트너 캠페인 신청 카드, 캠페인 등록 폼 |
| `User` | 리뷰어 캠페인 상세, 마이페이지, 포인트 |
| `Common` | 휴대폰 인증, 계정 찾기 등 공통 컴포넌트 |

## Storybook 보기

👉 [https://yurim-web.github.io/reviewx-storybook](https://yurim-web.github.io/reviewx-storybook)

## 로컬 실행

```bash
npm install
npm run storybook
```

> 포트 6006에서 실행됩니다.
