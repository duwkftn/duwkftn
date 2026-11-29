# 안녕하세요, 너구리(ㄴㄱㄹ)입니다 🦝

정보보안(NCS) 과정에서 배운 내용을 **직접 돌려 볼 수 있는 도구**로 만들고 있습니다. 판정 기준마다 국제표준(ISO/IEC·NIST·RFC)·국내 법령·직접 정한 값을 구분해 문서(`spec.md`)로 남기는 것을 원칙으로 합니다. 1~12장 도구는 서버 없이 브라우저에서 바로 실행되고, 13~15장은 외부 패키지 없는 Node 서버이며 데모는 브라우저에서 같은 로직으로 돌아갑니다.

아래 도구는 『AI 에이전트 X 정보보안산업기사 과정평가 자격 과정』의 장별 실습 프로젝트입니다.

## 1부 · 기초: 혼자 만드는 단일 앱

| 장 | 프로젝트 | 내용 | 직무 | 데모 |
|---|---|---|---|---|
| 1 | [계정·비밀번호 설계 실습실](https://github.com/duwkftn/account-password-lab) | 계정 점검 체크리스트, 정책별 공격 성공 시간, PAM·sshd 설정 생성 | 시스템 보안 | [열기](https://duwkftn.github.io/account-password-lab/) |
| 2 | [리눅스 자산 점검 세트](https://github.com/duwkftn/report) | 읽기 전용 Python 점검 스크립트(18개 항목), 자산 대장, 점검 결과서 | 시스템 보안 | [열기](https://duwkftn.github.io/report/) |
| 3 | [방화벽 정책 패킷 시뮬레이터](https://github.com/duwkftn/fw-policy-sim) | 패킷 판정 애니메이션, 섀도잉·중복·상관 이상 탐지, 변경 이력·복원 | 네트워크 보안 | [열기](https://duwkftn.github.io/fw-policy-sim/) |
| 4 | [시큐어코딩 약점 찾기 퀴즈](https://github.com/duwkftn/secure-coding-quiz) | 5개 언어 30문제, 보안약점 14종, 수정 코드 자동 판정 | 애플리케이션 보안 | [열기](https://duwkftn.github.io/secure-coding-quiz/) |

## 2부 · 백엔드·테스트·데이터

| 장 | 프로젝트 | 내용 | 직무 | 데모 |
|---|---|---|---|---|
| 5 | [SQL 인젝션 실습 랩](https://github.com/duwkftn/SQLi-Lab-Vulnerable-vs-Safe-Login) | 브라우저 안 실제 SQLite로 취약 vs 바인딩 비교, DB 최소 권한, WAF 로그 | 애플리케이션 보안 | [열기](https://duwkftn.github.io/SQLi-Lab-Vulnerable-vs-Safe-Login/) |
| 6 | [정탐·오탐 판정 훈련](https://github.com/duwkftn/log_trainer) | 결정표 기반 판정 + 근거 문장 채점, 시나리오 생성기 | 보안관제 | [열기](https://duwkftn.github.io/log_trainer/) |
| 7 | [로그 상관분석 타임라인](https://github.com/duwkftn/log-correlation) | 로그 5종을 공통 스키마로 정규화, 출발지 IP·시간 창 상관 분석, 정탐 판정 점수, 4W 초안 | 보안관제 | [열기](https://duwkftn.github.io/log-correlation/) |
| 8 | [보안 솔루션 운영 점검 콘솔](https://github.com/duwkftn/Security-Solution-Inspection-Console) | 솔루션 운영 현황 점검, 미준수·개선안, 정기 점검 계획표, 개념 카드 | 보안 운영 | [열기](https://duwkftn.github.io/Security-Solution-Inspection-Console/) |

## 3부 · 시나리오 시뮬레이션

| 장 | 프로젝트 | 내용 | 직무 | 데모 |
|---|---|---|---|---|
| 9 | [위험 평가 · 처리 계획](https://github.com/duwkftn/risk-assessment) | 위험도 계산, 처리 유형·조치 기간 제안, 정보보호 대책 명세서, 방법론 4종 비교 | 정보보호 관리 | [열기](https://duwkftn.github.io/risk-assessment/) |
| 10 | [네트워크 보안 설계 시뮬레이터](https://github.com/duwkftn/netsec-designer) | 5구간 장비 배치, 접근제어 정책표, 요구사항 20개 자동 검사, 용량 계산 | 네트워크 보안 | [열기](https://duwkftn.github.io/netsec-designer/) |
| 11 | [침해사고 대응 분기 시뮬레이터](https://github.com/duwkftn/ir-branch-sim) | 대응 7단계 분기형 시나리오 5개, 선택에 따른 증거 소실·장애 지속, 보고서 채점 | 침해사고 대응 | [열기](https://duwkftn.github.io/ir-branch-sim/) |
| 12 | [패치·변경 관리 시뮬레이터](https://github.com/duwkftn/patch-change-sim) | 공지 시급성·영향 분류, 적용 계획·변경 관리 문서, 확률적 실패와 롤백, 적용 보고서 자동 작성 | 보안 운영 | [열기](https://duwkftn.github.io/patch-change-sim/) |

## 4부 · 통합과 대회

13장 서버를 14장이 이어 쓰고, 15장이 다시 그 위에 기능을 더합니다. 장마다 그 시점의 서버 전체가 들어 있습니다.

| 장 | 프로젝트 | 내용 | 직무 | 데모 |
|---|---|---|---|---|
| 13 | [NCS 종합 점검 서버](https://github.com/duwkftn/ncs-assessment-server) | 정답 서버 전용·세션·CSRF·CSP, 빈칸 자동 채점, 서술형 루브릭 초안 → 교수 확정, 정답률·변별도 → SPEC 반영 | 웹 서비스 개발(보안 설계) | [열기](https://duwkftn.github.io/ncs-assessment-server/) |
| 14 | [NCS CTF 플랫폼](https://github.com/duwkftn/ncs-ctf-platform) | 13장 서버 + CTF: 팀별 동적 플래그(HMAC)·제출 제한, 결함 제보함 5단계·수정·재확인, 공격·보고·방어 점수 | 취약점 진단·보고 | [열기](https://duwkftn.github.io/ncs-ctf-platform/) |
| 15 | [탐지 룰 배틀과 학기 대시보드](https://github.com/duwkftn/detection-rule-battle) | 13·14장 서버 + 룰 배틀: 6·7장 로그 무작위 재생, 조건·임계치 룰 언어, 정탐×1−오탐×2−미탐×1−실행 시간 실시간 점수판, 학기 대시보드 | 보안관제(탐지 룰) | [열기](https://duwkftn.github.io/detection-rule-battle/) |

## 클라우드 인프라 실습

[chatbot](https://github.com/duwkftn/chatbot) (Docker · Kubernetes 배포) · [cloud-lab](https://github.com/duwkftn/cloud-lab) (Jenkins 파이프라인) · [terraform-lab](https://github.com/duwkftn/terraform-lab) (Terraform Cloud)

## 기술

`JavaScript` `Node.js` `HTML/CSS` `Python` `Docker` `Kubernetes` `Jenkins` `Terraform` · 참고 기준: ISO/IEC 27001·27005·27035, NIST SP 800-41·800-61, RFC 3227, 정보통신망법, 개인정보 보호법
