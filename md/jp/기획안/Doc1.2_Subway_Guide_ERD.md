# Doc 1.2 地下鉄道案内 ERD

> Notion原文（韓国語）: <https://app.notion.com/p/422ac708f275802a9263d5a9ce38f42a> · 変換日 2026-11-29 · 日本語訳

ERD: ソウル地下鉄道案内アプリ

· 対象: 正式開発用のDB設計。プロトタイプはDBを使いません。\
· DB: PostgreSQL 16以上 + PostGIS + pg_trgm\
· 作成根拠: PRD v0.2とプロトタイプ（M1〜M3）を作りながら確認したデータと照会方式\
· 表記: 「提案」はプロトタイプで確認できていない設計です。

■ 1. 設計原則

① 駅と場所を分けます。stationは「2号線 市庁」のような路線別の駅で、placeはユーザーが選ぶ「市庁」です。検索とGPS推薦はplace、経路計算はstationを使います。\
② 判定ルールはDBに入れません。標識の判定、経路計算、日本語の文言はコード（src/domain）にあります。DBは路線の事実と運用記録だけを持ちます。\
③ 出典を残します。公社の座標4件が誤っており、所要時間143区間は推定値です。値ごとに出典を記録しておかないと、後から差し替えられません。\
④ 写真を保存しません。写真、写真から読み取った文字、検索語、GPS座標のための列を作りません。呼び出し時刻、コスト、遅延、判定結果だけを記録します。\
⑤ ログインがありません。端末が生成した任意のUUIDで呼び出しを制限します。

■ 2. テーブルの関係

（1 : N = 1つに対して0個以上、1 : 0~1 = 1つに対して最大1つ）

· line → station (1 : N) 路線が駅を持つ\
· place → station (1 : N) 場所が駅をまとめる\
· place → place_alias (1 : N) 別名で場所を探す\
· station → segment (1 : N) 出発駅\
· station → segment (1 : N) 到着駅\
· station → transfer (1 : N) 乗り換えの出発駅\
· station → transfer (1 : N) 乗り換えの到着駅\
· station → no_through_rule (1 : N) 分岐の位置\
· station → line_terminal (1 : N) 終点\
· station → provider_station (1 : N) 外部APIの駅名\
· data_source → data_load (1 : N) 取り込み記録\
· device → device_daily_usage (1 : N) 1日の呼び出し数\
· device → llm_call (1 : N) 呼び出し\
· prompt_version → llm_call (1 : N) 使用したプロンプト\
· llm_call → sign_read (1 : 0~1) 判読結果\
· station → sign_read (1 : N) 乗車駅\
· provider → provider_station (1 : N) 駅名の指定\
· provider → provider_daily_usage (1 : N) 1日の呼び出し数\
· station → train_arrival_cache (1 : 0~1) 到着情報キャッシュ

■ 3. テーブル

▶ 3.1 路線基準データ\
（テーブル: 1行の意味 / プロトタイプでの出典 / 現在の行数）

· line: 路線1つ / scripts/data/network.mjs / 8\
· place: ユーザーが選ぶ駅名1つ / 同じハングル名の駅のまとまり / 376\
· station: 路線別の駅1つ / data/stations.csv / 420\
· place_alias: 検索語1つ / data/aliases.csv、駅名の多言語表記 / 1,597\
· segment: 隣り合う2駅間の移動（方向別） / data/edges.csv の414行を方向別に展開 / 822\
· transfer: 乗り換えの徒歩（方向別） / data/transfers.csv / 94\
· no_through_rule: 列車が続けて走らない分岐 / noThrough / 9\
· line_terminal: 列車の終点とその列車の進行方向 / data/terminals.csv / 42\
· provider_station: 外部APIが使う駅名 / data/stations.csv の「실시간API역명」 / 417\
· data_source, data_load: データの出典と取り込み記録 / data/raw/*

[設計理由]\
· no_through_rule: 1号線の九老（クロ）で、仁川方面と加山（カサン）方面は同じ路線ですが列車がつながっていません。このルールがないと、九一（クイル）から加山デジタル団地まで乗り換えなしの経路が出てしまいます。\
· line_terminal.toward_station_id: 温水（オンス）行きの列車は長岩（チャンアム）方面からしか来ません。進行方向がないと、反対方向でも温水行きを心配することになり、リアルタイムAPIを不要に呼び出してしまいます。\
· segmentの方向別保存: 6号線の鷹岩（ウンアム）循環区間は一方向にしか走りません。双方向の区間は2行で保存するので、照会時に方向を別途考慮しません。

▶ 3.2 運用データ\
（テーブル: 1行の意味 / プロトタイプでの代替物 / 保管期間（提案））

· device: 匿名の端末 / ブラウザlocalStorageのUUID / 最終使用から90日\
· device_daily_usage: 端末の1日の呼び出し数 / サーバーメモリ / 30日\
· prompt_version: プロンプトとスキーマのバージョン / prompts/ ファイル / 無期限\
· llm_call: Claudeの呼び出し1回 / なし / 180日\
· sign_read: 標識判読1回の判定 / なし / 180日\
· provider, provider_daily_usage: 外部APIと1日の呼び出し数 / なし / 30日\
· train_arrival_cache: 駅別の最新到着情報 / サーバーメモリ15秒 / 上書き

プロトタイプの呼び出し制限はサーバーメモリにあるため、サーバーを再起動すると消え、サーバーが複数台あると別々に数えます。正式開発ではdevice_daily_usageに移します。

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

■ 5. 主な照会

▶ 5.1 近くの場所3か所 (F1)

SELECT place_id, meters\
FROM (\
SELECT DISTINCT ON (s.place_id) s.place_id, ST_Distance(s.location, here.g) AS meters\
FROM (SELECT ST_SetSRID(ST_MakePoint(126.9707, 37.5547), 4326)::geography AS g) AS here,\
LATERAL (SELECT * FROM station ORDER BY location <-> here.g LIMIT 12) AS s\
ORDER BY s.place_id, meters\
) AS nearest\
ORDER BY meters\
LIMIT 3;

· 1つの場所に路線が最大4つまであるため、近い駅を12個先に抽出してから場所でまとめます。

▶ 5.2 日本語検索 (F2)

· 検索語と別名は同じ関数で正規化します。ひらがなをカタカナに変え、「駅」と長音を消し、小書き文字と旧字体を統一します。\
· この関数はコード（normalizeQuery）にあるため、alias_normはアプリが計算して入れます。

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

· アプリは完全一致（rank = 0）があればそれだけを表示します。「江南」を探すときに江南区庁が一緒に出ないようにするためです。\
· pg_trgmは3文字単位なので、2文字の漢字（江南）の部分検索にはインデックスが効きません。完全一致と前方一致はB-treeで処理するため、実際の影響は小さいです。部分検索が遅くなったらpg_bigmを検討します（提案）。

▶ 5.3 経路計算 (F3)

· 駅420個、区間約800行なので、サーバー起動時にsegment、transfer、no_through_ruleをすべて読み込み、メモリ上で計算します。\
· プロトタイプで最も長い経路（漣川〜新昌）の計算に26msかかりました。DB内で経路を計算する必要はありません。

▶ 5.4 呼び出し制限（アトミック）

INSERT INTO device_daily_usage AS u (device_id, day, calls)\
VALUES ('0b0c4c9e-7a53-4d1c-9a5f-2f3a6a1c9d11', (now() AT TIME ZONE 'Asia/Seoul')::date, 1)\
ON CONFLICT (device_id, day) DO UPDATE SET calls = u.calls + 1\
WHERE u.calls < 100\
RETURNING calls;

· 返ってくる行がなければ上限を超えています。1文なので、同時に呼び出しても100を超えません。1日は韓国時間で数えます。\
· リアルタイムAPIの1日1,000件（F10）も、provider_daily_usageで同じ方法で数えます。

▶ 5.5 リアルタイム到着情報の再利用 (F10)

SELECT trains FROM train_arrival_cache\
WHERE station_id = 1 AND fetched_at > now() - interval '15 seconds';

· キャッシュは失っても構わないのでUNLOGGEDにします。Redisを使うならこのテーブルは不要です（提案）。

■ 6. プロトタイプからDBに移すとき

（プロトタイプ → DB: 注意点）

· 駅ID "7:부천종합운동장" → station_id（数値）: 駅名が変わってもIDが維持されます。堂峴（タンゴゲ）→佛岩山（プラムサン）、新吉温泉（シンギルオンチョン）→ヌンギル（능길）のように実際に変わります。旧名はplace_aliasにformer_nameとして残します。\
· 名前が同じなら同じ場所 → place_id: 名前だけでまとめてはいけないケースが出たらplaceで分けます。5号線の楊平（ヤンピョン）と京義・中央線の楊平のように、路線を広げるときに問題になります。\
· 名前の違う乗り換え（総神大入口・梨水） → transfer: 同じ場所に統合せず、乗り換えとしてだけつなぎます。\
· minutesの小数 → secondsの整数: 丸め誤差をなくします。\
· aliases配列 → place_aliasの行: 駅名のすべての表記も別名として展開します。\
· network.jsonをブラウザへ送信（132KB） → サーバーが読み込んで必要な分だけ送信: オフライン対応を決めたら改めて決定します（PRD未定4）。

▶ 取り込み方法\
· 順序: data_source → line → place → station → place_alias → segment → transfer → no_through_rule → line_terminal → provider → provider_station\
· CSVの「좌표출처」（座標出典）の値wikidata-overrideは、enum値wikidata_overrideに変えて入れます。\
· 取り込みは1トランザクションで行い、UNIQUEとPRIMARY KEYによって再実行しても同じ結果になるようにします。

■ 7. 個人情報と権限

· 端末IDはアプリが生成した任意の値です。広告IDやIPアドレスは保存しません。\
· sign_readはどの駅からどの駅へ行くかを含みます。端末IDと一緒にあると移動記録になるため、保管期間が過ぎたらllm_call.device_idを空にするか行を削除します。\
· アプリのアカウントには、基準データのSELECTと運用テーブルのINSERT、UPDATEだけを与えます。取り込み用アカウントは別に設けます（提案）。

■ 8. 検証

2026-11-24に、この文書のSQLをPGlite（PostgreSQL 19.0、PostGIS、pg_trgm）でそのまま実行し、プロトタイプのデータを取り込んで確認しました。サーバー用PostgreSQLでは実行していません。

· DDL実行: 19個のテーブルを作成\
· 取り込み: line 8, place 376, station 420, place_alias 1,597, segment 822, transfer 94, no_through_rule 9, line_terminal 42\
· 同じ取り込みをもう一度: 行数は変わらない\
· 近くの場所3か所（5.1）: 8地点すべてでプロトタイプと同じ結果\
· 検索（5.2）: かんなむ, 江南駅, 明洞, 弘大, ロッテワールド, Gangnam すべてで正しい駅が1番目\
· インデックス: 前方一致とGPS照会で作成したインデックスを使用できる\
· 呼び出し制限（5.4）: 105回中100回だけ許可\
· 制約: 自分自身へ向かう区間、ホームが合っていないのに列車判定がある行を拒否\
· 未確認: provider_station、train_arrival_cacheの取り込みと実際の同時接続

▶ 再確認の方法

1. 一時フォルダで実行: npm i @electric-sql/pglite @electric-sql/pglite-postgis
1. そのフォルダで実行: node --experimental-strip-types <プロジェクト>/scripts/erd/verify.mjs <プロジェクト>

■ 9. 未定

1. place_alias、line_terminalの日本語ネイティブ・現場による検収方法（reviewed_atは空）
1. 急行停車駅。必要になったらexpress_stop (pattern_id, station_id)を追加します。
1. ホーム構造（相対式、島式）と駅別の反対側への移動案内。分岐駅の2つの支線がホームを共用するかどうかもここに含まれます。プロトタイプでは、江東（カンドン）は共用、聖水（ソンス）・新道林（シンドリム）は別々、残り（九老、餅店（ピョンジョム）、衿川区庁）は不明としています。データを確保したらplatformテーブルを追加します。
1. 保管期間と個人情報処理の案内文言の確定
1. 終電、始発、曜日別の時刻表。MVPの範囲外です。
