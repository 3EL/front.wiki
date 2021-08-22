# Words

## API
**URL:**
https://fepmwokzjfhuyhyggktb.supabase.co

**Key:**
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiYW5vbiIsImlhdCI6MTYyMTc4OTE1OCwiZXhwIjoxOTM3MzY1MTU4fQ.AhcMTJs8FwpE-CL_TvxGyQuo8E4PUjHhQ_qOshlv6BU

## Policies

`create policy "Public words are viewable by everyone."
on words for select using (true);`

## Index
CREATE INDEX wordgin ON words USING gin (word);

## Queries

### All words
https://fepmwokzjfhuyhyggktb.supabase.co/rest/v1/words

## Stored Procedures
https://fepmwokzjfhuyhyggktb.supabase.co/rest/v1/rpc/words
https://fepmwokzjfhuyhyggktb.supabase.co/rest/v1/rpc/word_random

### Words
* Suryoyo
* Suryaya
* Surayt
* Sureth

CREATE OR REPLACE FUNCTION words() \
RETURNS TABLE(suryoyo bigint, suryaya bigint, surayt bigint, sureth bigint) AS $$ \
BEGIN \
&nbsp;  RETURN QUERY \
&nbsp;  SELECT \
&nbsp;  SUM(1) FILTER (WHERE word->'syr' IS NOT NULL) AS suryoyo, \
&nbsp;  SUM(1) FILTER (WHERE word->'syc' IS NOT NULL) AS suryaya \
&nbsp;  SUM(1) FILTER (WHERE word->'syt' IS NOT NULL) AS surayt \
&nbsp;  SUM(1) FILTER (WHERE word->'syh' IS NOT NULL) AS sureth \
&nbsp;  FROM words; \
END \
$$ LANGUAGE plpgsql;


### Random Word
CREATE EXTENSION TSM_SYSTEM_ROWS; \

CREATE OR REPLACE FUNCTION word_random() RETURNS SETOF words AS $$ \
&nbsp;  SELECT * FROM words tablesample system_rows(1); \
$$ LANGUAGE SQL;

CREATE OR REPLACE FUNCTION word_random() RETURNS SETOF words AS $$ \
&nbsp;  SELECT * from words ORDER BY random() LIMIT 1; \
$$ LANGUAGE SQL;