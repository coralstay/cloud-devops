---
title: cloud-devops-references
description: cloud-devops 트랙의 보유 원서·공식 문서 12건 및 연동 오픈소스 패키지·CLI 도구 버전 목록
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-19'
updated_date: '2026-12-19'
---

# cloud-devops 참고 자료 및 오픈소스 매핑

<!-- [왜] 학습 트랙이 참조하는 원서 스냅샷, 공식 표준 문서, 핀 고정(Pinned) 오픈소스 저장소 버전을 추적 가능하게 기록한다. -->
<!-- [동작] contents/ 내 12건의 도서·공식 문서 목록과 .opensource/BOOK_OSS_MAP.json에 연결된 오픈소스 9종 및 CLI 도구 10종의 버전을 정리한다. -->
<!-- [확인] .opensource/BOOK_OSS_MAP.json, .opensource/MANIFEST.json 및 contents/ 실제 항목 대조로 목록 일치를 확인한다. -->
<!-- [한계] .opensource/ 심볼릭 링크 및 contents/ 원문 파일은 .gitignore 격리 대상이므로 Git 저장소에는 매핑 메타데이터만 추적된다. -->

## 1. 보유 원문 및 공식 문서 소스 (`contents/`, 12건)

아래 12건은 [`.opensource/BOOK_OSS_MAP.json`](../.opensource/BOOK_OSS_MAP.json) 및 [`.opensource/MANIFEST.json`](../.opensource/MANIFEST.json)에 등록된 트랙 원천 소스입니다.

| 구분 | 항목명 (`contents/` 기준) | 형태 |
| :--- | :--- | :--- |
| **시스템·신뢰성** | `Building-Secuire-And-Reliable-System` | PDF 원서 |
| **클라우드 네이티브** | `Cloud-Native` | PDF 원서 |
| **컨테이너 (도서)** | `Docker-Deep-Dive` | PDF 원서 |
| **컨테이너 (공식 문서)** | `Docker - docs.docker.com.md` | Markdown 스냅샷 |
| **컨테이너 (Podman)** | `docs-podman-io-en-stable` | PDF 공식 문서 |
| **쿠버네티스 (도서)** | `The-Kubernetes-book-2023-Edition` | PDF 원서 |
| **쿠버네티스 (공식 문서)** | `Kubernetes - kubernetes.io.md` | Markdown 스냅샷 |
| **관측성·모니터링** | `데브옵스-엔지니어를-위한-실전-관찰-가능성-엔지니어링` | PDF 원서 |
| **모니터링 (Prometheus)** | `프로메테우스-오픈소스-모니터링-시스템` | PDF 원서 |
| **클라우드 패턴 (AWS)** | `배워서-바로-쓰는-aws-14가지-패턴` | PDF 원서 |
| **클라우드 비용 (AWS)** | `aws-비용-최적화` | PDF 원서 |
| **데브옵스 방법론** | `이펙티브-데브옵스-2nd` | PDF 원서 |

---

## 2. 도서 연동 오픈소스 저장소 (`BOOK_OSS_MAP.json`, 9종)

`.opensource/BOOK_OSS_MAP.json`에 매핑된 중앙 오픈소스 저장소 심볼릭 링크 9종입니다.

| 패키지 슬러그 | 고정 버전 (`version`) | 로컬 심볼릭 링크 경로 |
| :--- | :--- | :--- |
| `kubernetes` | `v1.32.0` | `.opensource/kubernetes` |
| `kubernetes-website` | `release-1.32-a6b9d383dfe5` | `.opensource/kubernetes-website` |
| `moby` | `v27.5.0` | `.opensource/moby` |
| `docker-docs` | `main-5d9e0a17ab35` | `.opensource/docker-docs` |
| `containerd` | `v2.0.2` | `.opensource/containerd` |
| `terraform` | `v1.10.3` | `.opensource/terraform` |
| `prometheus` | `v3.1.0` | `.opensource/prometheus` |
| `opentelemetry-specification` | `v1.40.0` | `.opensource/opentelemetry-specification` |
| `graphql-spec` | `October2021` | `.opensource/graphql-spec` |

---

## 3. 실습·보안·린트 검증 도구 심볼릭 링크 (`.opensource/`, 10종)

`.opensource/` 아래 함께 연결된 클라우드·인프라·보안·성능 검증 도구 심볼릭 링크 10종입니다.

- `actionlint` (`v1.7.12`), `checkov` (`3.3.10`), `conftest` (`v0.69.0`), `gitleaks` (`v8.30.1`), `infracost` (`v0.10.47`), `k6` (`v2.2.0`), `shellcheck` (`v0.11.0`), `terraform-docs` (`v0.24.0`), `tflint` (`v0.64.0`), `trivy` (`v0.74.0`)

---

## 4. 상위 계열 저장소 및 규격 출처

- **트랙 모체**: [`coralstay/freeride`](https://github.com/coralstay/freeride)
- **스캐폴딩·전사 툴체인**: [`coralstay/doctree`](https://github.com/coralstay/doctree)
- **프로필 대문**: [`coralstay/coralstay`](https://github.com/coralstay/coralstay)
- **표준 참고**: `POSIX.1-2024`, `clig.dev`, `no-color.org`, `MITRE CWE-22 / CWE-59 / CWE-78`, `PEP 8 / PEP 257`
