# Persons

## Policies

`create policy "Public persons are viewable by everyone."
on persons for select using (true);`

## Queries

### Living people
https://gqfktgknxmguhxgkajat.supabase.co/rest/v1/persons?count&and=(death.not.is.null)

### Dead people
https://gqfktgknxmguhxgkajat.supabase.co/rest/v1/persons?count&and=(death.is.null)