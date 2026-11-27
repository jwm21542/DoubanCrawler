# DoubanCrawler

### Reads Douban's site-wide review feed: Chinese-language reviews with 有用 (useful) votes, 回应 (reply) counts, author and date-time.

Live-tested on **2026-11-27 (UTC)** from a Korean IP with plain `requests`, no login and no API key. The collected sample in `samples/douban_sample.csv` holds **20 real rows** from that run.

The complete research record for **all 16 platforms** that were probed (including the ones that are blocked and why) is in [`docs/ALL_PLATFORMS_TESTED.md`](docs/ALL_PLATFORMS_TESTED.md).

### What it collects

Chinese-language reception of Korean dramas and films is nearly invisible on English platforms; Douban's review feed is the open door into it, with a real vote metric.

### How it gets the data

**Server-rendered HTML** on the review feed.

```
GET https://movie.douban.com/review/best/?start=<n*20>         (10 reviews per page)
```

* Selector `.review-item`; per item `.name` (author), `.main-meta` (`2026-11-26 13:15:04`), `.subject-img img[alt]` (title reviewed), `h2 a` (review title), `.short-content` (excerpt), `.action-btn.up` (有用 votes), `.reply` (`35回应`).
* `post_detail` is the **excerpt** the feed serves; the full text only appears after the page's JS 展开 (expand).
* **Not reachable without login:** Douban group topics (`/group/topic/<id>/` → `403 没有访问权限`) and subject-scoped review tabs (they redirect to `sec.douban.com` verification). The site-wide review feed used here needs neither.

### Required Libraries

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` — nothing else. No browser, no account, no token.

### Usage

```
python DoubanCrawler.py                                   # defaults, 20-ish rows
python DoubanCrawler.py --limit 50 --out my_run.csv
```

| Flag | Default | Meaning |
|------|---------|---------|
| `--url` | `https://movie.douban.com/review/best/` | review feed URL |
| `--pages` | `1` | pages to read (20 items per `start` step, 10 reviews per page) |
| `--limit` | `25` | max rows |
| `--out` | `DoubanCrawlerResults.csv` | output CSV path |
| `--days N` | off | only items from the last N days (`7` = last week, `30` = last month) |
| `--since YYYY-MM-DD` | off | only items on/after that day (midnight UTC); a full `YYYY-MM-DD HH:MM` works too |
| `--until YYYY-MM-DD` | off | only items on/before that day (through 23:59:59 UTC) |
| `--drop-undated` | off | also drop rows whose date the site did not print (they are kept by default) |

Examples:

```
python DoubanCrawler.py --limit 5 --out quick.csv
```

The CSV is written UTF-8 with a BOM so Excel opens Korean/Chinese text correctly.

### Date filtering

Every row carries `post_created_time` (UTC), so a run can be limited to a window:

```
python DoubanCrawler.py --days 7                    # reviews from the last week
python DoubanCrawler.py --days 30 --pages 3        # the last month
python DoubanCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days` and `--since` cannot be combined (pick one); `--until` works with either. `--limit` counts the rows that survive the filter, so `--days 7 --limit 60` is 60 recent rows, not 60 rows minus the old ones.

**Early stop.** There is none here on purpose: `/review/best/` is a popularity feed, not a time-ordered one — read on 2026-11-28 it listed 11-26, 11-25, 11-27, 11-23, 11-22, 11-26 — so each requested page is fetched and then filtered. The same applies to any `--url` you pass.

**Undated rows.** A row whose date the site never printed is kept, because a missing date is not evidence of an old item; the CLI reports how many such rows it kept, and `--drop-undated` drops them instead.

### Output schema

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

| HTML element | Column |
|--------------|--------|
| `.short-content` | `post_detail` (excerpt) |
| `.name` | `author` |
| `.main-meta` | `post_created_time` (exact, UTC) |
| `.action-btn.up` | `post_like` |
| `.subject-img img[alt]` | `title` |
| `h2 a` (+ `[35回应]`) | `topic` |
| `.review-item#<id>` | `post_id` |

`post_created_time` is **UTC** in `YYYY-MM-DD HH:MM:SS`.

### Notes and limits

* Bodies are excerpts (roughly 150-250 characters) - enough for topic modelling, not for reading a full review.
* The feed is site-wide (`/review/best/`, i.e. most-popular reviews), not filtered to Korean titles; filter on `title`/`topic` after collecting.
* Rows are Chinese-language (`language = Chinese`); text is stored as-is, no translation.

Because the feed is not Korean-specific, pair it with a title filter (e.g. K-drama names) when you want Korean content only.

### Tests

```
python -m tests.test_parsers
```

crawl() is exercised offline against `tests/fixtures/douban_best.html` (one trimmed `.review-item`). No network is needed for the tests.

### Etiquette

The crawler waits 0.8 s between calls to the same host (1.5 s on rate-limited APIs) and backs off on `429/5xx`. Keep that pacing: the sites rate-limit by IP, and a fast loop gets the whole block page instead of data.

---

# 더우반 크롤러 — 더우반(movie.douban.com) 리뷰 크롤러

### 더우반 전체 리뷰 피드에서 중국어 리뷰를 수집합니다. '유용(有用)' 투표수, 댓글(回应) 수, 작성자, 날짜·시각이 포함됩니다.

**2026-11-27(UTC)** 한국 IP에서 일반 `requests`로, 로그인·API 키 없이 실제 테스트했습니다. `samples/douban_sample.csv`에는 그 실행에서 나온 **실제 20행**의 결과가 들어 있습니다.

### 무엇을 수집하나

한국 드라마·영화에 대한 중국어권 반응은 영어권 플랫폼에서는 거의 보이지 않습니다. 더우반 리뷰 피드는 그 반응을 볼 수 있는 열린 통로이고, 실제 투표 지표(有用)가 있습니다.

### 동작 방식

**서버 렌더링 HTML**(리뷰 피드)입니다.

```
GET https://movie.douban.com/review/best/?start=<n*20>         (페이지당 10개)
```

* `.review-item` 블록: `.name`(작성자), `.main-meta`(날짜·시각), `.subject-img img[alt]`(작품명),
  `h2 a`(리뷰 제목), `.short-content`(발췌), `.action-btn.up`(유용 투표), `.reply`(`35回应`)
* `post_detail`은 **발췌문**입니다. 전문은 페이지의 '展开' 클릭 후에만 로드됩니다
* **로그인 없이는 불가:** 그룹 토픽(`/group/topic/<id>/` → `403 没有访问权限`), 작품별 리뷰 탭
  (`sec.douban.com` 인증으로 리다이렉트). 여기서 쓰는 전체 리뷰 피드는 둘 다 필요 없습니다.

### 설치

```
python -m pip install -r requirements.txt
```

`requests`, `beautifulsoup4`, `lxml` 세 개면 됩니다. 브라우저도, 계정도, 토큰도 필요 없습니다.

### 사용법

```
python DoubanCrawler.py                          # 기본값 실행
python DoubanCrawler.py --limit 50 --out my_run.csv
```

| 옵션 | 기본값 | 설명 |
|------|--------|------|
| `--url` | `https://movie.douban.com/review/best/` | 리뷰 피드 URL |
| `--pages` | `1` | 읽을 페이지 수 |
| `--limit` | `25` | 최대 행 수 |
| `--out` | `DoubanCrawlerResults.csv` | 출력 CSV 경로 |
| `--days N` | 꺼짐 | 최근 N일만 (`7` = 지난 한 주, `30` = 지난 한 달) |
| `--since YYYY-MM-DD` | 꺼짐 | 이 날짜 이후(자정 UTC 기준)만; `YYYY-MM-DD HH:MM` 형식도 가능 |
| `--until YYYY-MM-DD` | 꺼짐 | 이 날짜 이전(23:59:59 UTC까지)만 |
| `--drop-undated` | 꺼짐 | 사이트가 날짜를 표시하지 않은 행도 버림(기본은 유지) |

CSV는 UTF-8(BOM)으로 저장되어 엑셀에서 한글·중국어가 깨지지 않습니다.

### 날짜 필터

모든 행에 `post_created_time`(UTC)이 있으므로 실행 범위를 기간으로 좁힐 수 있습니다.

```
python DoubanCrawler.py --days 7                    # reviews from the last week
python DoubanCrawler.py --days 30 --pages 3        # the last month
python DoubanCrawler.py --since 2026-11-01 --until 2026-11-15
```

`--days`와 `--since`는 함께 쓸 수 없고(하나만), `--until`은 둘 중 어느 것과도 함께 쓸 수 있습니다. `--limit`은 필터를 통과한 행을 기준으로 셉니다. 즉 `--days 7 --limit 60`은 "최근 7일 안의 60행"입니다.

**조기 종료.** 여기서는 의도적으로 조기 종료가 없습니다. `/review/best/`는 시간순이 아니라 인기 피드입니다(2026-11-28 확인: 11-26, 11-25, 11-27, 11-23, 11-22, 11-26). 그래서 요청한 페이지만큼 읽은 뒤 필터하며, `--url`로 다른 피드를 줘도 같습니다.

**날짜 없는 행.** 사이트가 날짜를 표시하지 않은 행은 기본적으로 유지합니다. 날짜가 없다는 것은 오래된 항목이라는 증거가 아니기 때문입니다. CLI가 그런 행이 몇 개인지 알려 주고, `--drop-undated`를 주면 함께 버립니다.

### 출력 컬럼

`post_detail, platform, post_like, post_created_time, post_source, genre, author, title, topic, language, post_id`

`post_created_time`은 **UTC** 기준 `YYYY-MM-DD HH:MM:SS` 형식입니다.

### 주의사항

* 본문이 발췌(약 150~250자)라 전문 독해보다는 주제 분석용입니다.
* 피드가 한국 작품 전용이 아니므로 수집 후 `title`/`topic`으로 걸러야 합니다.
* 중국어 원문을 그대로 저장합니다(번역 없음).

### 테스트

```
python -m tests.test_parsers
```

네트워크 없이 수집해 둔 fixture로 파서를 검증합니다.

### 수집 예절

같은 호스트에 0.8초 간격(속도 제한이 있는 API는 1.5초)을 두고, `429/5xx`에서는 백오프합니다.
사이트는 IP 기준으로 요청을 제한하므로 이 속도를 유지해 주세요. 빠르게 반복하면 데이터 대신 차단
페이지가 돌아옵니다.
