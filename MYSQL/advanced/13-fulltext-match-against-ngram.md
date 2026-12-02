# MATCH AGAINST 검색 모드와 ngram 파서

[12. Full-Text Search 내부 구현](12-fulltext-search.md)이 역색인·캐시·보조 테이블을 소스코드 레벨에서 다뤘다면, 이 문서는 **쓰는 쪽**에서 알아야 할 것을 정리한다. `MATCH ... AGAINST`의 규칙, 세 가지 검색 모드와 Boolean 연산자, 한국어 검색의 핵심인 ngram 파서, 그리고 InnoDB에서 자주 밟는 함정이다. (MySQL 8.0 InnoDB 기준)

## 목차
- [1. 기본 구조와 규칙](#1-기본-구조와-규칙)
- [2. 검색 모드](#2-검색-모드)
- [3. ngram 파서 — 한국어 검색](#3-ngram-파서--한국어-검색)
- [4. InnoDB 운영 함정](#4-innodb-운영-함정)
- [5. 언제 검색 엔진으로 넘어가나](#5-언제-검색-엔진으로-넘어가나)
- [6. 정리](#6-정리)

---

## 1. 기본 구조와 규칙

```sql
CREATE TABLE post (
  id    BIGINT PRIMARY KEY,
  title VARCHAR(200),
  body  TEXT,
  FULLTEXT INDEX ft_title_body (title, body)              -- 기본 파서: 공백·구두점으로 분리
  -- FULLTEXT INDEX ft_ng (title, body) WITH PARSER ngram -- 한국어라면 이쪽
);

SELECT id, MATCH(title, body) AGAINST('검색어') AS score
FROM post
WHERE MATCH(title, body) AGAINST('검색어')
ORDER BY score DESC;
```

- **`MATCH()`의 컬럼 목록은 FULLTEXT 인덱스의 컬럼 목록과 정확히 같아야 한다.** 인덱스가 `(title, body)`인데 `MATCH(title)`만 쓰면 `ERROR 1191: Can't find FULLTEXT index matching the column list`. 제목만 따로 검색하거나 제목에 가중치를 주려면 `FULLTEXT(title)` 인덱스를 따로 만든다.
- `SELECT`와 `WHERE`에 **같은 MATCH 식**을 쓰면 옵티마이저가 한 번만 계산한다.
- Natural 모드에서 WHERE에 MATCH가 있으면 관련도 순으로 나오지만, 순서를 보장하려면 `ORDER BY score DESC`를 명시한다.

---

## 2. 검색 모드

| 모드 | 문법 | 성격 |
|---|---|---|
| **Natural Language** (기본) | `AGAINST('q')` = `AGAINST('q' IN NATURAL LANGUAGE MODE)` | 단어 중 하나라도 있으면 매칭(OR), 관련도 점수로 순위 |
| **Boolean** | `AGAINST('q' IN BOOLEAN MODE)` | 연산자로 필수·제외·접두사·구문을 직접 제어 |
| **Query Expansion** | `AGAINST('q' WITH QUERY EXPANSION)` | 2단계 검색: 1차 상위 문서의 단어를 검색어에 더해 재검색 |

### 2.1 Natural Language Mode

- **점수 계산 (InnoDB)**
  ```
  IDF   = log10(전체 문서 수 / 그 단어를 가진 문서 수)
  score = TF × IDF × IDF
  ```
  드문 단어일수록 점수가 크게 오른다.
- **50% 규칙은 MyISAM 전용이다.** "전체 행의 50% 이상에 등장하는 단어는 무시"하는 규칙은 InnoDB에 없다. 데이터가 적은 테스트 DB에서 "왜 0건이지?"가 나오면 대개 MyISAM 문서를 보고 있는 것이다.
- 불용어와 최소 토큰 길이 미만의 단어는 **애초에 인덱스에 없다** → 검색해도 안 걸린다.

### 2.2 Boolean Mode 연산자

| 연산자 | 의미 | 예 |
|---|---|---|
| `+` | 반드시 포함 | `+kotlin +spring` |
| `-` | 포함하면 제외 | `+kotlin -java` |
| (없음) | 선택 — 있으면 점수 가산 | `kotlin coroutine` |
| `*` | 접두사 일치 (뒤에만) | `코루틴*` |
| `"..."` | 구문(순서·인접) 일치 | `"structured concurrency"` |
| `>` `<` | 해당 단어의 점수 기여 증가/감소 | `+kotlin >flow <channel` |
| `~` | 점수에 음수 기여 (제외는 아님) | `+kotlin ~deprecated` |
| `( )` | 묶기 | `+kotlin +(flow channel)` |
| `@N` | 근접 검색 — N 단어 이내 (InnoDB 전용) | `"kotlin flow" @5` |

- **`-java`처럼 제외 연산자만 있으면 0건**이다. 제외는 매칭된 집합에서 빼는 연산이라 매칭 대상이 먼저 있어야 한다.
- 50% 규칙 없음, 자동 정렬 없음. InnoDB는 점수를 계산하므로 `ORDER BY score DESC`는 쓸 수 있다.
- **사용자 입력을 그대로 넣으면** `+ - * " @ ( ) > < ~`가 연산자로 해석된다 → 애플리케이션에서 제거하거나 이스케이프한다.

```kotlin
// 사용자 입력 → Boolean 검색어: 연산자 문자를 지우고 단어마다 + 를 붙인다
fun toBooleanQuery(input: String): String =
    input.replace(Regex("""[+\-*"@()<>~]"""), " ")
        .split(Regex("\\s+"))
        .filter { it.isNotBlank() }
        .joinToString(" ") { "+$it" }

// "코틀린 -자바 \"flow\"" → "+코틀린 +자바 +flow"
```

### 2.3 Query Expansion

- "DB"를 검색하면 1차 상위 문서에 자주 나오는 "MySQL", "인덱스" 같은 단어를 붙여 다시 찾는다 (blind relevance feedback).
- 짧은 검색어의 재현율은 오르지만 **노이즈가 많다.** 실무에서 거의 쓰지 않는다.

---

## 3. ngram 파서 — 한국어 검색

### 3.1 기본 파서가 한국어에서 깨지는 이유

| 문제 | 예 |
|---|---|
| **조사가 붙어 한 토큰이 된다** | `서울에서` 가 한 토큰 → `서울` 로 검색하면 안 걸림 |
| **최소 길이 미만은 인덱싱 안 됨** | `innodb_ft_min_token_size` 기본 3 → `서울`, `코틀` 같은 2글자 단어가 인덱스에 없음 |

### 3.2 ngram 토큰화

ngram 파서(5.7.6+ 내장)는 글자를 **N개씩 겹쳐 자른다.** N은 `ngram_token_size`(기본 2).

```
"데이터베이스" (ngram_token_size=2)
→ 데이 / 이터 / 터베 / 베이 / 이스
```

### 3.3 검색어 변환 — 모드에 따라 결과가 갈린다

| 모드 | `데이터베이스` 검색어의 변환 | 결과 |
|---|---|---|
| Natural | `데이 OR 이터 OR 터베 OR 베이 OR 이스` | **거짓 양성이 많음** ("이스라엘", "베이킹"도 걸림) |
| Boolean | `"데이 이터 터베 베이 이스"` 구문 검색 | 연속으로 붙어 있어야 매칭 → 정확 |
| Boolean + `*`, 접두사 < N (`데*`) | `데`로 시작하는 토큰 전부 | 1글자 검색은 이렇게 |
| Boolean + `*`, 접두사 ≥ N (`데이터*`) | `*` 무시하고 구문 검색 | |

구문 검색 `"abc def"` 는 `"ab bc de ef"` 로 바뀐다. `abc def`와 `ab bc de ef`는 걸리지만 공백 없는 `abcdef`는 걸리지 않는다.

→ **한국어 ngram은 Boolean 모드가 사실상 정답이다.**

```sql
SELECT id, title
FROM post
WHERE MATCH(title, body) AGAINST('+데이터베이스 +인덱스' IN BOOLEAN MODE);
```

### 3.4 설정과 함정

| 항목 | 내용 |
|---|---|
| `ngram_token_size` (1~10) | **시작 시에만 설정 가능**(읽기 전용). 바꾸면 인덱스 재생성. 1은 인덱스가 커지고 부정확, 3은 2글자 단어를 못 찾음 → 한국어는 **2** |
| `innodb_ft_min/max_token_size` | ngram에서는 **무시**된다 |
| 불용어 | 기본 파서는 불용어와 **같은** 토큰을 빼지만, ngram은 불용어를 **포함한** 토큰을 뺀다. 기본 목록은 영어 36개라 한·영 혼합 텍스트에서 예상 밖 토큰이 빠질 수 있다 |
| 공백 | 공백이 섞인 토큰은 버린다 (`"ab cd"` → `ab`, `cd`만, `b c`는 없음) |
| 형태소 | 형태소 분석이 아니다 — `달리다`로 `달렸다`를 못 찾는다. 내장 형태소 파서는 일본어용 MeCab뿐 |

한국어 서비스라면 불용어를 끄거나 직접 지정한다. **바꾼 뒤엔 인덱스를 다시 만들어야 반영된다.**

```sql
-- 불용어 끄기: 인덱스를 "만드는 시점"의 값이 적용된다
SET innodb_ft_enable_stopword = OFF;
ALTER TABLE post DROP INDEX ft_ng;
ALTER TABLE post ADD FULLTEXT INDEX ft_ng (title, body) WITH PARSER ngram;
```

### 3.5 토큰이 실제로 어떻게 잘렸는지 보기

```sql
SET GLOBAL innodb_ft_aux_table = 'mydb/post';

-- 아직 캐시에 있는 토큰 (방금 INSERT한 것)
SELECT word, doc_id, position
FROM information_schema.INNODB_FT_INDEX_CACHE
ORDER BY doc_id, position;

-- OPTIMIZE 이후 디스크 보조 테이블로 내려간 토큰
SELECT word, doc_count
FROM information_schema.INNODB_FT_INDEX_TABLE
ORDER BY doc_count DESC LIMIT 20;
```

---

## 4. InnoDB 운영 함정

1. **커밋해야 검색된다.** 같은 트랜잭션에서 INSERT한 행도 커밋 전엔 MATCH에 안 걸린다 → `@Transactional` 테스트에서 저장 직후 검색이 실패하는 단골 원인.
2. **다른 조건과 잘 안 섞인다.** `WHERE MATCH(...) AND user_id = ?` 면 옵티마이저가 FULLTEXT 인덱스를 먼저 쓰고, 전문 검색 결과 전체를 만든 뒤 `user_id`로 거른다. 흔한 단어 + 좁은 필터 조합이 느리다.
3. **첫 FULLTEXT 인덱스 추가 시 테이블 재빌드.** 숨은 `FTS_DOC_ID` 컬럼이 생기기 때문이다. 큰 테이블이라면 미리 정의해 둔다.
   ```sql
   ALTER TABLE post
     ADD COLUMN FTS_DOC_ID BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
     ADD UNIQUE INDEX FTS_DOC_ID_INDEX (FTS_DOC_ID);
   ```
4. **삭제는 바로 지워지지 않는다.** 삭제 표시만 쌓이고 인덱스는 커진다 → 주기적으로 정리.
   ```sql
   SET GLOBAL innodb_optimize_fulltext_only = ON;
   OPTIMIZE TABLE post;
   SET GLOBAL innodb_optimize_fulltext_only = OFF;
   ```
5. **불용어·토큰 길이 설정 변경은 기존 인덱스에 반영되지 않는다.** DROP/ADD 또는 `ALTER TABLE ... ENGINE=InnoDB`로 재생성.
6. **파티션 테이블에는 FULLTEXT 인덱스를 만들 수 없다.**

---

## 5. 언제 검색 엔진으로 넘어가나

| MySQL FULLTEXT로 충분 | OpenSearch/Elasticsearch가 필요 |
|---|---|
| 수십만~수백만 행, 단순 키워드 검색 | 형태소 분석(nori), 동의어, 오타 교정 |
| 동기화 파이프라인을 두기 싫음 | 필터·정렬·집계가 섞인 복합 검색 |
| 부분 문자열 수준 정확도면 됨 | 가중치·하이라이트·자동완성 같은 검색 품질 튜닝 |

검색 엔진 쪽 분석기는 [Elasticsearch Analysis](../../elk/main/05-elasticsearch-analysis.md) 참고.

---

## 6. 정리

- `MATCH` 컬럼 목록 = FULLTEXT 인덱스 컬럼 목록. 다르면 에러.
- Natural = OR + 관련도 순위, Boolean = 연산자로 정밀 제어, Query Expansion = 노이즈 많은 재현율 확장.
- 50% 규칙은 MyISAM 전용, InnoDB 점수는 `TF × IDF²`.
- 한국어 실무 기본값: **ngram(token 2) + Boolean 모드 + 불용어 끄기.** Natural 모드 + ngram은 거짓 양성이 많다.
- 커밋 전엔 검색 안 됨, 다른 조건과 결합 시 성능 주의, 삭제분은 `OPTIMIZE TABLE`로 정리.

## 참고 자료

- [MySQL 8.0 Reference — Full-Text Search Functions](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search.html)
- [MySQL 8.0 Reference — ngram Full-Text Parser](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search-ngram.html)
- [MySQL 8.0 Reference — Boolean Full-Text Searches](https://dev.mysql.com/doc/refman/8.0/en/fulltext-boolean.html)
- [MySQL 8.0 Reference — Fine-Tuning Full-Text Search](https://dev.mysql.com/doc/refman/8.0/en/fulltext-fine-tuning.html)

---
*마지막 업데이트: 2026년 12월*
