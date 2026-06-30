<div align="center">

# 🎮 `<PROJECT_NAME>`

### 개발 직군 취업 준비 과정을 하나의 성장 여정으로 만드는 게임형 자기관리 앱

현실에서 취업 준비 퀘스트를 수행하고,
경험치와 코인을 획득해 캐릭터와 게임 공간을 성장시키는 Android 애플리케이션

<br />

![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?style=flat-square\&logo=vuedotjs\&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square\&logo=typescript\&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=flat-square\&logo=capacitor\&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square\&logo=springboot\&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square\&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square\&logo=mysql\&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square\&logo=amazonec2\&logoColor=white)

<br />

**K-Digital Training Hackathon Team 28**

Team **너 재능 있어 · You Got Talent**

<br />

[프로젝트 소개](#-프로젝트-소개) ·
[주요 기능](#-주요-기능) ·
[기술 스택](#-기술-스택) ·
[시스템 구조](#-시스템-아키텍처) ·
[팀원](#-팀원-소개) ·
[개발 일정](#-개발-일정)

</div>

---

## 📌 프로젝트 소개

`<PROJECT_NAME>`은 개발 직군 취업 준비생을 위한 **게임형 자기관리·진로 가이드 Android 앱**입니다.

개발 분야의 취업 준비 과정은 직무 탐색, 기술 학습, 프로젝트, 포트폴리오, 코딩테스트, 서류 작성, 면접 준비 등으로 구성되어 있습니다. 그러나 처음 취업을 준비하는 사람은 무엇부터 시작해야 하는지 알기 어렵고, 실제 취업이라는 결과가 나타나기까지 오랜 시간이 걸려 지속적인 동기를 유지하기 어렵습니다.

본 프로젝트는 이러한 취업 준비 과정을 게임의 **퀘스트·보상·성장 구조**로 재구성합니다.

사용자는 진로와 준비 방향을 찾지 못한 캐릭터로 시작합니다. 이후 NPC와 대화하고 개발 직무별 퀘스트를 수행하면서 자신의 진로를 탐색합니다. 현실에서 퀘스트를 완료하면 경험치와 코인을 획득하고, 캐릭터와 게임 공간을 성장시키며 다음 취업 준비 단계로 나아갑니다.

> 취업이라는 먼 결과만 바라보는 것이 아니라,
> 오늘 수행한 작은 행동에서도 즉각적인 성장과 보상을 경험하도록 합니다.

---

## 💡 기획 배경

개발 직군 취업 준비생은 다음과 같은 어려움을 겪습니다.

* 개발 직무와 기술 스택이 다양해 진로를 결정하기 어렵습니다.
* 무엇부터 공부하고 준비해야 하는지 알기 어렵습니다.
* 취업 성과가 나타나기까지 긴 시간이 필요합니다.
* 학습과 구직 활동에 대한 즉각적인 보상이 부족합니다.
* 반복되는 준비 과정에서 생활 리듬과 동기를 잃기 쉽습니다.
* 기존 자기관리 앱을 사용하려면 사용자가 스스로 목표를 설계해야 합니다.

우리는 취업 준비를 단순한 체크리스트가 아니라 **캐릭터가 성장하는 하나의 여정**으로 표현하고자 합니다.

```text
현실의 취업 준비 활동
        ↓
앱에서 퀘스트 완료
        ↓
경험치·코인·아이템 획득
        ↓
캐릭터와 게임 공간 성장
        ↓
새로운 취업 준비 단계 해금
```

---

## 🎯 프로젝트 목표

### 1. 취업 준비의 진입 장벽 완화

개발 직군별 준비 과정을 단계별 퀘스트로 제공하여, 처음 취업을 준비하는 사용자도 다음 행동을 쉽게 선택할 수 있도록 합니다.

### 2. 지속 가능한 동기부여 제공

현실의 활동을 경험치, 코인, 레벨, 아이템 등의 게임 보상과 연결해 작은 활동에서도 성취감을 제공합니다.

### 3. 취업 준비와 자기관리의 통합

기술 학습과 구직 활동뿐 아니라 운동, 독서, 산책, 수면 관리 등의 자기관리 활동을 함께 지원합니다.

### 4. 개인 성장 중심의 게임 경험

타인과의 경쟁이나 순위보다 사용자의 활동 기록, 목표 달성, 캐릭터 성장을 중심으로 서비스를 구성합니다.

---

## 🚀 주요 기능

### 사용자 및 인증

* 회원가입
* 로그인 및 로그아웃
* Access Token·Refresh Token 기반 인증
* 사용자 프로필 관리
* 관심 개발 직무 설정

### 퀘스트

* 직무별 메인 퀘스트 제공
* 일일·습관·서브 퀘스트 제공
* 퀘스트 수락 및 완료
* 선행 퀘스트 기반 단계 해금
* 수행 기록 및 진행률 확인
* 미완료 퀘스트 재도전

### 게임 및 성장

* 경험치와 레벨
* 코인 지급
* 캐릭터 외형 변경
* 아이템 구매 및 장착
* 게임 공간 꾸미기
* 성장 단계에 따른 콘텐츠 해금

### NPC 및 스토리

* NPC 대화
* 선택지 기반 진행
* 대화 결과에 따른 관심 직무 및 퀘스트 변화
* 튜토리얼과 직무 안내

### 활동 기록

* 일별 퀘스트 수행 기록
* 누적 경험치
* 직무별 준비 진행률
* 최근 활동 내역
* 연속 수행 현황

---

## 🧩 MVP 개발 범위

해커톤 기간에는 핵심 사용자 경험을 검증할 수 있는 기능을 우선 구현합니다.

### MVP 포함

* [ ] 회원가입 및 로그인
* [ ] 사용자 캐릭터 생성
* [ ] 관심 개발 직무 선택
* [ ] NPC 튜토리얼 대화
* [ ] 직무별 퀘스트 제공
* [ ] 퀘스트 수락 및 완료
* [ ] 경험치와 코인 지급
* [ ] 캐릭터 성장 상태 표시
* [ ] 기본 아이템 구매 및 장착
* [ ] 사용자 활동 기록
* [ ] 선행 퀘스트 기반 다음 단계 해금
* [ ] Android APK 빌드 및 배포

### 향후 확장

* [ ] 다양한 개발 직군 콘텐츠
* [ ] 다른 산업·직무로 확장
* [ ] 푸시 알림
* [ ] 멘토·멘티 시스템
* [ ] 친구 및 스터디 기능
* [ ] 채용 플랫폼 연동
* [ ] 교육 콘텐츠 추천
* [ ] 2D 맵과 미니게임
* [ ] 사용자 맞춤형 퀘스트 추천

---

## 🛠️ 기술 스택

### Frontend

| 기술           | 역할                              |
| ------------ | ------------------------------- |
| Vue 3        | 컴포넌트 기반 모바일·웹 UI 구현             |
| TypeScript   | API 응답과 상태 데이터의 타입 안정성 확보       |
| Vite         | 빠른 개발 서버와 프런트엔드 빌드              |
| Vue Router   | 화면 이동과 인증 가드                    |
| Pinia        | 사용자·퀘스트·캐릭터 전역 상태 관리            |
| Axios        | Spring Boot REST API 통신         |
| Tailwind CSS | UI 스타일링과 디자인 규칙 관리              |
| Capacitor    | Vue 앱을 Android 앱으로 패키징하고 APK 빌드 |

### Backend

| 기술                | 역할                               |
| ----------------- | -------------------------------- |
| Spring Boot       | 백엔드 애플리케이션 실행 환경                 |
| Spring Web        | REST API와 HTTP 요청·응답 처리          |
| Spring Security   | 인증·인가 및 API 접근 제어                |
| JWT               | Access Token·Refresh Token 기반 인증 |
| MyBatis           | SQL 작성 및 MySQL 데이터 접근            |
| Validation        | 요청 DTO 데이터 검증                    |
| Lombok            | Java 반복 코드 감소                    |
| Springdoc OpenAPI | Swagger 기반 API 문서 자동 생성          |

### Database

| 기술                          | 역할                       |
| --------------------------- | ------------------------ |
| MySQL                       | 사용자, 퀘스트, 보상, 캐릭터 데이터 저장 |
| ERDCloud                    | 테이블과 관계 설계               |
| IntelliJ / DBeaver Database | 데이터 조회와 SQL 실행           |

### Infrastructure

| 기술              | 역할                    |
| --------------- | --------------------- |
| AWS EC2         | Spring Boot 백엔드 서버 배포 |
| AWS RDS         | 확장 시 MySQL 관리형 데이터베이스 |
| Nginx           | HTTPS와 리버스 프록시 구성     |
| GitHub Releases | Android APK 버전별 공유    |
| Vercel          | 프로젝트 소개 페이지 또는 웹 미리보기 |

### Development & Collaboration

| 도구                | 역할                                    |
| ----------------- | ------------------------------------- |
| Git               | 코드 변경 이력 관리                           |
| GitHub            | 저장소, Pull Request, Issue 및 Release 관리 |
| Notion            | 회의록, 일정, 기능 명세 관리                     |
| Figma             | 화면 설계와 UI·UX 프로토타입                    |
| Swagger           | API 문서 확인과 테스트                        |
| Talend API Tester | API 요청·응답 테스트                         |
| ERDCloud          | DB 구조 설계                              |

---

## 🏗️ 시스템 아키텍처

```mermaid
flowchart LR
    U[Android 사용자]

    subgraph APP[Android App]
        V[Vue 3 Application]
        C[Capacitor]
        P[Pinia]
        A[Axios]
        V --> P
        V --> A
        C --> V
    end

    subgraph API[Spring Boot on AWS EC2]
        S[Spring Security<br/>JWT Filter]
        CT[Controller]
        SV[Service]
        M[MyBatis Mapper]
        S --> CT
        CT --> SV
        SV --> M
    end

    subgraph DB[MySQL]
        D[(User · Quest · Reward<br/>Character · Dialogue)]
    end

    U --> APP
    A <-->|HTTPS · REST API · JSON| S
    M <--> D
```

### 전체 구조

```text
Android 사용자
      ↓
Vue 3 Application
      ↓
Axios + HTTPS + REST API + JSON
      ↓
Spring Security / JWT Filter
      ↓
Controller
      ↓
Service
      ↓
MyBatis Mapper
      ↓
MySQL
```

---

## 🔐 인증 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant A as Vue App
    participant S as Spring Boot
    participant D as MySQL

    U->>A: 이메일·비밀번호 입력
    A->>S: 로그인 요청
    S->>D: 사용자 정보 확인
    D-->>S: 사용자 데이터 반환
    S-->>A: Access Token + Refresh Token 발급

    A->>S: Access Token을 포함한 API 요청
    S-->>A: 정상 응답

    A->>S: 만료된 Access Token으로 요청
    S-->>A: 401 Unauthorized
    A->>S: Refresh Token으로 재발급 요청
    S-->>A: 새로운 Access Token 발급
    A->>S: 기존 요청 재시도
```

### 인증 전략

* Access Token은 API 요청 인증에 사용합니다.
* Refresh Token은 Access Token 재발급에만 사용합니다.
* Axios 인터셉터에서 Access Token을 자동으로 첨부합니다.
* Access Token이 만료되면 Refresh Token으로 재발급합니다.
* Refresh Token도 유효하지 않으면 로그아웃 후 로그인 화면으로 이동합니다.

---

## 🔄 핵심 데이터 흐름

사용자가 퀘스트를 완료했을 때의 처리 흐름입니다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant V as Vue App
    participant P as Pinia
    participant B as Spring Boot
    participant M as MyBatis
    participant D as MySQL

    U->>V: 퀘스트 완료 버튼 클릭
    V->>B: JWT를 포함한 완료 요청
    B->>B: 인증 및 완료 조건 검증
    B->>M: 퀘스트·보상 데이터 처리
    M->>D: 수행 기록 및 보상 갱신
    D-->>M: 갱신 결과 반환
    M-->>B: 사용자 성장 정보 반환
    B-->>V: 경험치·코인·레벨업 결과
    V->>P: 전역 상태 갱신
    P-->>V: 화면 재렌더링
```

---

## 🗃️ 데이터베이스 구성

| 도메인     | 주요 테이블                          | 설명                 |
| ------- | ------------------------------- | ------------------ |
| 사용자·인증  | `users`, `refresh_tokens`       | 사용자 계정과 로그인 상태     |
| 직무      | `jobs`                          | 개발 직무 정보           |
| 퀘스트     | `quests`, `quest_prerequisites` | 퀘스트 원본과 선행 관계      |
| 사용자 퀘스트 | `user_quests`                   | 사용자별 진행 상태         |
| 활동      | `activity_logs`                 | 사용자의 수행 기록         |
| 보상      | `items`, `user_items`           | 아이템과 사용자 보유 정보     |
| 캐릭터     | `characters`                    | 레벨, 경험치, 코인, 장착 상태 |
| 대화      | `dialogues`, `dialogue_choices` | NPC 대사와 선택지        |

> `quests`는 서비스가 제공하는 퀘스트 원본이며,
> `user_quests`는 특정 사용자가 받은 퀘스트의 진행 상태를 저장합니다.

---

## 📁 예상 프로젝트 구조
### > 프로젝트 구조는 기능 명세와 초기 설계 완료 후 변경될 수 있습니다.

```text
kdt-hackathon-kb-28/
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── composables/
│   │   ├── router/
│   │   ├── stores/
│   │   ├── types/
│   │   └── views/
│   ├── android/
│   ├── package.json
│   └── capacitor.config.ts
│
├── backend/
│   ├── src/main/java/
│   │   └── <base-package>/
│   │       ├── auth/
│   │       ├── user/
│   │       ├── quest/
│   │       ├── reward/
│   │       ├── character/
│   │       ├── dialogue/
│   │       └── global/
│   ├── src/main/resources/
│   │   ├── mapper/
│   │   └── application.yml
│   └── build.gradle
│
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── erd/
│   └── images/
│
├── README.md
└── .gitignore
```



---

## 👥 팀원 소개

<div align="center">

### Team 너 재능 있어 · You Got Talent

<br>

<table>
  <tr>
    <td align="center" width="200">
      <a href="https://github.com/mangojeong-dev">
        <img
          src="./docs/images/team/jmg.png"
          width="150"
          height="150"
          alt="정민규"
        />
      </a>
      <br><br>
      <strong>정민규</strong>
      <br>
      <sub>Team Leader · Frontend</sub>
      <br><br>
      <sub>기획 · 프로젝트 관리 · 모바일 UI</sub>
      <br><br>
      <a href="https://github.com/mangojeong-dev">
        <img
          src="https://img.shields.io/badge/GitHub-mangojeong--dev-181717?style=flat-square&logo=github&logoColor=white"
          alt="GitHub"
        />
      </a>
    </td>


<td align="center" width="200">
  <a href="박서영_GitHub_주소">
    <img
      src="./docs/images/team/psy.png"
      width="150"
      height="150"
      alt="박서영"
    />
  </a>
  <br><br>
  <strong>박서영</strong>
  <br>
  <sub>Frontend</sub>
  <br><br>
  <sub>UI·UX · Vue 화면 구현</sub>
  <br><br>
  <a href="박서영_GitHub_주소">
    <img
      src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white"
      alt="GitHub"
    />
  </a>
</td>

<td align="center" width="200">
  <a href="박성훈_GitHub_주소">
    <img
      src="./docs/images/team/psh.png"
      width="150"
      height="150"
      alt="박성훈"
    />
  </a>
  <br><br>
  <strong>박성훈</strong>
  <br>
  <sub>Backend</sub>
  <br><br>
  <sub>담당 기능 확정 후 작성</sub>
  <br><br>
  <a href="박성훈_GitHub_주소">
    <img
      src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white"
      alt="GitHub"
    />
  </a>
</td>
```

  </tr>

  <tr>
    <td align="center" width="200">
      <a href="전동재_GitHub_주소">
        <img
          src="./docs/images/team/jdj.png"
          width="150"
          height="150"
          alt="전동재"
        />
      </a>
      <br><br>
      <strong>전동재</strong>
      <br>
      <sub>Backend</sub>
      <br><br>
      <sub>담당 기능 확정 후 작성</sub>
      <br><br>
      <a href="전동재_GitHub_주소">
        <img
          src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white"
          alt="GitHub"
        />
      </a>
    </td>

<td align="center" width="200">
  <a href="배민주_GitHub_주소">
    <img
      src="./docs/images/team/bmj.png"
      width="150"
      height="150"
      alt="배민주"
    />
  </a>
  <br><br>
  <strong>배민주</strong>
  <br>
  <sub>Backend</sub>
  <br><br>
  <sub>담당 기능 확정 후 작성</sub>
  <br><br>
  <a href="배민주_GitHub_주소">
    <img
      src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white"
      alt="GitHub"
    />
  </a>
</td>

<td align="center" width="200">
  <a href="한혜지_GitHub_주소">
    <img
      src="./docs/images/team/hhj.png"
      width="150"
      height="150"
      alt="한혜지"
    />
  </a>
  <br><br>
  <strong>한혜지</strong>
  <br>
  <sub>Database · Backend</sub>
  <br><br>
  <sub>ERD · DB 설계 · 초기 데이터</sub>
  <br><br>
  <a href="한혜지_GitHub_주소">
    <img
      src="https://img.shields.io/badge/GitHub-Profile-181717?style=flat-square&logo=github&logoColor=white"
      alt="GitHub"
    />
  </a>
</td>
```

  </tr>
</table>

</div>

---


---

## 📅 개발 일정

전체 개발 기간은 최대 8주로 계획합니다.

| 기간    | 단계      | 주요 작업                       |
| ----- | ------- | --------------------------- |
| 8주차   | 최종 정리   | 버그 수정, 문서, 발표 및 시연 준비       |

### 주요 마일스톤

* [ ] 아이디어 및 MVP 확정
* [ ] 기능 명세 완료
* [ ] UI 와이어프레임 완료
* [ ] ERD 및 API 초안 완료
* [ ] FE·BE 기본 통신 성공
* [ ] Android APK 초기 빌드 성공
* [ ] 핵심 기능 구현 완료
* [ ] 통합 테스트 완료
* [ ] AWS 배포 완료
* [ ] 최종 APK Release
* [ ] 발표 및 시연 준비 완료

---

## 🌿 브랜치 전략

```text
main
 └── develop
      ├── feature/auth
      ├── feature/quest
      ├── feature/reward
      ├── feature/character
      ├── feature/dialogue
      └── feature/activity-log
```

### 기본 작업 방식

1. `develop` 브랜치에서 기능 브랜치를 생성합니다.
2. 기능 단위로 개발하고 커밋합니다.
3. 원격 저장소에 Push합니다.
4. `develop`을 대상으로 Pull Request를 생성합니다.
5. 팀원 리뷰와 테스트 후 병합합니다.
6. 배포 가능한 버전을 `main`에 반영합니다.

### 브랜치 이름 예시

```text
feature/login
feature/quest-complete
fix/token-refresh
docs/api-specification
refactor/reward-service
```

---

## 📝 커밋 메시지 규칙

| 타입         | 설명                |
| ---------- | ----------------- |
| `feat`     | 새로운 기능            |
| `fix`      | 버그 수정             |
| `docs`     | 문서 수정             |
| `style`    | 코드 동작과 관계없는 형식 수정 |
| `refactor` | 기능 변화 없는 코드 개선    |
| `test`     | 테스트 코드            |
| `chore`    | 설정, 패키지, 빌드 작업    |
| `design`   | UI 및 스타일 작업       |

### 예시

```text
feat: 퀘스트 완료 API 구현
fix: 액세스 토큰 재발급 오류 수정
docs: 프로젝트 README 작성
design: 캐릭터 상태 카드 UI 구현
refactor: 보상 계산 로직 분리
```

---

## 🧪 테스트 계획

### 인증

* 정상 회원가입 및 로그인
* 잘못된 아이디·비밀번호
* 만료된 Access Token
* 유효하지 않은 Refresh Token
* 로그아웃 후 API 접근

### 퀘스트

* 퀘스트 조회
* 선행 조건 확인
* 중복 완료 방지
* 완료 보상 지급
* 다음 퀘스트 해금

### 아이템 및 캐릭터

* 코인 부족 시 구매 차단
* 보유 아이템 장착
* 경험치 누적
* 레벨업 계산
* 캐릭터 상태 저장

### Android

* 다양한 화면 크기
* 뒤로 가기
* 앱 재실행
* 네트워크 오류
* 실제 기기 APK 설치 및 실행

---

## 🚢 배포 구조

### Backend

```text
Spring Boot Source
        ↓
Gradle Build
        ↓
JAR
        ↓
AWS EC2
        ↓
Nginx + HTTPS
```

### Android App

```text
Vue Source
      ↓
Vite Build
      ↓
Capacitor Sync
      ↓
Android Studio
      ↓
APK
      ↓
GitHub Releases
```

### Database

```text
MVP
→ EC2 내부 MySQL

확장
→ AWS RDS MySQL
```

---

## 📚 프로젝트 문서

| 문서       | 링크               |
| -------- | ---------------- |
| 프로젝트 기획  | `<Notion 링크>`    |
| 기능 명세서   | `<문서 링크>`        |
| Figma    | `<Figma 링크>`     |
| API 문서   | `<Swagger URL>`  |
| ERD      | `<ERDCloud 링크>`  |
| 시스템 아키텍처 | `<이미지 또는 문서 링크>` |

---

## ⚠️ 프로젝트 상태

현재 프로젝트는 기획 및 초기 설계 단계입니다.

기능 명세, 화면 구조, 데이터베이스 및 역할 분담은 팀 논의를 거쳐 변경될 수 있습니다.

```text
현재 단계
🟡 기획 및 요구사항 정의 진행 중
```

---

## 📄 License

본 프로젝트는 K-Digital Training 해커톤 참가를 위해 개발 중인 팀 프로젝트입니다.

프로젝트 결과물의 공개 범위와 라이선스는 대회 규정 및 팀 협의 후 결정합니다.

---

<div align="center">

### Team You Got Talent

**“당신에게는 아직 발견하지 못한 가능성이 있습니다.”**

웹 기술로 Android 앱을 구현하고,
Spring Boot와 MySQL이 인증·퀘스트·보상·성장 데이터를 안정적으로 처리합니다.

</div>
