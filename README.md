# 안녕하세요, 너구리(ㄴㄱㄹ)입니다 🦝

정보보안(NCS) 과정에서 배운 내용을 **직접 돌려 볼 수 있는 도구**로 만들고 있습니다. 판정 기준마다 국제표준(ISO/IEC·NIST·RFC)·국내 법령·직접 정한 값을 구분해 문서(`spec.md`)로 남기는 것을 원칙으로 합니다. 웹 도구는 모두 서버 없이 브라우저에서 바로 실행됩니다.

## 보안관제 · 침해사고 대응

| 프로젝트 | 내용 | 데모 |
|---|---|---|
| [로그 상관분석 타임라인](https://github.com/duwkftn/log-correlation) | 로그 5종을 공통 스키마로 정규화, 출발지 IP·시간 창 상관 분석, 정탐 판정 점수, 4W 초안 | [열기](https://duwkftn.github.io/log-correlation/) |
| [침해사고 대응 분기 시뮬레이터](https://github.com/duwkftn/ir-branch-sim) | 대응 7단계 분기형 시나리오 5개, 선택에 따른 증거 소실·장애 지속, 보고서 채점 | [열기](https://duwkftn.github.io/ir-branch-sim/) |
| [정탐·오탐 판정 훈련](https://github.com/duwkftn/log_trainer) | 결정표 기반 판정 + 근거 문장 채점, 시나리오 생성기 | [열기](https://duwkftn.github.io/log_trainer/) |
| [탐지 룰 배틀과 학기 대시보드](https://github.com/duwkftn/detection-rule-battle) | 6·7장 로그를 무작위 재생, 조건·임계치 룰 언어(정규식 없음), 정탐×1−오탐×2−미탐×1−실행 시간 실시간 점수판, 13·14·15장 학기 대시보드 | [열기](https://duwkftn.github.io/detection-rule-battle/) |

## 네트워크 보안

| 프로젝트 | 내용 | 데모 |
|---|---|---|
| [네트워크 보안 설계 시뮬레이터](https://github.com/duwkftn/netsec-designer) | 5구간 장비 배치, 접근제어 정책표, 요구사항 20개 자동 검사, 용량 계산 | [열기](https://duwkftn.github.io/netsec-designer/) |
| [방화벽 정책 패킷 시뮬레이터](https://github.com/duwkftn/fw-policy-sim) | 패킷 판정 애니메이션, 섀도잉·중복·상관 이상 탐지, 변경 이력·복원 | [열기](https://duwkftn.github.io/fw-policy-sim/) |

## 시스템 · 애플리케이션 보안

| 프로젝트 | 내용 | 데모 |
|---|---|---|
| [리눅스 자산 점검 세트](https://github.com/duwkftn/report) | 읽기 전용 Python 점검 스크립트(18개 항목), 자산 대장, 점검 결과서 | [열기](https://duwkftn.github.io/report/) |
| [계정·비밀번호 설계 실습실](https://github.com/duwkftn/account-password-lab) | 계정 점검 체크리스트, 정책별 공격 성공 시간, PAM·sshd 설정 생성 | [열기](https://duwkftn.github.io/account-password-lab/) |
| [SQL 인젝션 실습 랩](https://github.com/duwkftn/SQLi-Lab-Vulnerable-vs-Safe-Login) | 브라우저 안 실제 SQLite로 취약 vs 바인딩 비교, DB 최소 권한, WAF 로그 | [열기](https://duwkftn.github.io/SQLi-Lab-Vulnerable-vs-Safe-Login/) |
| [시큐어코딩 약점 찾기 퀴즈](https://github.com/duwkftn/secure-coding-quiz) | 5개 언어 30문제, 보안약점 14종, 수정 코드 자동 판정 | [열기](https://duwkftn.github.io/secure-coding-quiz/) |
| [NCS 종합 점검 서버](https://github.com/duwkftn/ncs-assessment-server) | Node 서버(무의존), 정답 서버 전용·세션·CSRF·CSP, 빈칸 자동 채점, 서술형 루브릭 초안→교수 확정, 정답률·변별도 → SPEC 반영 | [열기](https://duwkftn.github.io/ncs-assessment-server/) |
| [NCS CTF 플랫폼](https://github.com/duwkftn/ncs-ctf-platform) | 13장 서버를 이어 쓴 CTF: 팀별 동적 플래그(HMAC)·제출 제한, 결함 제보함 5단계·수정·재확인, 공격·보고·방어 점수 | [열기](https://duwkftn.github.io/ncs-ctf-platform/) |

## 정보보호 관리 · 운영

| 프로젝트 | 내용 | 데모 |
|---|---|---|
| [위험 평가 · 처리 계획](https://github.com/duwkftn/risk-assessment) | 위험도 계산, 처리 유형·조치 기간 제안, 정보보호 대책 명세서, 방법론 4종 비교 | [열기](https://duwkftn.github.io/risk-assessment/) |
| [보안 솔루션 운영 점검 콘솔](https://github.com/duwkftn/Security-Solution-Inspection-Console) | 솔루션 운영 현황 점검, 미준수·개선안, 정기 점검 계획표, 개념 카드 | [열기](https://duwkftn.github.io/Security-Solution-Inspection-Console/) |
| [패치·변경 관리 시뮬레이터](https://github.com/duwkftn/patch-change-sim) | 공지 시급성·영향 분류, 적용 계획·변경 관리 문서, 확률적 실패와 롤백, 적용 보고서 자동 작성 | [열기](https://duwkftn.github.io/patch-change-sim/) |

## 클라우드 인프라 실습

[chatbot](https://github.com/duwkftn/chatbot) (Docker · Kubernetes 배포) · [cloud-lab](https://github.com/duwkftn/cloud-lab) (Jenkins 파이프라인) · [terraform-lab](https://github.com/duwkftn/terraform-lab) (Terraform Cloud)

## 기술

`JavaScript` `Node.js` `HTML/CSS` `Python` `Docker` `Kubernetes` `Jenkins` `Terraform` · 참고 기준: ISO/IEC 27001·27005·27035, NIST SP 800-41·800-61, RFC 3227, 정보통신망법, 개인정보 보호법
