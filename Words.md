CREATE OR REPLACE FUNCTION words()
RETURNS TABLE(surayt bigint, sureth bigint) AS $$
BEGIN
  RETURN QUERY
  SELECT
  SUM(1) FILTER (WHERE word->>tur IS NOT NULL) AS surayt,
  SUM(1) FILTER (WHERE word->>aii IS NOT NULL) AS sureth
  FROM words;
END
$$ LANGUAGE plpgsql;