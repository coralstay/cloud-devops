# cloud-devops

- **소개**: 클라우드 인프라·컨테이너·Continuous Integration / Continuous Delivery (지속적 통합 및 배포)·Infrastructure as Code (코드형 인프라)·관측성 분야의 보유 원서와 공식 표준을 실행 가능한 수련 과제(Kata)와 자동 검증 테스트로 전환해 축적하는 [`freeride`](https://github.com/coralstay/freeride) 핸드크래프트 학습 트랙 저장소입니다.
- **실측 · 특징**: 대상 언어 `hcl` (`content_langs`: `hcl`, `yaml`, `bash`, `python`), 원문 소스 `12건`(`.opensource/BOOK_OSS_MAP.json` 연동 오픈소스 `9종` · 도구 심볼릭 링크 포함 `19종`), 정준 실행 스크립트 `6종`, 단위·피트니스 테스트 스위트 `8개 모듈`을 유지하며 `practice/` 카타 생성 전 단계입니다.
- **트랙 · 실습 실행**: [실습 진행 안내 (`PRACTICE_GUIDE.md`)](PRACTICE_GUIDE.md) · [`scripts/help.sh`](scripts/help.sh) · [`scripts/run.sh`](scripts/run.sh) · [`scripts/test.sh`](scripts/test.sh) · [`scripts/reset.sh`](scripts/reset.sh)
- **규격 · 문서 지도**: [트랙 · 미러링 규격 (`docs/track-spec.md`)](docs/track-spec.md) · [프로젝트 구조 (`PROJECT_STRUCTURE.md`)](PROJECT_STRUCTURE.md) · [전체 문서 색인 (`docs/README.md`)](docs/README.md)
- **검증 · 출처**: [기계 실측 검증 리포트 (`docs/docsync/VERIFICATION.md`)](docs/docsync/VERIFICATION.md) · [참고 자료 및 오픈소스 매핑 (`docs/references.md`)](docs/references.md)

> **계열 구분**: 이 저장소는 [`freeride`](https://github.com/coralstay/freeride) 수련 트랙 계열에 속하며, 원본 도서 스냅샷·전사·스캐폴딩·검증 자동화는 [`doctree`](https://github.com/coralstay/doctree) 툴체인 계열이 담당합니다. 거시 목표는 [`coralstay` 프로필 대문(실험 1 · 지식의 코드화)](https://github.com/coralstay/coralstay)을 따릅니다.

---

## 1. 핵심 구조

```mermaid
flowchart LR
    Contents["contents/<br/>원서 PDF · 공식 문서 12건"] --> ContentData["content_data/<br/>1:1 페이지 중간 표현"]
    ContentData --> Practice["practice/<br/>카타 · .skeleton/ · 테스트"]
    OSS[".opensource/<br/>도서 연동 9종 · 도구 10종"] -.-> Practice
    Scripts["scripts/ 6종 + tests/ 8개 모듈"] --> Practice
```

| 구성 요소 | 역할 및 1:1 미러링 규격 | 관리 주체 |
| :--- | :--- | :--- |
| **`contents/`** | 원본 도서 Portable Document Format (PDF) 및 단계별 전사 정본(`page_NNNN.ocr.txt`, `page_NNNN.vlm.txt`, `page_NNNN.md`) 보관 (`.gitignore` 격리) | `doctree` 툴체인 |
| **`content_data/`** | `contents/<도서명>/`를 1:1 미러링한 페이지별 중간 표현(`index.json`, `*-Npage.txt`, `*.txt`, `assets/*.{png,svg}`) | `doctree` 툴체인 |
| **`practice/`** | `practice/<도서명>/<장>/<절>/` 계층의 4대 표준 파일(`README.md`, `PITFALLS.md`, `main.*`, `test.*`) 및 `.skeleton/` 수련 과제 | 학습자 · `doctree` |
| **`scripts/`** | 실습 실행(`run.sh`)·단위 테스트(`test.sh`)·초기화(`reset.sh`)·역추적(`locate.sh`)·스니펫(`snippets.sh`)·도움말(`help.sh`) 정준 스크립트 6종 | `doctree` 정본 동기화 |
| **`tips/`** | `[[snippet]]`·`@snippet` 마커 기반 레지스트리(`snippets_registry.json`), 대시보드(`snippets.md`), 블로그 원고(`posts/`) | 트랙 저장소 |
| **`.opensource/`** | 도서 연동 오픈소스 9종(`BOOK_OSS_MAP.json`, `MANIFEST.json`) 및 클라우드·보안 검증 도구 10종 심볼릭 링크 | `.gitignore` 격리 |

---

## 2. 저장소 구조

```text
cloud-devops/
├── .docsync.json                  # docsync v2 선언적 매니페스트 (project_type: learning_track)
├── .doctree-track.yaml            # 트랙 메타데이터 (track: cloud-devops, target_lang: hcl)
├── .opensource/                   # BOOK_OSS_MAP.json, MANIFEST.json, 오픈소스·도구 심볼릭 링크 19종
├── contents/                      # 보유 원서 및 공식 문서 원천 소스 12건 (.gitignore 격리)
├── content_data/                  # contents/ 1:1 미러링 중간 표현 디렉터리 (.gitignore 격리)
├── practice/                      # <도서명>/<장>/<절> 실습 카타 및 .skeleton/ 대상 디렉터리
├── scripts/                       # run.sh · test.sh · reset.sh · locate.sh · snippets.sh · help.sh
├── tests/                         # 정준 스크립트·보안·멱등성·변이·아키텍처 피트니스 테스트 (8개 모듈)
├── tips/                          # 스니펫 레지스트리 및 퍼블리시 포스트 대상 디렉터리
├── docs/                          # track-spec.md, references.md, README.md, docsync/
├── PRACTICE_GUIDE.md              # 수련(Kata) 실습 명령어 6단계 안내
└── PROJECT_STRUCTURE.md           # handcrafted 스캐폴드 표준 디렉터리 규격 요약
```

---

## 3. 빠른 시작

```bash
./scripts/help.sh                                # 실습 실행·테스트·초기화 명령어 치트시트 출력
./scripts/run.sh practice/<도서명>/<장>/<절>      # 카타 실습 코드 실행
./scripts/test.sh practice/<도서명>/<장>/<절>     # 카타 단위 테스트 검증
./scripts/reset.sh practice/<도서명>/<장>/<절>    # .skeleton/ 기준 초기 상태 복원
./scripts/locate.sh <키워드_또는_경로>            # 원문 페이지 역추적
./scripts/snippets.sh                            # 핵심 스니펫 조회 및 검증
python3 -B -m unittest tests.test_architectural_fitness  # 아키텍처 피트니스·스캐폴드·린트 게이트 실행
~/githubs/bin/docsync check . --strict           # 문서 매트릭스·README 포맷·사실 원장 검증
```

---

## 4. 문서 지도

| 문서 | 경로 | 내용 |
| :--- | :--- | :--- |
| **트랙 · 미러링 규격** | [`docs/track-spec.md`](docs/track-spec.md) | 1:1 디렉터리 미러링 규격, `.doctree-track.yaml` 메타데이터, 정준 스크립트 6종 계약 |
| **실습 진행 안내** | [`PRACTICE_GUIDE.md`](PRACTICE_GUIDE.md) | 카타 실행·테스트·복원·원문 역추적·스니펫 조회 기본 명령 |
| **프로젝트 구조 규격** | [`PROJECT_STRUCTURE.md`](PROJECT_STRUCTURE.md) | `doctree scaffold handcrafted` 6대 디렉터리 규격 |
| **전체 문서 색인** | [`docs/README.md`](docs/README.md) | 트랙 내 작성 문서 전체 목록 및 검증 명령 |
| **참고 자료 및 오픈소스** | [`docs/references.md`](docs/references.md) | 원천 소스 12건, 연동 오픈소스 9종, 검증 도구 10종 버전 목록 |
| **기계 실측 검증 리포트** | [`docs/docsync/VERIFICATION.md`](docs/docsync/VERIFICATION.md) | `docsync v2` 사실 원장 및 문서일치 판정 요약 |
| **라이선스** | [`LICENSE`](LICENSE) | `AGPL-3.0-only` 전문 |

---

## 5. 적용 경계 및 라이선스

- **적용 경계**: 이 저장소는 `cloud-devops` 트랙의 스캐폴드 구조, 정준 실행 스크립트 6종, 피트니스·회귀 테스트 스위트, 도서-오픈소스 매핑 메타데이터를 관리합니다. `contents/` 원문·`content_data/` 중간 표현·`.opensource/` 심볼릭 링크는 `.gitignore`로 격리되며, 현재 `content_data/`·`practice/`·`tips/` 하위 카타 산출물은 아직 생성되지 않았습니다.
- **라이선스**: `AGPL-3.0-only`([LICENSE](LICENSE)).
