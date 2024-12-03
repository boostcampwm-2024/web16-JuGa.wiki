<div align="center">
   <a href="https://juga.kro.kr"><img src="https://github.com/user-attachments/assets/08fff536-beb0-4292-b861-8ef0158ff601" alt="Juga 이미지" width="400"></a>
</div>

<div align="center">
  <h4>실시간 주식 데이터를 활용한 모의투자 경험을 통해 주식 투자에 대해 배울 수 있는 서비스</h4>
</div>

## 📈 개요

실제 주식 시장의 데이터를 실시간으로 활용하여 가상으로 투자 경험을 쌓을 수 있는 서비스이다. 사용자는 모의 자산을 활용해 주식을 거래하고, 투자 성과를 바탕으로 주식에 대해 재미있게 공부할 수 있다.

## ⭐ 주요 기능
- 실제 주식 데이터를 기반으로 시세를 반영하여 현실감 있는 투자 경험을 제공한다. 이를 통해 사용자들은 주식 시장의 동향을 실시간으로 파악하고 투자에 반영할 수 있다.
- 투자 수익률에 따라 전체 사용자 간 랭킹이 표시되며 일일 랭킹을 확인할 수 있다.

## 🗂️ 기술 스택
### FE

<img src="https://img.shields.io/badge/typescript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=white"> 
<img src="https://img.shields.io/badge/tailwind-F0F0F0?style=for-the-badge&logo=tailwindcss&logoColor=#38BDF8">
<img src="https://img.shields.io/badge/vite-646CFF?style=for-the-badge&logo=vite&logoColor=white">
<img src="https://img.shields.io/badge/reactquery-FF4154?style=for-the-badge&logo=reactquery&logoColor=white">


### BE

<img src="https://img.shields.io/badge/nginx-009639?style=for-the-badge&logo=nginx&logoColor=white">
<img src="https://img.shields.io/badge/nestjs-E0234E?style=for-the-badge&logo=nestjs&logoColor=white">
<img src="https://img.shields.io/badge/redis-FF4438?style=for-the-badge&logo=redis&logoColor=white">
<img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=white">
<img src="https://img.shields.io/badge/socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white">
<img src="https://img.shields.io/badge/node.js-5FA04E?style=for-the-badge&logo=node.js&logoColor=white">


### DevOps

<img src="https://img.shields.io/badge/docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/naver cloud-03C75A?style=for-the-badge&logo=naver&logoColor=white">
<img src="https://img.shields.io/badge/git-F05032?style=for-the-badge&logo=git&logoColor=white">
<img src="https://img.shields.io/badge/github-181717?style=for-the-badge&logo=github&logoColor=white">
<img src="https://img.shields.io/badge/github actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/slack-4A154B?style=for-the-badge&logo=slack&logoColor=white">
<img src="https://img.shields.io/badge/figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white">
<img src="https://img.shields.io/badge/notion-000000?style=for-the-badge&logo=notion&logoColor=white">





## 💡 기능적 요구사항
#### 1. 로그인
- 사용자는 서비스에 일반 로그인 및 카카오 로그인을 할 수 있다.
- 로그인이 완료된 사용자의 경우 마이페이지를 통해 현재 자산 정보와 투자 정보 등을 확인할 수 있다.
- 주식 거래 및 마이페이지 기능은 로그인이 완료된 사용자만 사용할 수 있다.

#### 2. 주식
- 사용자는 주식을 검색하고 주식의 정보를 확인할 수 있다.
- 주식 상세 페이지에서 차트, 거래 현황, 실시간 체결가를 확인할 수 있다.
- 사용자는 주식 상세 페이지 화면에서 매수 및 매도를 할 수 있다.
- 사용자는 주식 정보 외에도 관련 뉴스를 확인할 수 있다.
- 사용자가 거래를 할 때마다 수수료가 발생한다.

| 거래 금액 | 수수료(%) |
|--|--|
| ~ 1천만원 | 0.16 |
| 1천만원 ~ 5천만원 | 0.14 |
| 5천만원 ~ 1억원 | 0.12 |
| 1억원 ~ 3억원 | 0.10 |
| 3억원 ~ | 0.08 |

## 🔒 비기능적 요구사항
- 주식 정보, 포트폴리오 현황, 랭킹 등 주요 데이터는 2초 이내에 로드되어야 한다.
- 주식 거래 내역, 랭킹 등 모든 중요한 데이터는 일관성을 유지하고, 시스템 오류 시에도 데이터가 보존될 수 있어야 한다.
- 사용자 정보 등 민감한 정보는 전송 시 모두 암호화되어야 한다.
- 모듈화된 아키텍처를 사용하여 기능별로 코드 유지보수가 가능하도록 하고, 새 기능 추가 시 기존 코드와 충돌이 없도록 해야 한다.
- 개발 문서, 회의록, API 명세서 등을 최신 상태로 유지하여 관리 및 유지보수가 원활히 이루어지도록 해야 한다.
- 모든 화면은 일관된 사용자 인터페이스(UI)를 유지하며 직관적인 사용자 경험(UX)을 제공해야 한다.
- 새로운 랭킹 시스템을 추가할 수 있는 구조로 설계하여 향후 확장이 가능해야 한다.

## 🎯 기술적 목표
#### Frontend
- 실시간 상태 관리
- 부드러운 UI/UX 구현
  - 데이터 시각화
  - Three.js 활용 (Optional)
- 사용성 높은 페이지 구현
- TypeScript 기반 안정성 확보

#### Backend
- 실시간 데이터 처리 시스템
- 대용량 데이터 처리
- 성능 테스트
- 보안
- DB 쿼리 최적화 (Optional)
- 로드 밸런싱

#### Common
- Docker 컨테이너화
- CI/CD 파이프라인 구축
- 체계적인 문서화

## 🏛️ 소프트웨어 아키텍처
<img width="2336" alt="소프트웨어 아키텍처 3 0" src="https://github.com/user-attachments/assets/3f437890-3c52-4fcf-99bb-d75dce3a8907">

