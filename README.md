# Youngjoo.dev — 조영주 인프라 엔지니어 포트폴리오

Kubernetes·GPU·클라우드 인프라를 구축하고 운영하는 엔지니어 조영주의 포트폴리오 사이트입니다.

**🔗 사이트 바로가기: https://choyoungjoo123.github.io/cyj-portfolio/**

## 소개

- **현재**: 에이프리카(AIFRICA) AI Platform Infrastructure Engineer (2026.09 ~)
- AI(MLOps) 플랫폼을 Kubernetes·Ceph·GPU 위에 구축하고, 고객 환경(폐쇄망·클라우드)에 설치·검증합니다.
- 자격: RHCSA, 정보처리기사, 리눅스마스터 2급, 네트워크관리사 2급

## 실무 경험

| 사례 | 기간 | 내용 |
|---|---|---|
| [KT Cloud 마켓플레이스 PoC](https://choyoungjoo123.github.io/cyj-portfolio/experience/kt-cloud-poc.html) | 2026.10 | 자사 AI 플랫폼의 클라우드 사업자 환경 동작 검증을 단독 수행 (K8s·Rook-Ceph·A100 MIG, 테스트케이스 98건 중 96건 통과). 결과가 마켓플레이스 상품 등록으로 이어짐 |
| [고객사 Harbor 신설 및 이미지 이전](https://choyoungjoo123.github.io/cyj-portfolio/experience/harbor-migration.html) | 2026.11 | 운영 중인 서비스를 멈추지 않고 고객사 내부에 Harbor를 구축, containerd 미러 설정으로 이미지 공급 경로 전환 |
| [스토리지 호환성 테스트 (협력사 현장)](https://choyoungjoo123.github.io/cyj-portfolio/experience/storage-compat-test.html) | 2026.11 | 협력사 장비에 Kubernetes를 오프라인으로 구축하고 엔터프라이즈 스토리지 호환성 테스트 지원 |
| [공공기관 고객사 운영 환경 지원](https://choyoungjoo123.github.io/cyj-portfolio/experience/public-ops-support.html) | 2026.11 ~ | 대규모 GPU 폐쇄망 운영 환경에서 선임 엔지니어를 보조해 검증·반입·교육·문서화 담당 |
| [고객사 기술지원 (Help Desk)](https://choyoungjoo123.github.io/cyj-portfolio/experience/helpdesk.html) | 2026.11 ~ | 패치·인증서·장애 문의 등 기술지원 요청과 조치 누적 기록 |

## 프로젝트

| 프로젝트 | 핵심 기술 | 역할 |
|---|---|---|
| [팝업스토어 중개 플랫폼 · 하이브리드 K8s 인프라](https://choyoungjoo123.github.io/cyj-portfolio/projects/final_project.html) | AWS EKS, Terraform, Route53, VPN, MELT 관측성 | 팀장 (5명) |
| [HA 멀티 마스터 K8s 클러스터 및 신차 판매 웹](https://choyoungjoo123.github.io/cyj-portfolio/projects/project5.html) | Kubernetes, Ansible, ArgoCD, SonarQube, Chaos Mesh | 부팀장 (3명) |
| [아파트 분석 서비스 Docker Swarm 이전](https://choyoungjoo123.github.io/cyj-portfolio/projects/project4.html) | Docker Swarm, Elasticsearch, Kibana, Harbor | 팀장 (4명) |
| [아파트 실거래가 기반 주거지 추천 서비스](https://choyoungjoo123.github.io/cyj-portfolio/projects/project3.html) | Python, FastAPI, MariaDB, MongoDB | 팀장 (3명) |
| [TMDB API 영화 데이터 분석 파이프라인](https://choyoungjoo123.github.io/cyj-portfolio/projects/project2.html) | MySQL, MongoDB, Python | Data Architect (3명) |
| [DNS & SMTP 메일 서버 인프라 구축](https://choyoungjoo123.github.io/cyj-portfolio/projects/project1.html) | BIND, Postfix, Dovecot, Nginx | 팀장 (3명) |

## 사이트 구조

```
├── index.html            # 메인 (About · Skills · Experience · Projects · Contact)
├── style.css             # 공통 스타일
├── main.js               # 내비게이션 스크롤
├── experience/           # 실무 경험 상세 (에이프리카, 실무 사례 페이지, case.css 공통 스타일)
├── data/helpdesk.js      # Help Desk 기록 데이터
├── projects/             # 프로젝트 상세 페이지
└── images/               # 아키텍처 다이어그램 및 이미지
```

HTML·CSS·JavaScript로 만든 정적 사이트이며 GitHub Pages로 배포합니다. `main` 브랜치에 푸시하면 자동으로 반영됩니다.

### Help Desk 기록 추가하기

`data/helpdesk.js`의 `window.HELPDESK` 배열에 한 줄을 추가하고 푸시하면 [Help Desk 페이지](https://choyoungjoo123.github.io/cyj-portfolio/experience/helpdesk.html)에 반영됩니다. 순서는 상관없고 화면에서 날짜 최신순으로 정렬되며, 요청 유형 필터 버튼도 자동으로 생깁니다.

```js
{ date: "2026.12.01", customer: "연구기관", type: "설치", content: "고객 요청 요약", action: "내가 한 일", result: "완료" },
```

- `date`는 `YYYY.MM.DD` 형식으로 씁니다 (정렬 기준).
- `result`는 `완료` / `진행 중` / `이관` 중 하나, 미정이면 `""` (화면에 "—"로 표시).
- 고객사명, IP, 도메인, 호스트명, 버전 번호는 쓰지 않습니다.

## 연락처

- Email: youngjoo5063@naver.com
- GitHub: [@Choyoungjoo123](https://github.com/Choyoungjoo123)
