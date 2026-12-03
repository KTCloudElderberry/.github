# ☁️KTCloud Tech up 클라우드 인프라 5기 심화 프로젝트 (5팀 엘더베리)

본 프로젝트는 KTCloud Tech up 클라우드 인프라 5기에서 진행한 심화 프로젝트입니다.

<br>

## 💡프로젝트 개요

> **주제: 하이브리드 클라우드 기반 장애 진단, 반자동 복구 플랫폼**

AWS를 운영 사이트(Active), 온프레미스를 대기 사이트(Standby)로 두고, 서비스와 분리된 KT Cloud에서 장애를 감지·진단해 복구하는 하이브리드 클라우드 장애 대응 플랫폼입니다.

| 단계 | 내용 |
| --- | --- |
| 01. 서비스 | AWS에서 쿠폰 발급 서비스를 운영하고, 온프레미스로 DB를 실시간 복제 |
| 02. 관측 | KT Cloud에서 양쪽 사이트 지표와 사용자 접속 상태를 수집해 장애를 감지하고 알림 |
| 03. 진단 및 복구 | 진단 엔진이 알림을 분석해 장애 원인을 판단하고 Pod 장애는 자동으로 복구 |
| 04. 사이트 전환 | AWS 사이트 장애 시 온프레미스 준비 상태를 확인하고 Cloudflare로 트래픽 전환 |

사이트 전환은 복구 엔진이 안전 조건을 확인한 뒤 **관리자 승인을 받아 실행하는 반자동 방식**으로, 잘못된 판단으로 인한 데이터 유실을 막습니다.

<br>

## 💬기획 의도 및 주제 선정

### 1. 기획 배경

<img width="1168" height="678" alt="image" src="https://github.com/user-attachments/assets/c0c9e4e8-262d-4740-bdba-9bdb38b4da73" />

| 사례 | 내용 |
| --- | --- |
| Roblox | 서비스 디스커버리 및 헬스 체크 등을 맡은 Consul 클러스터 하나가 불안정해짐. 모니터링도 Consul에 의존해 진단이 크게 지연됨 |
| Cloudflare | WAF 정규식 하나가 전 세계 CPU를 소진. 단계적 배포 없이 전역 반영. 알림 3분, 원인 특정 18분, 차단 25분 |
| Facebook | 백본 라우터 설정 변경, 검사 도구의 버그로 차단 실패. DNS 손실로 내부 복구 도구까지 마비되어 현장 출동 |

<br>

### 2. 현황 분석 및 문제점 진단

<img width="1147" height="676" alt="image" src="https://github.com/user-attachments/assets/d02b6ac1-d7e1-48cf-b856-46999e6c8e2b" />

| 구분 | 내용 |
| --- | --- |
| 단일 장애점 | 서비스 디스커버리, 네트워크 같은 핵심 구성요소 하나가 무너지자 그 위에 얹힌 서비스 전체가 함께 멈춘다 |
| 진단 및 복구 지연 | 모니터링과 복구 도구가 장애 난 시스템에 의존하고 있어, 문제를 보고 고치는 수단까지 함께 마비된다 |
| **핵심 문제점** | 서비스와 관제가 같은 곳에 묶여 있으면 장애 순간에 감지, 진단, 복구가 한꺼번에 멈추고, 사람이 원인을 찾는 동안 서비스 중단 시간이 길어진다 |

따라서 저희는 **서비스와 분리된 관제 영역(KT Cloud)을 두고, 장애를 자동으로 감지, 진단해서 다른 사이트로 넘기는 플랫폼**을 제작하였습니다.

<br>

### 3. 차별화 포인트

- **관제 분리:** 모니터링·진단·복구 엔진을 서비스 사이트와 분리된 KT Cloud에 배치
- **안팎 동시 감시:** 클러스터 안쪽 지표(Prometheus Agent)와 사용자 관점의 외부 점검(Blackbox)을 함께 사용
- **안전 조건 기반 전환:** DB 복제 연결·지연, 온프렘 노드·앱 상태를 확인하고, 조건을 만족하지 않으면 전환을 보류(HOLD)
- **실시간 DB 복제:** CloudNativePG로 AWS → 온프레미스 스트리밍 복제를 유지해 RPO 최소화

<br>

## 🗓️프로젝트 수행 일정

2026.11.05 ~ 2026.12.04 / 전체 수행 일정

| 단계 (Phase) | 기간 | 주요 수행 | 핵심 산출물 |
| --- | --- | --- | --- |
| 1. 기획 및 설계 | 11/05 ~ 11/13 | 주제 선정, 팀 빌딩 및 역할 분담 확정<br>아키텍처 설계, 멘토링(11/11) 피드백 반영 후 구조 수정 및 초기 구축 | 역할 분담 시트<br>아키텍처 설계서 |
| 2. 인프라 구축 및 개발 | 11/17 ~ 11/23 | 파트별 로컬 개발 및 인프라 구축<br>강사님 미팅 후 기획안 수정(11/18), 기술 스택 발표(11/20) | 수정 기획안<br>기술 스택 발표 자료 |
| 3. 통합 및 테스트 | 11/24 ~ 12/02 | 사이트 간 연결 및 엔진 연동 통합 테스트<br>최종 멘토링(11/25) 반영, 장애 시나리오(Pod·사이트 전환) 검증 | 통합 환경<br>장애 테스트 결과 |
| 4. 발표 준비 및 제출 | 11/23 ~ 12/03 | 발표 PPT 제작, 시연 영상 촬영 및 편집<br>산출물 및 PPT 최종 제출 (12/03 18:00 마감) | 최종 발표 PPT<br>시연 영상 |
| 5. 최종 발표 | 12/04 | 최종 발표 및 질의응답 | GitHub 저장소 |

<br>

## 📑전체 아키텍처 구성도

<img width="509" height="421" alt="image" src="https://github.com/user-attachments/assets/cda466e6-063c-44b5-b013-bd09f3282ee3" />

<br>

## 🛠️활용한 기술

| 분류 | 기술 |
| --- | --- |
| Infra / Network | ![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white) ![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white) |
| AWS (Active) | ![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white) ![Amazon VPC](https://img.shields.io/badge/Amazon%20VPC-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![NAT Gateway](https://img.shields.io/badge/NAT%20Gateway-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![S3 Gateway Endpoint](https://img.shields.io/badge/S3%20Gateway%20Endpoint-569A31?style=flat-square&logo=amazons3&logoColor=white) ![ALB](https://img.shields.io/badge/ALB-8C4FFF?style=flat-square&logo=amazonwebservices&logoColor=white) ![Amazon EKS](https://img.shields.io/badge/Amazon%20EKS-FF9900?style=flat-square&logo=amazoneks&logoColor=white) ![Karpenter](https://img.shields.io/badge/Karpenter-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![HPA](https://img.shields.io/badge/HPA-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square&logo=amazons3&logoColor=white) |
| On-Prem (Standby) | ![k3s](https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=white) ![cloudflared](https://img.shields.io/badge/cloudflared-F38020?style=flat-square&logo=cloudflare&logoColor=white) |
| Database | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![CloudNativePG](https://img.shields.io/badge/CloudNativePG-4169E1?style=flat-square&logo=postgresql&logoColor=white) |
| CI/CD | ![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo%20CD-EF7B4D?style=flat-square&logo=argo&logoColor=white) ![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![GHCR](https://img.shields.io/badge/GHCR-181717?style=flat-square&logo=github&logoColor=white) ![Gitleaks](https://img.shields.io/badge/Gitleaks-CC2936?style=flat-square) ![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=flat-square&logo=aqua&logoColor=white) |
| Monitoring | ![Prometheus Agent](https://img.shields.io/badge/Prometheus%20Agent-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Blackbox Exporter](https://img.shields.io/badge/Blackbox%20Exporter-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Alertmanager](https://img.shields.io/badge/Alertmanager-E6522C?style=flat-square&logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) |
| 진단 엔진 | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Httpx](https://img.shields.io/badge/Httpx-3776AB?style=flat-square&logo=python&logoColor=white) ![systemd](https://img.shields.io/badge/systemd-30D475?style=flat-square&logo=linux&logoColor=white) |
| 복구 엔진 | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) ![Httpx](https://img.shields.io/badge/Httpx-3776AB?style=flat-square&logo=python&logoColor=white) ![Boto3](https://img.shields.io/badge/Boto3-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Kubernetes SDK](https://img.shields.io/badge/Kubernetes%20SDK-326CE5?style=flat-square&logo=kubernetes&logoColor=white) |
| Notification | ![Discord](https://img.shields.io/badge/Discord-5865F2?style=flat-square&logo=discord&logoColor=white) |

<br>

## 🚨장애 시나리오

### 1. Pod 장애

Pod가 반복해서 죽거나 준비되지 않으면 알림이 진단 엔진으로 전달되고, 복구 엔진이 해당 Deployment를 자동으로 복구합니다.

<br>

### 2. AWS 사이트 장애

1. KT 모니터링이 AWS 서비스 장애 감지
2. 진단 엔진이 여러 지표를 분석해 `SITE_OUTAGE` 의심 진단
3. 복구 엔진이 온프레미스 API, DB Replica, 복제 지연 확인
4. 관리자에게 DR 승인 요청
5. 승인 후 AWS Primary Fencing 안전 조건 재검증
6. 온프레미스 PostgreSQL을 Primary로 승격
7. 온프레미스 API의 실제 쓰기 요청 성공 확인
8. 서비스 진입점을 온프레미스로 전환
9. 외부 사용자 요청 검증 후 DR 완료 기록

<br>

### 3. 복구 불가능

1. 복구 엔진이 DR 실행을 차단
2. 장애 원인 및 차단 사유 기록
3. 관리자에게 알림
4. 안전 조건이 충족되면 재진단 및 재승인

<br>

## 📊테스트 결과

| 항목 | 목표 | 결과 |
| --- | --- | --- |
| 장애 감지 (MTTD) | 2분 | **1분 30초** ✅ |
| 사이트 전환 (RTO) | 5분 | **3분 40초** ✅ |
| 데이터 유실 (RPO) | 1분 | (측정 후 기입) |

<br>

## 👥 팀원

<table>
  <tr>
    <th align="center" width="140">On-Premise</th>
    <th align="center" width="140">복구 엔진</th>
    <th align="center" width="140">Monitoring</th>
    <th align="center" width="140">AWS · IaC</th>
    <th align="center" width="140">진단 엔진</th>
    <th align="center" width="140">CI/CD</th>
  </tr>
  <tr>
    <td align="center"><img src="https://github.com/jsk1109.png" width="90" /></td>
    <td align="center"><img src="https://github.com/dudqo16121-collab.png" width="90" /></td>
    <td align="center"><img src="https://github.com/wonee1.png" width="90" /></td>
    <td align="center"><img src="https://github.com/heliosastra712.png" width="90" /></td>
    <td align="center"><img src="https://github.com/po3ric.png" width="90" /></td>
    <td align="center"><img src="https://github.com/Kyoung1025.png" width="90" /></td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/jsk1109">고준석</a></td>
    <td align="center"><a href="https://github.com/dudqo16121-collab">김영배</a></td>
    <td align="center"><a href="https://github.com/wonee1">김채원</a></td>
    <td align="center"><a href="https://github.com/heliosastra712">김태현</a></td>
    <td align="center"><a href="https://github.com/po3ric">박재영</a></td>
    <td align="center"><a href="https://github.com/Kyoung1025">이경현</a></td>
  </tr>
  <tr>
    <td align="center" valign="top"><b>온프레미스</b><br><br><sub>k3s · CloudNativePG · cloudflared</sub><br><br>온프레미스 Standby 클러스터 구축<br>AWS → 온프렘 DB 실시간 복제<br>장애 전환·원복 검증</td>
    <td align="center" valign="top"><b>복구 엔진</b><br><br><sub>FastAPI · Boto3 · Kubernetes SDK</sub><br><br>전환 안전 조건 검증<br>관리자 승인 기반 DB 승격<br>DNS 전환<br>복구 이력 관리</td>
    <td align="center" valign="top"><b>모니터링</b><br><br><sub>Prometheus · Blackbox Exporter<br>Alertmanager · Grafana</sub><br><br>KT Cloud 관제 서버 구축<br>하이브리드 지표 수집<br>SLO 기반 알림 설계<br>진단 엔진 연동<br>대시보드</td>
    <td align="center" valign="top"><b>AWS, IaC</b><br><br><sub>Terraform · Amazon EKS · Karpenter</sub><br><br>AWS 인프라 코드화<br>EKS 노드 자동 확장 구성<br>사이트 간 Tailscale 네트워크</td>
    <td align="center" valign="top"><b>진단 엔진</b><br><br><sub>FastAPI · Pydantic · SQLite</sub><br><br>Alertmanager 알림 수신<br>장애 유형 진단<br>incident 관리<br>복구 엔진 이벤트 전달</td>
    <td align="center" valign="top"><b>CI/CD</b><br><br><sub>Jenkins · Argo CD · Kustomize</sub><br><br>빌드·보안 검사 CI 파이프라인<br>GitOps 기반 AWS·온프렘 동시 배포<br>배포 후 스모크 테스트</td>
  </tr>
  <tr>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-onprem"><img src="https://img.shields.io/badge/elderberry--onprem-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-recovery"><img src="https://img.shields.io/badge/elderberry--recovery-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-monitoring"><img src="https://img.shields.io/badge/elderberry--monitoring-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-aws"><img src="https://img.shields.io/badge/elderberry--aws-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-diagnosis-engine"><img src="https://img.shields.io/badge/elderberry--diagnosis--engine-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
    <td align="center"><a href="https://github.com/KTCloudElderberry/elderberry-gitops"><img src="https://img.shields.io/badge/elderberry--gitops-181717?style=flat-square&logo=github&logoColor=white" /></a></td>
  </tr>
</table>

<br>
