# Persons
https://gqfktgknxmguhxgkajat.supabase.co/rest/v1/persons

**API Key:**
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJyb2xlIjoiYW5vbiIsImlhdCI6MTYyMDc2MTg0NCwiZXhwIjoxOTM2MzM3ODQ0fQ.xEa_GuNypFdHSdQVLCd0beoL_v8jhWKjSTypX6kn-sg

## Policies

`create policy "Public persons are viewable by everyone."
on persons for select using (true);`

## Queries

### Living people
https://gqfktgknxmguhxgkajat.supabase.co/rest/v1/persons?count&and=(death.not.is.null)

### Dead people
https://gqfktgknxmguhxgkajat.supabase.co/rest/v1/persons?count&and=(death.is.null)

## Stored Procedures
### Persons
* Alive
* Dead

create or replace procedure persons(dead int, alive int) \
language plpgsql \
as $$ \
begin \
&nbsp; SELECT \
&nbsp; sum(1) FILTER (WHERE death IS NOT NULL) AS dead, \
&nbsp; sum(1) FILTER (WHERE death IS NULL) AS alive \
&nbsp; FROM \
&nbsp; persons \
&nbsp; commit; \
end;$$