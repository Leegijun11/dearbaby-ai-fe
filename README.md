# 아이 성장 일기 AI - Frontend

AI가 아이의 성장 과정을 분석·기록하여, 매년 생일마다 "디지털 성장 일기(북)"을 자동으로 생성해주는 육아 기록 서비스의 프론트엔드 레포입니다.

> 원본 팀 프로젝트를 기반으로, 개인 포트폴리오 정리를 위해 별도 레포로 재구성했습니다.
> 원본 팀 프로젝트 레포: [IBM_RedHat_Final_Project_FE](https://github.com/Leegijun11/IBM_RedHat_Final_Project_FE)

## 데모

- 배포 링크: 현재 미배포 (서버 종료)
- 배포 인프라 관련 정리: [aws-s3-cloudfront-deploy](https://github.com/Leegijun11/aws-s3-cloudfront-deploy)
- 스크린샷 / GIF: *(추가 예정)*

## 서비스 개요

아이의 성장 과정을 AI가 분석·기록하여, 매년 생일을 기준으로 "디지털 성장 일기(북)"을 자동 생성해주는 육아 기록 서비스입니다.

## 핵심 기능

### 1. 아이 정보 입력
- 기본 정보: 나이, 성별, 키, 몸무게
- 추가 정보: 행동 성향, 특이 사건·사고 기록
- 선택 입력: 아이 사진 업로드

### 2. AI 기반 성장 일기 생성
- 입력된 정보와 사진을 바탕으로 AI가 아이의 성장 상태를 분석
- 생일 기준 1년 단위로 알림 발송 + 디지털북(성장 일기) 자동 생성
- 사용자는 완성된 디지털북을 받아보고 소장 가능

### 3. 커뮤니티 (SNS 기능)
- 육아맘(보호자)들이 자신의 육아 경험을 공유하는 SNS형 커뮤니티
- 게시글, 댓글, 공감 등 소통 기능
- 정보 교류 및 정서적 유대 형성 목적

### 4. 또래 비교 분석
- 사용자가 입력한 사진·기록 데이터를 기반으로 라벨 데이터 추출 (배변 횟수, 수면 시간, 신체 발달 지표 등)
- 추출된 데이터를 또래 아이들의 평균/분포와 비교
- 우리 아이의 발달 과정·성향이 또래 대비 어느 정도 수준인지 시각적으로 제공

## 기술 스택

**Frontend**
- React
- Axios

**인증**
- JWT 기반 로그인/인증 처리

## 프론트엔드 아키텍처

**상태 관리**
- 컴포넌트 로컬 상태: `useState`
- 전역 상태(사용자 정보, 인증 상태 등): `useContext`

**라우팅**
- React Router 기반 페이지 단위 라우팅 (`pages` 디렉토리와 매핑)

**API 통신**
- Axios 인스턴스를 공통화하여 baseURL, 헤더, 인증 정보를 일괄 관리

```javascript
import axios from "axios";

const api = axios.create({
    baseURL: import.meta.env.VITE_API_BASE_URL,
    headers: {
        "Content-Type": "application/json",
    },
    withCredentials: true,
});

export default api;
```

## 폴더 구조

```
src/
├── components/   # 페이지에 실제로 올라가는, 백엔드와 연동되는 컴포넌트
├── contexts/      # 전역 상태로 관리하는 변수 정의 (useContext)
├── hooks/         # API 호출 시 사용하는 커스텀 훅
├── pages/         # 주소(라우트)별 페이지 단위
├── services/       # 항목별 API 요청 세분화
└── styles/        # 페이지/커뮤니티별 CSS 파일
```

## 담당 역할 (Team)

| 팀원 | 담당 |
|---|---|
| 이기준 | 프론트엔드 구조 설계 및 개발, 백엔드-프론트엔드 연결 최종점검 |
| 윤기은 | 트러블슈팅 |
| 이종훈 | 트러블슈팅 |
| 권아림 | 프론트엔드 개발 |

## 나의 기여 (이기준)

- 프론트엔드 전체 구조 설계 (`components` / `contexts` / `hooks` / `pages` / `services` / `styles` 디렉토리 구조 정의)
- 페이지 구현
  - 아이 정보 입력 폼
  - 디지털북 화면
  - 설정 / 마이페이지 화면
- Axios 인스턴스 공통화 및 API 요청 구조(`services`) 설계
- 전체 페이지에 대한 백엔드 API 연결 및 최종 통합 테스트 점검

## 실행 방법

```bash
npm install
npm start
```

환경 변수(`.env`)에 `VITE_API_BASE_URL` 설정이 필요합니다.
