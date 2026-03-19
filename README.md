# cherrypicklabs/.github

`CherryPickLabs 조직 공용 GitHub 이슈/PR 템플릿 저장소`

이 저장소는 `cherrypicklabs` 조직에서 공통으로 사용하는 GitHub 이슈 템플릿과 PR 템플릿, 그리고 관련 작업 문서를 관리한다.

## 빠른 시작

이 저장소는 애플리케이션 소스 코드가 아니라 조직 공용 협업 템플릿을 관리하는 용도다.

### 요구 사항

- `git`
- GitHub 저장소 읽기 또는 쓰기 권한
- Markdown/YAML 편집이 가능한 에디터

### 설치

```bash
git clone https://github.com/cherrypicklabs/.github.git
```

### 개발 서버 실행

```bash
# 해당 없음: 이 저장소는 실행형 애플리케이션이 아니다.
```

### 테스트

```bash
git diff --check
```

### 빌드

```bash
# 해당 없음: 빌드 산출물이 없다.
```

## 저장소 역할

이 저장소는 아래 범위를 담당한다.

- 조직 기본 이슈 템플릿 관리
- 조직 기본 PR 템플릿 관리
- 템플릿 변경 시 따라야 하는 문서와 작업 규칙 관리

담당하지 않는 범위도 함께 적는다.

- 각 제품 저장소의 개별 개발 규칙과 런타임 설정
- 애플리케이션 코드, 테스트 코드, 배포 파이프라인 구현

## 디렉토리 구조

예시:

```text
.
├── .github
│   ├── ISSUE_TEMPLATE
│   │   ├── bug.yml
│   │   └── feature.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── AGENTS.md
├── PROJECT.md
└── README.md
```

프로젝트 구조 설명:

- `.github/ISSUE_TEMPLATE`: 조직 공용 이슈 템플릿
- `.github/PULL_REQUEST_TEMPLATE.md`: 조직 공용 PR 본문 템플릿
- `AGENTS.md`: 템플릿 저장소 작업 규칙과 협업 원칙
- `PROJECT.md`: 이 저장소가 해결하려는 운영 문제와 의사결정 기준

## 작업 문서

- `AGENTS.md`: 작업 규칙과 협업 원칙
- `PROJECT.md`: 제품/프로젝트 맥락

## 협업 규칙

- 모든 변경은 PR 기준으로 반영한다.
- 템플릿 변경 시 영향을 받는 저장소와 작성 흐름을 먼저 검토한다.
- 문서와 템플릿이 함께 바뀌는 경우 설명과 실제 양식이 어긋나지 않도록 유지한다.

## 환경 변수

필요한 환경 변수는 없다.

```bash
# no required environment variables
```

## 배포 또는 운영 메모

- 이 저장소의 템플릿은 저장소별 개별 설정이 없을 때 조직 기본값으로 사용될 수 있다.
- 머지 전에는 GitHub에서 실제 폼과 PR 본문으로 읽혔을 때 정보 수집 흐름이 자연스러운지 확인한다.

## 시작 후 체크리스트

템플릿 변경 시 아래를 확인한다.

- 변경 목적이 한 문장으로 설명되는가
- 추가한 입력 항목이 실제 분류나 리뷰에 도움이 되는가
- 기존 작성 흐름을 과도하게 복잡하게 만들지 않는가
- `README.md`, `PROJECT.md`, `AGENTS.md`와 설명이 충돌하지 않는가
