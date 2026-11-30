# ZeroCheck SBOM · Frontend

SBOM 또는 프로젝트 ZIP을 업로드하거나 GitHub 저장소를 연결해 오픈소스 구성 요소의 취약점을 분석하고, **위험도 · 배포 판정 · 수정 방법**을 한 화면에서 보여 주는 보안 분석 서비스의 프론트엔드입니다.

- 백엔드: [Ahn_back](https://github.com/PTU-graduate-2026/Ahn_back)

## 주요 기능

| 기능 | 설명 |
|---|---|
| 업로드 | SBOM 파일 또는 프로젝트 ZIP 업로드, GitHub 저장소 가져오기 |
| 분석 진행 화면 | 분석 상태를 확인하며 대기, 여러 파일 동시 분석 지원 |
| 위험 개요 | Critical / High / Medium / Low 요약 카드, 도넛·누적 막대 차트 |
| 위험 점수 | CVSS, EPSS, 실제 악용(KEV) 정보를 함께 표시 |
| 배포 판정 | 정책 규칙에 따른 배포 통과/차단 결과와 우선 수정 대상 |
| 취약점·구성 요소 표 | 패키지명, 현재 버전, 해결 버전, 패키지 타입별 권장 조치 |
| 자동 수정안 | 수정 계획 확인, 수정된 ZIP 다운로드, GitHub PR 생성 |
| PDF 보고서 | 분석 결과를 PDF로 내려받기 |
| 이력·대시보드 | 지난 분석 기록과 요약 현황 |
| 회원 기능 | 회원가입, 로그인, Google 로그인, 아이디 찾기, 비밀번호 재설정, 회원 탈퇴 |

## 기술 스택

- **Language / Framework:** TypeScript, React 18, Vite
- **라우팅·통신:** React Router 7, Axios
- **시각화·문서:** Recharts, jsPDF (PDF 보고서), Lucide Icons
- **품질:** ESLint
- **배포:** GitHub Actions, AWS EC2

## 화면 구성

| 경로 | 화면 |
|---|---|
| `/` | 서비스 소개 |
| `/login`, `/signup` | 로그인, 회원가입 |
| `/find-id`, `/forgot-password`, `/reset-password` | 아이디 찾기, 비밀번호 재설정 |
| `/upload` | 파일 업로드, GitHub 가져오기 |
| `/scan-loading/:fileSeq` | 분석 진행 |
| `/scan-result/:fileSeq` | 분석 결과 (위험 개요, 배포 판정, 수정안) |
| `/history` | 분석 이력 |
| `/dashboard` | 대시보드 |

업로드·결과·이력·대시보드는 로그인한 사용자만 접근할 수 있습니다(`ProtectedRoute`).

## 프로젝트 구조

```
src
├─ Screens/       소개, 로그인, 업로드, 분석 결과, 이력, 대시보드
├─ components/    차트, 취약점 표, 수정안 패널, 배포 판정 패널, GitHub PR 모달
├─ hooks/         분석 결과 조회 훅
├─ navigation/    라우터, 로그인 보호 라우트
├─ services/      백엔드 API 클라이언트 (인증, SBOM, GitHub)
└─ styles/
scripts/          배포, 롤백, 헬스체크 스크립트
```

## 배포

- **GitHub Actions:** main 브랜치에 푸시되면 빌드 후 EC2로 배포합니다.

## 실행 방법

```bash
npm install
npm run dev
```

- 백엔드가 `http://localhost:18080`에서 실행 중이어야 합니다. ([Ahn_back](https://github.com/PTU-graduate-2026/Ahn_back) 참고)
- 빌드: `npm run build`, 린트: `npm run lint`

## 개발

팀 프로젝트(4인, PTU-graduate-2026) · 팀 리더, 프론트엔드 개발 및 배포
