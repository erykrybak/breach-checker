╭─ddr43@fedora …/breach-checker on  main !?
╰─$ docker compose exec prometheus wget -qO- http://log.:5001/metrics | grep log_attempts ✖

# HELP log_attempts_total Liczba zarejestrowanych prób sprawdzenia hasła

# TYPE log_attempts_total counter

log_attempts_total{found="true"} 17.0
log_attempts_total{found="false"} 6.0

# HELP log_attempts_created Liczba zarejestrowanych prób sprawdzenia hasła

# TYPE log_attempts_created gauge

log_attempts_created{found="true"} 1.7963030703404593e+09
log_attempts_created{found="false"} 1.796303070382097e+09

Grafana:
found: 17
not found: 6

Etykietą licznika jest wyłącznie found, a nie hash_prefix ponieważ nawet 5-znakowy prefiks SHA-1 zawęża przestrzeń poszukiwań i ujawnia w systemie monitoringu jakie hasła sprawdzają użytkownicy. Chodzi też liczbę szeregów czasowych: found tworzy tylko 2 szeregi (true/false), podczas gdy 5-znakowy prefiks hex wygenerowałby do miliona osobnych szeregów, co zapchałoby pamięć Prometheusa. Po wykonaniu docker compose up -d --build log licznik resetuje się do zera, ponieważ prometheus_client trzyma jego stan wyłącznie w pamięci RAM procesu w kontenerze, a przebudowanie tworzy nowy proces od zera.

https://github.com/erykrybak/breach-checker/actions/runs/47117527482

Run docker compose logs log | grep "'hash_prefix': '7c4a8'"
time="2026-12-03T13:38:32Z" level=warning msg="The \"GRAFANA_PASSWORD\" variable is not set. Defaulting to a blank string."
log-1 | log: {'time': '2026-12-03T13:38:32+00:00', 'hash_prefix': '7c4a8', 'found': True}

Backend wysyła dane do usługi log w bloku try...except, więc przy jej awarii użytkownik i tak dostanie zwykłą odpowiedź. Sprawdzenie logów potwierdza, że obie usługi faktycznie się ze sobą komunikują i próby są zapisywane.

╭─ddr43@fedora …/breach-checker on  main ?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{
"found": false
}
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ docker compose exec db psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');" ✔
INSERT 0 1
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{
"found": false
}
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ docker compose exec redis redis-cli TTL bc45408273d7e1914b741c3407b0b559764f7876 ✔
(integer) 289
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ docker compose exec redis redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876 ✔
(integer) 1
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{
"found": true
}
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ docker compose stop redis ✔
[+] stop 1/1
✔ Container breach-checker-redis-1 Stopped 0.2s
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{
"found": true
}
╭─ddr43@fedora …/breach-checker on  main ?
╰─$ docker compose logs --tail=20 backend ✔
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:34:17] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:34:48] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:35:18] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:35:48] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:36:18] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:36:49] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:37:19] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:37:49] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:38:19] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:38:50] "GET /health HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:39:20] "GET /health HTTP/1.1" 200 -
backend-1 | check: hash=bc454... cache=miss
backend-1 | 172.19.0.7 - - [03/Dec/2026 13:39:38] "POST /check HTTP/1.1" 200 -
backend-1 | check: hash=bc454... cache=hit
backend-1 | 172.19.0.7 - - [03/Dec/2026 13:39:43] "POST /check HTTP/1.1" 200 -
backend-1 | 127.0.0.1 - - [03/Dec/2026 13:39:50] "GET /health HTTP/1.1" 200 -
backend-1 | check: hash=bc454... cache=miss
backend-1 | 172.19.0.7 - - [03/Dec/2026 13:39:58] "POST /check HTTP/1.1" 200 -
backend-1 | check: hash=bc454... cache=niedostępny
backend-1 | 172.19.0.7 - - [03/Dec/2026 13:40:14] "POST /check HTTP/1.1" 200 -

Backend odpowiadał false, ponieważ pierwsze zapytanie zapisało ten wynik w Redisie na 300 sekund i kolejne brały go z cache zamiast z bazy. Można to naprawić na dwa sposoby: usuwać klucz z Redisa (DEL) przy dodawaniu hasła do bazy albo w ogóle nie zapisywać w cache wyników false. Gdyby w find_cached nie było except redis.RedisError, zatrzymanie Redisa spowodowałoby błąd połączenia i backend zwróciłby błąd 500 zamiast sprawdzić bazę.
