# 김형균

[English](README.en.md) | [경력기술서](https://kimhg1995.github.io/work-history/) | [자기소개](https://work-history-4gn.pages.dev/profile) | [프로젝트 기록](https://github.com/KimHG1995/work-history)

TypeScript와 NestJS를 주로 사용하는 백엔드 개발자입니다. 구인구직 플랫폼과 교육 서비스를 거쳐 현재는 공공기관을 위한 교육 플랫폼을 개발하고 운영합니다.

기능을 설계할 때는 사용자가 겪는 불편과 배포 후 운영자가 반복하게 될 일을 함께 살펴봅니다. 기술을 선택할 때는 서비스 규모와 운영 비용, 팀이 장기적으로 관리할 수 있는 범위를 고려합니다.

## 서비스 개발과 운영

구인구직 플랫폼에서 사내 관리자 시스템을 개발하고 인터널팀을 이끌었습니다. 당시 월간 활성 사용자(MAU)는 평소 약 30만 명, 최대 100만 명이었습니다. 운영팀과 함께 반복적인 데이터 수정 요청을 살펴보고, 운영 담당자가 정산 내역과 사용자 정보를 직접 관리할 수 있도록 했습니다.

현재 담당하는 공공 교육 플랫폼은 휴면 계정을 제외한 사용자가 150만 명 이상입니다. 예약 취소와 재신청으로 같은 사람에게 안내 문자가 여러 번 발송되는 경우가 있었습니다. 장문 문자와 알림톡의 비용을 비교해 알림톡 전환을 제안했습니다. 발송 코드를 직접 수정해 **건당 발송 비용을 75% 낮췄습니다**.

## AI 개발 도구와 검증 자동화

개인 프로젝트에서는 AI가 코드를 찾고 수정할 때 어떤 도구가 도움이 되는지 실험합니다.

- [ts-graph-tools](https://github.com/KimHG1995/ts-graph-tools)로 TypeScript 분석 도구인 `@ttsc/graph`를 Codex와 Claude Code에 연결했습니다. 분석 대상 프로젝트에 별도 패키지를 설치하지 않고도 함수 호출 관계와 타입을 조회할 수 있습니다.
- [agent-bench](https://github.com/KimHG1995/agent-bench)로 Codex가 파일만 탐색할 때와 코드 그래프를 함께 사용할 때의 결과를 비교했습니다. LogLens의 세 가지 과제를 [총 18회 실행한 실험](https://github.com/KimHG1995/agent-bench/blob/main/docs/005-codex-adapter/live-benchmark.md)에서 코드 그래프를 사용했을 때 도구 호출 수는 25% 줄었습니다. 같은 실험에서 토큰 사용량은 23.9%, 실행 시간은 24.7% 늘었습니다.
- [codex-quality-setup](https://github.com/KimHG1995/codex-quality-setup)은 Codex가 변경한 파일에 맞춰 타입 검사, 린트, 테스트를 실행하고 기존 문제와 새로 발생한 문제를 구분하도록 만든 설정입니다.

운영 중에 겪은 문제와 해결 방법, 개인 프로젝트에서 만든 도구를 동료들과 공유하고 싶습니다. 팀원 누구나 같은 절차로 변경 사항을 검증하고 배포할 수 있는 환경을 함께 만드는 것이 목표입니다.

## 백엔드 사이드 프로젝트

| 프로젝트 | 주요 기능 |
| --- | --- |
| [PaperTrail](https://github.com/KimHG1995/papertrail) | PDF를 비동기로 생성합니다. 템플릿 버전을 기록하고 입력값과 결과 파일의 해시로 문서를 검증합니다. |
| [LogLens](https://github.com/KimHG1995/loglens) | API 로그를 ClickHouse에 저장하면서 시간대별 요청 수, API별 응답 시간과 오류 건수를 집계합니다. |
| [NetBox Cloud Inventory](https://github.com/KimHG1995/netbox-cloud-inventory) | AWS와 NAVER Cloud Platform의 자산 정보를 같은 형식으로 변환하고, 사용자가 승인한 변경 사항만 NetBox에 반영합니다. |

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어와 실행 환경 | TypeScript, JavaScript, Node.js |
| 백엔드 | NestJS, Express, REST API, 비동기 처리 |
| 데이터베이스와 캐시 | MySQL, PostgreSQL, Redis, DynamoDB, ClickHouse |
| 클라우드와 인프라 | AWS, NAVER Cloud Platform, Docker, Nginx |
| 개발과 운영 | GitHub Actions, 모니터링, 테스트 자동화, MCP |
