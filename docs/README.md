---
title: cloud-devops-docs-index
description: cloud-devops 학습 트랙 저장소의 전체 문서 색인 및 역할별 안내
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-19'
updated_date: '2026-12-19'
---

# cloud-devops 문서 색인

<!-- [왜] 트랙 대문, 실습 가이드, 아키텍처 규격, 참고 자료, 검증 리포트가 루트와 docs/에 나뉘어 있어 전체 문서 지도를 단일 색인으로 제공한다. -->
<!-- [동작] cloud-devops 내 모든 작성 문서의 상대 경로, docsync v2 역할, 핵심 내용을 표로 연결한다. -->
<!-- [확인] docsync check --strict . 실행 시 모든 문서 경로 실존 여부와 상대 링크 무결성이 검증된다. -->
<!-- [한계] practice/ 하위에 생성될 개별 도서별 실습 카타(Kata) 문서는 본 색인의 정적 표에 포함되지 않는다. -->

## 1. 문서 목록

| 문서 | 경로 | `docsync` 역할 | 설명 |
| :--- | :--- | :--- | :--- |
| **저장소 대문** | [`README.md`](../README.md) | `entrypoint` | 5단 요약 카드, 핵심 구조, 디렉터리 트리, 빠른 시작 명령 |
| **트랙 · 미러링 규격** | [`docs/track-spec.md`](track-spec.md) | `mirror_spec` | `.doctree-track.yaml` 규격, 1:1 디렉터리 미러링, 정준 스크립트 6종 계약 |
| **실습 진행 안내** | [`PRACTICE_GUIDE.md`](../PRACTICE_GUIDE.md) | `doctree` 스캐폴드 정본 | 카타 실행, 테스트, 초기화, 원문 역추적, 스니펫 조회 절차 |
| **프로젝트 구조 규격** | [`PROJECT_STRUCTURE.md`](../PROJECT_STRUCTURE.md) | `doctree` 스캐폴드 정본 | `doctree scaffold handcrafted` 6대 디렉터리 요약 |
| **참고 자료 및 오픈소스** | [`docs/references.md`](references.md) | `references` | 보유 원문 소스 12건, 연동 오픈소스 패키지 및 CLI 도구 버전 매핑 |
| **기계 실측 검증 리포트** | [`docs/docsync/VERIFICATION.md`](docsync/VERIFICATION.md) | `verification` | `docsync v2` 사실 원장 및 문서일치 검증 요약 |
| **라이선스** | [`LICENSE`](../LICENSE) | `license` | GNU Affero General Public License v3.0 (`AGPL-3.0-only`) 전문 |

## 2. 문서 검증 명령

```bash
~/githubs/bin/docsync check . --strict
~/githubs/bin/source-header lint --strict .
```
