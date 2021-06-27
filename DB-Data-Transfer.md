I am tried:
```
pg_dump -d mydb -U postgres -a -Fc -f data.dump
pg_restore -d mynewdb -U postgres -a < data           
```
why I used : `-Fc`\
https://stackoverflow.com/questions/40632228/input-file-appears-to-be-a-text-format-dump-please-use-psql

currently restore command seems not working