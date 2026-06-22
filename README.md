# 주식 뉴스 Summary 플러그인

매일 아침 주식 뉴스를 자동 검색·요약하여 팀 공유용 레포트를 생성하는 Claude Code 플러그인.

## 기능

### 슬래시 커맨드

| 커맨드 | 설명 | 입력 |
|--------|------|------|
| `/summary:summary` | 웹에서 뉴스를 자율 검색하여 해외 2건 + 국내 3건 요약 | 없음 (자동 검색) |
| `/summary:stock-news-summary` | 직접 제공한 URL 기사를 요약 | 뉴스 URL 1개 이상 |

### 서브에이전트

| 에이전트 | 역할 |
|----------|------|
| `news-researcher` (도큐) | 뉴스 검색·원문 수집·핵심 사실 추출 |
| `news-summarizer` (써니) | 500자 요약 작성·리뷰·레포트 저장 |

### 출력 결과

`reports/news_{YYYYMMDD}_{HHMM}.md` 파일로 저장됨.

```
reports/
└── news_20260622_0900.md
```

---

## 플러그인 설치

### 마켓플레이스에서 설치 (공유된 `marketplace.json` 경로 이용)

```bash
claude plugin add --marketplace /path/to/summary/.claude-plugin/marketplace.json
claude plugin install summary
```

### 로컬 디렉토리에서 직접 설치

```bash
claude plugin install /path/to/summary
```

### Git 저장소에서 설치

```bash
claude plugin install github:your-org/summary
```

---

## 플러그인 조회

설치된 플러그인 목록 확인:

```bash
claude plugin list
```

특정 플러그인 상세 정보 확인:

```bash
claude plugin info summary
```

---

## 플러그인 업그레이드

마켓플레이스에서 최신 버전으로 업그레이드:

```bash
claude plugin upgrade summary
```

모든 플러그인 일괄 업그레이드:

```bash
claude plugin upgrade --all
```

---

## 플러그인 삭제

```bash
claude plugin uninstall summary
```

---

## 사용 예시

### 자율 검색 요약 (`/summary:summary`)

```
/summary:summary
```

Claude Code가 Reuters, Bloomberg, 네이버, 한국경제 등에서 최신 뉴스를 자동 검색하여
해외 2건 + 국내 3건을 요약한 레포트를 `reports/` 에 저장합니다.

### URL 기반 요약 (`/summary:stock-news-summary`)

```
/summary:stock-news-summary https://n.news.naver.com/article/123 https://reuters.com/article/abc
```

제공한 URL의 원문을 직접 읽어 요약 레포트를 생성합니다.

---

## 레포트 형식

```markdown
# 📈 오늘의 주식 뉴스 요약
> 2026년 06월 22일 09:00 | Summary 팀

---

## 🌐 해외 뉴스

### 1. 연준, 9월 금리 인하 시사 (Reuters · 2026.6.22)
...

## 🇰🇷 국내 뉴스

### 3. 삼성전자 2분기 영업이익 서프라이즈 (한국경제 · 2026.6.22)
...

*본 요약은 뉴스 원문 기반으로 작성되었으며, 투자 권유가 아닙니다.*
```

---

## 플러그인 구조

```
summary/
├── .claude-plugin/
│   ├── plugin.json          # 플러그인 메타데이터
│   └── marketplace.json     # 마켓플레이스 카탈로그
├── commands/
│   ├── summary.md           # /summary:summary 커맨드
│   └── stock-news-summary.md # /summary:stock-news-summary 커맨드
├── agents/
│   ├── news-researcher.md   # 뉴스 검색·수집 에이전트
│   └── news-summarizer.md   # 요약·저장 에이전트
├── skills/
│   ├── summary/
│   │   └── SKILL.md         # 자율 검색 요약 스킬
│   └── stock-news-summary/
│       └── SKILL.md         # URL 기반 요약 스킬
└── README.md
```
