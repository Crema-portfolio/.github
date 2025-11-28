# Crema

전문가와 신입 개발자를 연결하는 1:1 커피챗 매칭 플랫폼

## 프로젝트 소개

경험 있는 개발자(가이드)와 신입 개발자를 매칭하여 실시간 화상 멘토링 기회를 제공하는 서비스입니다.
<img width="1470" height="826" alt="1" src="https://github.com/user-attachments/assets/734f197c-8c64-4f11-a22d-c7f263cc6b16" />
<img width="1470" height="823" alt="2" src="https://github.com/user-attachments/assets/172c2f03-2e44-4916-8017-c16cd94e7186" />
<img width="2940" height="1652" alt="3" src="https://github.com/user-attachments/assets/4171eee9-1119-4b2f-9f50-efee422398bd" />

## 주요 기능

### 인증 및 권한 관리
- OAuth2 소셜 로그인 (Google, Kakao)
- JWT 기반 인증 + Redis 토큰 블랙리스트
- 역할 기반 접근 제어 (가이드/일반 사용자)

### 매칭 시스템
- 스킬 기반 필터링 및 경험 분야별 검색
- 실시간 스케줄 확인
- 즐겨찾기 및 리뷰 시스템

### 화상 커피챗
- OpenVidu 기반 실시간 화상통화
- 채팅 및 화면 공유 지원
- 세션 녹화 기능

## 기술 스택

### Backend
- Spring Boot 3.5, Spring Security, Spring Data JPA
- Java 21
- MySQL 8.0, Redis
- JWT + OAuth2
- OpenVidu, WebSocket
- Google Cloud Platform (GCS, Secret Manager)
- Docker

### Frontend
- Next.js 15, React 19
- TypeScript
- TailwindCSS 4.0
- Zustand

## 아키텍처

```
Client (Next.js)
    ↓
API Gateway
    ↓
Spring Boot Application
    ├── OAuth2 Provider (Google, Kakao)
    ├── JWT Authentication
    ├── Redis (Token Blacklist)
    ├── MySQL (Main DB)
    └── OpenVidu (Video Chat)
```

## 설치 및 실행

```bash
# 레포지토리 클론
git clone [repository-url]

# Docker Compose로 실행
docker-compose up -d

# 환경 변수 설정
cp .env.example .env
# .env 파일에 필요한 값 입력
```

## 문서

Swagger UI: `http://localhost:8080/swagger-ui.html`
<img width="6976" height="4320" alt="4" src="https://github.com/user-attachments/assets/7f315c6d-841f-40ba-8a55-cd677f1e1c56" />
<img width="1859" height="1742" alt="5" src="https://github.com/user-attachments/assets/a846c50d-8032-401e-8d38-aad8ef9e739e" />
