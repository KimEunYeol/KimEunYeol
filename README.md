# 김은열

**데이터·AI 소프트웨어 엔지니어**

데이터를 모으고 다듬어 서비스에 연결하는 일을 해왔습니다. 공공·제조 분야에서 데이터 파이프라인과 AI 운영 백엔드를 만들고, 운영 중 생기는 지연과 오류를 살피며 일했습니다. 지금은 파이프라인의 실행 결과와 데이터 품질을 함께 확인하는 사내 플랫폼을 만들고 있습니다.

[포트폴리오](https://kimeunyeol.github.io/) · [이력서 PDF 저장](https://github.com/KimEunYeol/kimeunyeol.github.io/raw/refs/heads/main/assets/resume.pdf)

## 다루는 기술

| 분야 | 기술 |
| --- | --- |
| 데이터 파이프라인 | Airflow · NiFi · Hive · S3 · Glue · PySpark · Parquet · Athena |
| AI 운영 백엔드 | Python · Kafka · Redis · Docker · SOAP 연계 |
| 플랫폼 개발 | FastAPI · Pydantic · SQLite · PostgreSQL · Flask |
| 웹 | TypeScript · React · Vue · Vite · Supabase |
| 인프라·운영 | Docker · GitLab CI/CD · GitLab Runner · AWS (EC2·S3) |
| 분석·시뮬레이션 | OR-Tools · SQL · 데이터 정제 |

## 프로젝트

**[데이터 생산 통제 플랫폼 개발](https://kimeunyeol.github.io/projects/data-production-platform/)** · 개발 중 · 아키텍처 설계·개발

가상 데이터로 파이프라인을 실행하고 정상·품질 검사 실패·검사 근거 누락을 재현했습니다. 실행이 끝났어도 검사를 통과하지 못한 데이터는 사용 가능 상태가 되지 않도록 로컬 MVP에서 검증했습니다.

| 프로젝트 · 참여 기간 | 담당 업무와 결과 |
| --- | --- |
| [AI 기반 보안솔루션 관리 업무 효율화](https://kimeunyeol.github.io/projects/ai-security-management/)<br>2026.09.07–2026.10.30 | 현장 투입에 앞서 개발 자료와 코드를 전달했습니다. 참여 기간에는 보안 데이터 수집 원천 추가, 대상별 분류 로직 수정과 관리 업무용 에이전트 개발을 맡았습니다. |
| [제조 물류 운송 최적화 시뮬레이션](https://kimeunyeol.github.io/projects/transport-optimization/)<br>2026.07.06–2026.09.04 | **단독 PL**로 현업과 운송 데이터 요건을 협의하고 OR-Tools 배차 모델의 제약조건과 검증 기준을 정했습니다. 공차 복귀와 여러 날에 걸친 운행을 반영해 집계를 보정하고, 같은 물동량에서 차량 수·운행 횟수·운송비를 비교했습니다. |
| [사내 데이터 워크플로우 자동화 솔루션](https://kimeunyeol.github.io/projects/internal-workflow-automation/)<br>2026.01–2026.05 | **사내 솔루션 PL**로 프로그램과 DB를 설계하고 개발 환경을 구성했습니다. Python·Airflow로 자동화 로직을 구현하고 설계·개발 산출물을 관리했습니다. |
| [데이터레이크 추가 운영 개발](https://kimeunyeol.github.io/projects/data-lake-environment-support/)<br>2025.12.01–2025.12.31 | 데이터 삭제 로직을 테스트하고 Airflow에 로그 정리와 작업 상태 점검 기능을 추가했습니다. 이듬해 1월 후속 지원에서는 GitLab Runner 장애를 조치하고 개발·배포 재개를 확인했습니다. |
| [분석 인프라 통합·전환](https://kimeunyeol.github.io/projects/infrastructure-transition/)<br>2025.01–2025.07 | 클라우드에서 사내 스토리지로 이전할 때 바꿔야 할 파일 경로, Airflow 메타데이터·로그 위치, ETL 작업 분할 기준을 정리해 후속 설계에서 검토할 항목을 남겼습니다. |
| [제조 데이터 레이크 고도화](https://kimeunyeol.github.io/projects/data-lake-upgrade/)<br>2024.03–2024.10 | **데이터 이관·검증을 기술적으로 이끌었습니다.** 테이블별로 전체·파티션·병합 갱신 방식을 정하고, Airflow 작업이 끝나면 원천과 Athena 조회 결과의 건수를 대조해 적재 여부를 확인했습니다. |
| [제조 AI 운영 백엔드 확장 구축](https://kimeunyeol.github.io/projects/manufacturing-ai-backend/)<br>2023.03–2023.12 | 신규 사업 부문의 AI 운영 인프라 구축과 모델 적용 확대에 참여했습니다. 현장대리인으로 일정과 이슈를 관리했습니다. |
| [공공 재정 데이터 분석 플랫폼 구축](https://kimeunyeol.github.io/projects/public-finance-analytics/)<br>2023.01–2023.02 | Docker 기반 분석 환경을 구축하고 NiFi로 데이터를 수집·전달하는 흐름을 설계하고 구현했습니다. |
| [제조 AI 운영 백엔드 확산 구축](https://kimeunyeol.github.io/projects/manufacturing-ai-backend/)<br>2022.07–2022.12 | AI 운영 백엔드 구축에 참여하고 프로젝트 리더로서 협업 일정과 신규 인력 교육을 맡았습니다. |
| [제조 AI 운영 백엔드 구축](https://kimeunyeol.github.io/projects/manufacturing-ai-backend/)<br>2021.06–2022.06 | 운영 중 데이터를 다시 수집하는 절차를 검토하고, 운영자가 재수집과 재처리를 요청할 수 있는 API를 제안했습니다. |
| [제조 공정 데이터 수집](https://kimeunyeol.github.io/projects/manufacturing-process-collection/)<br>2021.02–2021.04 | CSV 수집 데이터를 일별로 적재하고 임시 테이블을 정리하는 절차를 개발했습니다. 표본 데이터로 적재와 정리가 정상 동작하는지 확인했습니다. |
| [공공 빅데이터 플랫폼 구축](https://kimeunyeol.github.io/projects/public-big-data-platform/)<br>2020.07–2020.12 | 공공기관의 빅데이터 플랫폼 구축에 참여했습니다. |
| [스마트공장 MES 데이터 분석](https://kimeunyeol.github.io/projects/smart-factory-mes/)<br>2019.03–2019.06 | 제조실행시스템(MES) 데이터를 분석하고, 데이터 활용에 필요한 SQL 프로시저를 작성·검수했습니다. |

## 개인 프로젝트

**[음악동아리 홈페이지](https://gain-music-club.vercel.app)** — 방문자가 공연 일정과 활동 기록을 볼 수 있는 웹사이트를 공개했습니다. 운영자 화면도 구현했으며 로그인·저장·업로드 기능은 권한 검증 전까지 비활성화했습니다. `React` `Vue` `TypeScript` `Vite` · [코드](https://github.com/KimEunYeol/gain)

**[랩타일링크](https://reptilelink.netlify.app/)** — 개체별 체중 변화와 피딩 일정을 모바일에서 확인하고 개체 프로필을 공유할 수 있는 웹 서비스를 배포했습니다. `React` `TypeScript` `Vite` `Supabase` `Netlify`

## 경력

| 회사 · 재직 기간 | 담당 업무 |
| --- | --- |
| 누리꿈소프트<br>2020.06.15–재직 중 | 응용 소프트웨어 개발. 공공·제조 데이터 파이프라인과 AI 운영 백엔드를 개발하고, 보안 데이터 수집과 물류 배차 시뮬레이션을 담당했습니다. |
| 아이티스코<br>2019.03–2019.06 · 인턴 | 스마트공장 제조실행시스템(MES) 데이터를 분석하고 SQL 프로시저를 작성·검수했습니다. |

## 학력·자격

컴퓨터공학 학사 · 정보처리기사 · SQL 개발자(SQLD)
