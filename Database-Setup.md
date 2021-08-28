# PSQL Database Schema

### users
|Column Name	|Datatype	|Constraints |
| ------------- | ------------- | ---------- |
| email	| VARCHAR(100)	| unique |
| pw_hash |	TEXT	| not null |
| name	| VARCHAR(100)  | not null |