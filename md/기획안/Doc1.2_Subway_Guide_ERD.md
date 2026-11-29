# Doc 1.2 Subway Guide ERD

> 노션 원문: <https://app.notion.com/p/422ac708f275802a9263d5a9ce38f42a> · 변환일 2026-11-29

ERD: 서울 지하철 길안내 앱

· 대상: 정식 개발용 DB 설계. 프로토타입은 DB를 쓰지 않습니다.\
· DB: PostgreSQL 16 이상 + PostGIS + pg_trgm\
· 작성 근거: PRD v0.2와 프로토타입(M1~M3)을 만들며 확인한 데이터와 조회 방식\
· 표기: "제안"은 프로토타입에서 확인하지 못한 설계입니다.

■ 1. 설계 원칙

① 역과 장소를 나눕니다. station은 "2호선 시청"처럼 호선별 역이고, place는 사용자가 고르는 "시청"입니다. 검색과 GPS 추천은 place, 경로 계산은 station을 씁니다.\
② 판정 규칙은 DB에 넣지 않습니다. 표지판 판정, 경로 계산, 일본어 문구는 코드(src/domain)에 있습니다. DB는 노선 사실과 운영 기록만 가집니다.\
③ 출처를 남깁니다. 공사 좌표 4건이 틀렸고, 소요시간 143개 구간은 추정값입니다. 값마다 출처를 기록해야 나중에 바꿀 수 있습니다.\
④ 사진을 저장하지 않습니다. 사진, 사진에서 읽은 글자, 검색어, GPS 좌표를 위한 열을 만들지 않습니다. 호출 시각, 비용, 지연, 판정 결과만 기록합니다.\
⑤ 로그인이 없습니다. 기기가 만든 임의의 UUID로 호출을 제한합니다.

■ 2. 테이블 관계

(1 : N = 하나에 0개 이상, 1 : 0~1 = 하나에 최대 하나)

· line → station (1 : N) 호선이 역을 가짐\
· place → station (1 : N) 장소가 역을 묶음\
· place → place_alias (1 : N) 별칭으로 장소를 찾음\
· station → segment (1 : N) 출발역\
· station → segment (1 : N) 도착역\
· station → transfer (1 : N) 환승 출발역\
· station → transfer (1 : N) 환승 도착역\
· station → no_through_rule (1 : N) 분기 위치\
· station → line_terminal (1 : N) 종점\
· station → provider_station (1 : N) 외부 API의 역 이름\
· data_source → data_load (1 : N) 적재 기록\
· device → device_daily_usage (1 : N) 하루 호출 수\
· device → llm_call (1 : N) 호출\
· prompt_version → llm_call (1 : N) 사용한 프롬프트\
· llm_call → sign_read (1 : 0~1) 판독 결과\
· station → sign_read (1 : N) 승차역\
· provider → provider_station (1 : N) 역 이름 지정\
· provider → provider_daily_usage (1 : N) 하루 호출 수\
· station → train_arrival_cache (1 : 0~1) 도착정보 캐시

■ 3. 테이블

▶ 3.1 노선 기준 데이터\
(테이블: 한 행의 의미 / 프로토타입의 출처 / 현재 행 수)

· line: 호선 하나 / scripts/data/network.mjs / 8\
· place: 사용자가 고르는 역 이름 하나 / 같은 한글명의 역 묶음 / 376\
· station: 호선별 역 하나 / data/stations.csv / 420\
· place_alias: 검색어 하나 / data/aliases.csv, 역명 다국어 / 1,597\
· segment: 이웃한 두 역 사이의 이동(방향별) / data/edges.csv 414행을 방향별로 펼침 / 822\
· transfer: 환승 도보(방향별) / data/transfers.csv / 94\
· no_through_rule: 열차가 이어서 다니지 않는 분기 / noThrough / 9\
· line_terminal: 열차 종점과 그 열차의 진행 방향 / data/terminals.csv / 42\
· provider_station: 외부 API가 쓰는 역 이름 / data/stations.csv의 "실시간API역명" / 417\
· data_source, data_load: 데이터 출처와 적재 기록 / data/raw/*

[설계 이유]\
· no_through_rule: 1호선 구로에서 인천 쪽과 가산 쪽은 같은 호선이지만 열차가 이어지지 않습니다. 이 규칙이 없으면 구일에서 가산디지털단지까지 갈아타지 않는 경로가 나옵니다.\
· line_terminal.toward_station_id: 온수행 열차는 장암 쪽에서만 옵니다. 진행 방향이 없으면 반대 방향에서도 온수행을 걱정하게 되어 실시간 API를 불필요하게 호출합니다.\
· segment 방향별 저장: 6호선 응암 순환 구간은 한 방향으로만 다닙니다. 양방향 구간은 두 행으로 저장하므로 조회할 때 방향을 따로 따지지 않습니다.

▶ 3.2 운영 데이터\
(테이블: 한 행의 의미 / 프로토타입의 대체물 / 보관 기간(제안))

· device: 익명 기기 / 브라우저 localStorage의 UUID / 마지막 사용 후 90일\
· device_daily_usage: 기기의 하루 호출 수 / 서버 메모리 / 30일\
· prompt_version: 프롬프트와 스키마의 버전 / prompts/ 파일 / 계속\
· llm_call: Claude 호출 한 번 / 없음 / 180일\
· sign_read: 표지판 판독 한 번의 판정 / 없음 / 180일\
· provider, provider_daily_usage: 외부 API와 하루 호출 수 / 없음 / 30일\
· train_arrival_cache: 역별 최근 도착정보 / 서버 메모리 15초 / 덮어쓰기

프로토타입의 호출 제한은 서버 메모리에 있어서 서버를 다시 켜면 사라지고, 서버가 여러 대면 따로 셉니다. 정식 개발에서는 device_daily_usage로 옮깁니다.

■ 4. DDL

CREATE EXTENSION IF NOT EXISTS postgis;\
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TYPE coord_source AS ENUM ('seoulmetro', 'wikidata', 'wikidata_override', 'manual');\
CREATE TYPE time_source AS ENUM ('official', 'estimated');\
CREATE TYPE alias_kind AS ENUM ('kanji', 'kana', 'hanja', 'english', 'korean', 'former_name', 'tourist');\
CREATE TYPE step_kind AS ENUM ('transfer', 'board', 'platform');\
CREATE TYPE read_outcome AS ENUM ('follow', 'wrong_way', 'platform_yes', 'platform_no', 'retry', 'other_station');\
CREATE TYPE train_verdict AS ENUM ('ok', 'no', 'unknown');\
CREATE TYPE train_evidence AS ENUM ('photo', 'realtime', 'both', 'none');\
CREATE TYPE llm_purpose AS ENUM ('sign_read', 'station_assist');

CREATE TABLE data_source (\
data_source_id smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
name           text NOT NULL UNIQUE,\
url            text NOT NULL,\
license        text NOT NULL\
);

CREATE TABLE data_load (\
data_load_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
data_source_id smallint NOT NULL REFERENCES data_source,\
as_of          date NOT NULL,\
loaded_at      timestamptz NOT NULL DEFAULT now(),\
file_sha256    char(64) NOT NULL,\
UNIQUE (data_source_id, file_sha256)\
);

CREATE TABLE line (\
line_code text PRIMARY KEY,\
name_ko   text NOT NULL,\
name_ja   text NOT NULL\
);

CREATE TABLE place (\
place_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
name_ko  text NOT NULL UNIQUE\
);

CREATE TABLE station (\
station_id   bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
line_code    text NOT NULL REFERENCES line,\
place_id     bigint NOT NULL REFERENCES place,\
name_ja      text NOT NULL,\
name_kana    text NOT NULL,\
name_hanja   text,\
name_en      text NOT NULL,\
location     geography(Point, 4326) NOT NULL,\
coord_source coord_source NOT NULL,\
opened_on    date,\
closed_on    date,\
UNIQUE (line_code, place_id),\
CHECK (closed_on IS NULL OR opened_on IS NULL OR closed_on > opened_on)\
);\
CREATE INDEX station_place_idx ON station (place_id);\
CREATE INDEX station_location_idx ON station USING gist (location);

CREATE TABLE place_alias (\
place_alias_id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
place_id       bigint NOT NULL REFERENCES place ON DELETE CASCADE,\
kind           alias_kind NOT NULL,\
alias          text NOT NULL,\
alias_norm     text NOT NULL CHECK (alias_norm <> ''),\
reviewed_at    timestamptz,\
UNIQUE (place_id, alias_norm)\
);\
CREATE INDEX place_alias_prefix_idx ON place_alias (alias_norm text_pattern_ops);\
CREATE INDEX place_alias_trgm_idx ON place_alias USING gin (alias_norm gin_trgm_ops);

CREATE TABLE segment (\
from_station_id bigint NOT NULL REFERENCES station,\
to_station_id   bigint NOT NULL REFERENCES station,\
seconds         integer NOT NULL CHECK (seconds > 0),\
time_source     time_source NOT NULL,\
is_branch       boolean NOT NULL DEFAULT false,\
PRIMARY KEY (from_station_id, to_station_id),\
CHECK (from_station_id <> to_station_id)\
);

CREATE TABLE transfer (\
from_station_id bigint NOT NULL REFERENCES station,\
to_station_id   bigint NOT NULL REFERENCES station,\
walk_seconds    integer NOT NULL CHECK (walk_seconds >= 0),\
time_source     time_source NOT NULL,\
PRIMARY KEY (from_station_id, to_station_id),\
CHECK (from_station_id <> to_station_id)\
);

CREATE TABLE no_through_rule (\
at_station_id bigint NOT NULL REFERENCES station,\
station_a_id  bigint NOT NULL REFERENCES station,\
station_b_id  bigint NOT NULL REFERENCES station,\
PRIMARY KEY (at_station_id, station_a_id, station_b_id),\
CHECK (station_a_id < station_b_id)\
);

CREATE TABLE line_terminal (\
station_id        bigint NOT NULL REFERENCES station,\
toward_station_id bigint NOT NULL REFERENCES station,\
is_circular       boolean NOT NULL DEFAULT false,\
covers_whole_loop boolean,\
reviewed_at       timestamptz,\
PRIMARY KEY (station_id, toward_station_id),\
CHECK (is_circular OR covers_whole_loop IS NULL)\
);

CREATE TABLE provider (\
provider_id smallint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
code        text NOT NULL UNIQUE,\
daily_limit integer NOT NULL CHECK (daily_limit > 0)\
);

CREATE TABLE provider_station (\
provider_id   smallint NOT NULL REFERENCES provider,\
station_id    bigint NOT NULL REFERENCES station,\
external_name text NOT NULL,\
external_id   text,\
is_served     boolean NOT NULL DEFAULT true,\
PRIMARY KEY (provider_id, station_id)\
);

CREATE TABLE provider_daily_usage (\
provider_id smallint NOT NULL REFERENCES provider,\
day         date NOT NULL,\
calls       integer NOT NULL DEFAULT 0 CHECK (calls >= 0),\
PRIMARY KEY (provider_id, day)\
);

CREATE UNLOGGED TABLE train_arrival_cache (\
station_id  bigint PRIMARY KEY REFERENCES station,\
provider_id smallint NOT NULL REFERENCES provider,\
fetched_at  timestamptz NOT NULL,\
trains      jsonb NOT NULL\
);

CREATE TABLE device (\
device_id    uuid PRIMARY KEY,\
first_seen   timestamptz NOT NULL DEFAULT now(),\
last_seen    timestamptz NOT NULL DEFAULT now()\
);\
CREATE INDEX device_last_seen_idx ON device (last_seen);

CREATE TABLE device_daily_usage (\
device_id uuid NOT NULL REFERENCES device ON DELETE CASCADE,\
day       date NOT NULL,\
calls     integer NOT NULL DEFAULT 0 CHECK (calls >= 0),\
PRIMARY KEY (device_id, day)\
);

CREATE TABLE prompt_version (\
prompt_version_id integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
purpose           llm_purpose NOT NULL,\
sha256            char(64) NOT NULL UNIQUE,\
created_at        timestamptz NOT NULL DEFAULT now()\
);

CREATE TABLE llm_call (\
llm_call_id       bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,\
device_id         uuid REFERENCES device ON DELETE SET NULL,\
purpose           llm_purpose NOT NULL,\
prompt_version_id integer NOT NULL REFERENCES prompt_version,\
model             text NOT NULL,\
called_at         timestamptz NOT NULL DEFAULT now(),\
latency_ms        integer NOT NULL CHECK (latency_ms >= 0),\
input_tokens      integer NOT NULL DEFAULT 0,\
cached_tokens     integer NOT NULL DEFAULT 0,\
output_tokens     integer NOT NULL DEFAULT 0,\
cost_usd          numeric(10, 7) NOT NULL DEFAULT 0,\
error_code        text\
);\
CREATE INDEX llm_call_called_at_idx ON llm_call USING brin (called_at);\
CREATE INDEX llm_call_device_idx ON llm_call (device_id, called_at);

CREATE TABLE sign_read (\
llm_call_id       bigint PRIMARY KEY REFERENCES llm_call ON DELETE CASCADE,\
step              step_kind NOT NULL,\
board_station_id  bigint NOT NULL REFERENCES station,\
next_station_id   bigint NOT NULL REFERENCES station,\
alight_station_id bigint NOT NULL REFERENCES station,\
image_width       smallint NOT NULL,\
image_height      smallint NOT NULL,\
image_quality     text NOT NULL,\
outcome           read_outcome NOT NULL,\
is_confident      boolean NOT NULL,\
highlight_count   smallint NOT NULL,\
train_verdict     train_verdict,\
train_evidence    train_evidence,\
CHECK ((train_verdict IS NULL) = (train_evidence IS NULL)),\
CHECK (train_verdict IS NULL OR outcome = 'platform_yes')\
);\
CREATE INDEX sign_read_board_idx ON sign_read (board_station_id);

■ 5. 주요 조회

▶ 5.1 가까운 장소 세 곳 (F1)

SELECT place_id, meters\
FROM (\
SELECT DISTINCT ON (s.place_id) s.place_id, ST_Distance(s.location, here.g) AS meters\
FROM (SELECT ST_SetSRID(ST_MakePoint(126.9707, 37.5547), 4326)::geography AS g) AS here,\
LATERAL (SELECT * FROM station ORDER BY location <-> here.g LIMIT 12) AS s\
ORDER BY s.place_id, meters\
) AS nearest\
ORDER BY meters\
LIMIT 3;

· 한 장소에 호선이 최대 네 개까지 있으므로, 가까운 역 12개를 먼저 뽑고 장소로 묶습니다.

▶ 5.2 일본어 검색 (F2)

· 검색어와 별칭은 같은 함수로 정규화합니다. 히라가나를 가타카나로 바꾸고, 「駅」과 장음을 지우고, 작은 글자와 구자체를 통일합니다.\
· 이 함수는 코드(normalizeQuery)에 있으므로 alias_norm은 앱이 계산해서 넣습니다.

SELECT place_id, min(rank) AS rank\
FROM (\
SELECT place_id, 0 AS rank FROM place_alias WHERE alias_norm = 'カンナム'\
UNION ALL\
SELECT place_id, 1 FROM place_alias WHERE alias_norm LIKE 'カンナム%'\
UNION ALL\
SELECT place_id, 2 FROM place_alias WHERE alias_norm LIKE '%カンナム%'\
) AS hits\
GROUP BY place_id\
ORDER BY rank\
LIMIT 5;

· 앱은 완전 일치(rank = 0)가 있으면 그것만 보여줍니다. 「江南」을 찾을 때 강남구청이 함께 나오지 않게 하기 위해서입니다.\
· pg_trgm은 세 글자 단위라 두 글자 한자(江南) 부분 검색에는 인덱스가 듣지 않습니다. 완전 일치와 앞부분 일치는 B-tree로 처리하므로 실제 영향은 작습니다. 부분 검색이 느려지면 pg_bigm을 검토합니다(제안).

▶ 5.3 경로 계산 (F3)

· 역 420개, 구간 약 800행이므로 서버가 시작할 때 segment, transfer, no_through_rule을 모두 읽어 메모리에서 계산합니다.\
· 프로토타입에서 가장 긴 경로(연천~신창)의 계산에 26ms가 걸렸습니다. DB 안에서 경로를 계산할 필요가 없습니다.

▶ 5.4 호출 제한 (원자적)

INSERT INTO device_daily_usage AS u (device_id, day, calls)\
VALUES ('0b0c4c9e-7a53-4d1c-9a5f-2f3a6a1c9d11', (now() AT TIME ZONE 'Asia/Seoul')::date, 1)\
ON CONFLICT (device_id, day) DO UPDATE SET calls = u.calls + 1\
WHERE u.calls < 100\
RETURNING calls;

· 돌아오는 행이 없으면 한도를 넘은 것입니다. 한 문장이라 동시에 호출해도 100을 넘지 않습니다. 하루는 한국 시간으로 셉니다.\
· 실시간 API 하루 1,000건(F10)도 provider_daily_usage에 같은 방식으로 셉니다.

▶ 5.5 실시간 도착정보 재사용 (F10)

SELECT trains FROM train_arrival_cache\
WHERE station_id = 1 AND fetched_at > now() - interval '15 seconds';

· 캐시는 잃어도 되므로 UNLOGGED로 둡니다. Redis를 쓰면 이 테이블은 필요 없습니다(제안).

■ 6. 프로토타입에서 DB로 옮길 때

(프로토타입 → DB: 주의할 점)

· 역 ID "7:부천종합운동장" → station_id(숫자): 역 이름이 바뀌어도 ID가 유지됩니다. 당고개→불암산, 신길온천→능길처럼 실제로 바뀝니다. 옛 이름은 place_alias에 former_name으로 남깁니다.\
· 이름이 같으면 같은 장소 → place_id: 이름만으로 묶으면 안 되는 경우가 생기면 place에서 나눕니다. 5호선 양평과 경의중앙선 양평처럼 노선을 넓힐 때 문제가 됩니다.\
· 이름이 다른 환승(총신대입구·이수) → transfer: 같은 장소로 합치지 않고 환승으로만 잇습니다.\
· minutes 소수 → seconds 정수: 반올림 오차를 없앱니다.\
· aliases 배열 → place_alias 행: 역명의 모든 표기도 별칭으로 펼칩니다.\
· network.json을 브라우저로 전송(132KB) → 서버가 읽어 필요한 만큼 전송: 오프라인 지원을 정하면 다시 결정합니다(PRD 미정 4).

▶ 적재 방법\
· 순서: data_source → line → place → station → place_alias → segment → transfer → no_through_rule → line_terminal → provider → provider_station\
· CSV의 "좌표출처" 값 wikidata-override는 enum 값 wikidata_override로 바꿔 넣습니다.\
· 적재는 한 트랜잭션에서 하고, UNIQUE와 PRIMARY KEY로 다시 실행해도 같은 결과가 되게 합니다.

■ 7. 개인정보와 권한

· 기기 ID는 앱이 만든 임의의 값입니다. 광고 ID나 IP 주소를 저장하지 않습니다.\
· sign_read는 어느 역에서 어느 역으로 가는지를 담습니다. 기기 ID와 함께 있으면 이동 기록이 되므로, 보관 기간이 지나면 llm_call.device_id를 비우거나 행을 지웁니다.\
· 앱 계정에는 기준 데이터의 SELECT와 운영 테이블의 INSERT, UPDATE만 줍니다. 적재 계정을 따로 둡니다(제안).

■ 8. 검증

2026-11-24에 이 문서의 SQL을 PGlite(PostgreSQL 19.0, PostGIS, pg_trgm)에서 그대로 실행하고, 프로토타입 데이터를 적재해 확인했습니다. 서버용 PostgreSQL에서는 실행하지 않았습니다.

· DDL 실행: 19개 테이블 생성\
· 적재: line 8, place 376, station 420, place_alias 1,597, segment 822, transfer 94, no_through_rule 9, line_terminal 42\
· 같은 적재를 한 번 더: 행 수가 그대로임\
· 가까운 장소 세 곳(5.1): 8개 지점 모두 프로토타입과 같은 결과\
· 검색(5.2): かんなむ, 江南駅, 明洞, 弘大, ロッテワールド, Gangnam 모두 맞는 역이 첫 번째\
· 인덱스: 앞부분 일치와 GPS 조회가 만든 인덱스를 쓸 수 있음\
· 호출 제한(5.4): 105번 중 100번만 허용\
· 제약: 자기 자신으로 가는 구간, 승강장이 맞지 않은데 열차 판정이 있는 행을 거부\
· 미확인: provider_station, train_arrival_cache의 적재와 실제 동시 접속

▶ 다시 확인하는 방법

1. 임시 폴더에서 실행: npm i @electric-sql/pglite @electric-sql/pglite-postgis
1. 그 폴더에서 실행: node --experimental-strip-types <프로젝트>/scripts/erd/verify.mjs <프로젝트>

■ 9. 미정

1. place_alias, line_terminal의 일본어 원어민·현장 검수 방법(reviewed_at은 비어 있음)
1. 급행 정차역. 필요해지면 express_stop (pattern_id, station_id)를 추가합니다.
1. 승강장 구조(상대식, 섬식)와 역별 반대편 이동 안내. 분기역의 두 지선이 승강장을 함께 쓰는지도 여기에 속합니다. 프로토타입은 강동은 함께 씀, 성수·신도림은 따로 씀, 나머지(구로, 병점, 금천구청)는 모름으로 둡니다. 데이터를 확보하면 platform 테이블을 추가합니다.
1. 보관 기간과 개인정보 처리 안내 문구의 확정
1. 막차, 첫차, 요일별 시간표. MVP 범위 밖입니다.
