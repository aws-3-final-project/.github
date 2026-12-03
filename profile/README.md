# 굿닥터 동물병원

> KDT AWS 최종 프로젝트. **초안**이며, "예정"으로 표시한 내용은 팀 협의 후 확정합니다.

기존 PetClinic 프로젝트를 **시스템 관리자 · 병원 · 고객**이 함께 쓰는 동물병원 예약·진료 서비스로 바꿉니다.

## 무엇이 바뀌나

| 항목 | 레거시 (PetClinic) | 굿닥터 동물병원 (예정) |
|---|---|---|
| 사용자 | 구분 없음 | 시스템 관리자 / 병원 / 고객 |
| 로그인·권한 | 없음 | 로그인 후 역할에 따라 화면과 API 분리 |
| 데이터 범위 | 누구나 전체 조회·수정 | 병원은 자기 병원, 고객은 자기 정보만 |
| 병원·수의사 | 조회만 가능 | 시스템 관리자와 병원이 관리 |

## 사용자 (예정)

| 사용자 | 설명 | 주요 기능 |
|---|---|---|
| **시스템 관리자** | 서비스 전체 운영 | 병원 등록·승인, 계정 관리, 기준 데이터 관리, 전체 현황 조회 |
| **병원** | 동물병원 운영자·수의사 | 병원 정보·수의사 관리, 예약 승인·변경, 진료 기록 작성 |
| **고객** | 반려동물 보호자 | 회원 가입, 반려동물 등록, 병원 검색, 예약·취소, 진료 기록 조회 |

| 기능 | 시스템 관리자 | 병원 | 고객 |
|---|:---:|:---:|:---:|
| 병원 등록·승인 | O | - | - |
| 병원 정보 수정 | O | 자기 병원 | - |
| 수의사 관리 | O | 자기 병원 | - |
| 반려동물 등록·수정 | - | 조회 (예약 건) | 자기 반려동물 |
| 예약 생성·취소 | - | - | 자기 예약 |
| 예약 승인·변경 | - | 자기 병원 | - |
| 진료 기록 작성 | - | 자기 병원 | - |
| 진료 기록 조회 | - | 자기 병원 | 자기 반려동물 |

## 구성

| 영역 | 역할 | 레거시 기술 |
|---|---|---|
| WEB | 화면 | React, Vite, Nginx |
| WAS | REST API | Java 21, Spring Boot, Spring Data JPA, Gradle |
| DB | 데이터 저장 | MySQL |
| Infra | AWS 인프라, CI/CD | Terraform, GitHub Actions |

```text
사용자 → WEB → WAS (/api) → DB
```

최종 AWS 아키텍처와 기술 버전은 확정 후 추가합니다.

## 팀

| 팀 | 담당 |
|---|---|
| Infra | Terraform, CI/CD |
| Frontend | web-server |
| Backend | was-server |
| Data | database |

## 저장소

| 저장소 | 내용 |
|---|---|
| [aws-3-terraform](https://github.com/aws-3-final-project/aws-3-terraform) | AWS 인프라 코드와 배포 파이프라인 |

브랜치 규칙과 수정 금지 대상은 [aws-3-terraform README](https://github.com/aws-3-final-project/aws-3-terraform#readme)를 따릅니다.

## 레거시 소스코드

이전 프로젝트 코드는 [kdt-6-aws-3](https://github.com/kdt-6-aws-3)에 있습니다.

| 저장소 | 내용 |
|---|---|
| [middle-project-web](https://github.com/kdt-6-aws-3/middle-project-web) | WEB (React, Apache) |
| [middle-project-was](https://github.com/kdt-6-aws-3/middle-project-was) | WAS (Spring Boot, Maven) |
| [container-project-web](https://github.com/kdt-6-aws-3/container-project-web) | WEB 컨테이너 버전 (React, Nginx) |
| [container-project-was](https://github.com/kdt-6-aws-3/container-project-was) | WAS 컨테이너 버전 (Spring Boot, Gradle) |
| [k8s-deploy-web](https://github.com/kdt-6-aws-3/k8s-deploy-web) | WEB Kubernetes 배포 |
| [k8s-deploy-was](https://github.com/kdt-6-aws-3/k8s-deploy-was) | WAS·DB Helm 차트 (kubeadm, EKS) |
| [k8s-terraform](https://github.com/kdt-6-aws-3/k8s-terraform) | EKS·RDS·EFS 등 Terraform |

WAS는 [spring-petclinic](https://github.com/spring-projects/spring-petclinic)(Apache-2.0)을 기반으로 합니다.
