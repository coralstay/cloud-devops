---
title: cloud-devops-track-spec
description: cloud-devops 학습 트랙의 1:1 디렉터리 미러링 규격, 카타(Kata) 패키지 계약 및 정준 스크립트 규격
authors: [coralstay, ai-antigravity]
license: AGPL-3.0-only
status: draft
created_date: '2026-12-19'
updated_date: '2026-12-19'
---

# cloud-devops 트랙 및 1:1 미러링 규격

<!-- [왜] 원본 도서, 페이지별 중간 표현(Intermediate Representation), 실습 카타(Kata) 계층이 도서명 단위로 어긋나면 역추적과 자동 스캐폴딩 검증이 깨지므로 단일 미러링 규격을 고정한다. -->
<!-- [동작] .doctree-track.yaml 메타데이터와 doctree scaffold handcrafted 규격에 따른 6대 트랙 디렉터리, 4대 실습 파일, 정준 스크립트 6종 및 .gitignore 격리 경계를 정의한다. -->
<!-- [확인] doctree scaffold handcrafted . --check, source-header lint --strict ., tests/test_architectural_fitness.py 통과로 규격 준수를 확인한다. -->
<!-- [한계] 본 문서는 저장소 구조와 스크립트 계약을 기술하며, 도서 전사 및 카타 콘텐츠 생성 자체는 상위 doctree 툴체인이 수행한다. -->

## 1. 계열 및 트랙 메타데이터

- **트랙 계열**: [`freeride`](https://github.com/coralstay/freeride) 핸드크래프트 학습 트랙 계열(`cloud-devops`)
- **자동화 경계**: 원본 도서 스냅샷 수집, 광학 문자 인식(Optical Character Recognition) 및 시각-언어 모델(Vision-Language Model) 전사, 스캐폴딩 검증은 [`doctree`](https://github.com/coralstay/doctree)가 담당하며, 상위 목표는 [`coralstay`](https://github.com/coralstay/coralstay) 프로필 대문(실험 1, 지식의 코드화)을 따릅니다.
- **트랙 매니페스트 ([`.doctree-track.yaml`](../.doctree-track.yaml))**:
  - `track`: `cloud-devops`
  - `target_lang`: `hcl` (HashiCorp Configuration Language)
  - `content_langs`: `hcl`, `yaml`, `bash`, `python`
  - `docs_in_readme`: `false`

---

## 2. 1:1 디렉터리 미러링 규격

`doctree scaffold handcrafted` 명령은 아래 표준 디렉터리 구조와 1:1 도서 계층 미러링을 검증합니다.

| 디렉터리 | 미러링 규칙 및 산출물 | Git 격리 경계 |
| :--- | :--- | :--- |
| `contents/` | `contents/<도서명>/` 원본 도서 Portable Document Format (PDF) 및 단계별 전사 정본(`page_NNNN.ocr.txt`, `page_NNNN.vlm.txt`, `page_NNNN.md`) | `.gitignore` 격리 대상 |
| `content_data/` | `contents/<도서명>/`를 1:1 미러링한 페이지별 중간 표현(`index.json`, `*-Npage.txt`, `*.txt`), 크롭 이미지(`.png`), Graphviz DOT 벡터 도식(`.svg`) | `.gitignore` 격리 대상 |
| `practice/` | `practice/<도서명>/<장>/<절>/` 계층 아래 읽기 전용 가이드(`README.md`, `PITFALLS.md`, `assets/`, `.skeleton/`)와 학습자 구현(`main.*`, `test.*`) | `README.md`, `assets/`, `.skeleton/` 격리 |
| `scripts/` | 정준 실행 스크립트 6종(`run.sh`, `test.sh`, `reset.sh`, `locate.sh`, `snippets.sh`, `help.sh`) | Git 추적 대상 |
| `tips/` | `[[snippet]]` 및 `@snippet` 마커 기반 레지스트리(`snippets_registry.json`), 대시보드(`snippets.md`), 블로그 초안(`posts/`) | Git 추적 대상 |
| `.opensource/` | 도서별 연동 오픈소스 문서·도구 심볼릭 링크 및 매니페스트(`BOOK_OSS_MAP.json`, `MANIFEST.json`) | `.gitignore` 격리 대상 |
| `.book-sources/` | 도서 원천 메타데이터 작업 디렉터리 | `.gitignore` 격리 대상 |

---

## 3. 정준 실행 스크립트 및 검증 게이트

| 스크립트 | 역할 | 검증 범위 |
| :--- | :--- | :--- |
| `scripts/run.sh` | 카타(`practice/<도서명>/<장>/<절>`) 실행 및 언어별 디스패치 | 경로 탈출(Common Weakness Enumeration CWE-59/CWE-22) 차단 |
| `scripts/test.sh` | 카타 단위 테스트 실행 및 결과 판정 | 중첩 주석, Java 실행기 옵션 방어, 셸 이식성 |
| `scripts/reset.sh` | `.skeleton/` 기반 초기 상태 멱등 복원 | `umask`·임시 파일 누수 차단, 심볼릭 링크 탈출 차단 |
| `scripts/locate.sh` | 키워드·경로 기반 원문 페이지 역추적 | `*.bak` 격리 파일 제외, 인자 검증 |
| `scripts/snippets.sh` | 스니펫 검색·검증·내보내기 | `*.bak` 격리 파일 제외, 옵션 충돌 거부 |
| `scripts/help.sh` | 명령어 치트시트(Cheatsheet) 출력 | `NO_COLOR` 준수, 종료 코드 계약 |

- **아키텍처 피트니스 및 회귀 테스트**: [`tests/test_architectural_fitness.py`](../tests/test_architectural_fitness.py)를 포함한 8개 테스트 모듈이 `arch-fitness.py --strict`, `doctree scaffold handcrafted . --check`, `source-header lint --strict .`, `cli-audit --strict`, `ruff check`, `bash`/`zsh` 구문 및 변이·속성·멱등성 테스트를 검증합니다.
