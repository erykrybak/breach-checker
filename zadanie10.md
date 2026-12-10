╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl apply -f k8s/backend.yaml && kubectl get pods -l app=backend -w ✔
deployment.apps/backend configured
service/backend unchanged
NAME READY STATUS RESTARTS AGE
backend-68c4f7bd6f-hfbdk 0/1 ContainerCreating 0 0s
backend-778c4994dd-7gjkd 1/1 Running 2 (19m ago) 19m
backend-778c4994dd-gstw5 1/1 Running 2 (19m ago) 19m
backend-68c4f7bd6f-hfbdk 0/1 ContainerCreating 0 1s
backend-68c4f7bd6f-hfbdk 1/1 Running 0 1s
backend-778c4994dd-gstw5 1/1 Terminating 2 (19m ago) 19m
backend-68c4f7bd6f-s9c2r 0/1 Pending 0 0s
backend-778c4994dd-gstw5 1/1 Terminating 2 (19m ago) 19m
backend-68c4f7bd6f-s9c2r 0/1 Pending 0 0s
backend-68c4f7bd6f-s9c2r 0/1 ContainerCreating 0 0s
backend-778c4994dd-gstw5 0/1 Completed 2 (19m ago) 19m
backend-68c4f7bd6f-s9c2r 0/1 ContainerCreating 0 0s
backend-68c4f7bd6f-s9c2r 1/1 Running 0 1s
backend-778c4994dd-7gjkd 1/1 Terminating 2 (19m ago) 19m
backend-778c4994dd-7gjkd 1/1 Terminating 2 (19m ago) 19m
backend-68c4f7bd6f-hfbdk 0/1 Error 0 2s
backend-68c4f7bd6f-s9c2r 0/1 Error 0 1s
backend-778c4994dd-gstw5 0/1 Completed 2 (19m ago) 19m
backend-778c4994dd-gstw5 0/1 Completed 2 (19m ago) 19m
backend-778c4994dd-7gjkd 0/1 Completed 2 (19m ago) 19m
backend-68c4f7bd6f-hfbdk 1/1 Running 1 (1s ago) 2s
backend-68c4f7bd6f-s9c2r 1/1 Running 1 (0s ago) 1s
backend-68c4f7bd6f-hfbdk 0/1 Error 1 (2s ago) 3s
backend-68c4f7bd6f-s9c2r 0/1 Error 1 (1s ago) 2s
backend-778c4994dd-7gjkd 0/1 Completed 2 (19m ago) 19m
backend-778c4994dd-7gjkd 0/1 Completed 2 (19m ago) 19m
backend-68c4f7bd6f-hfbdk 0/1 CrashLoopBackOff 1 (11s ago) 13s
backend-68c4f7bd6f-hfbdk 1/1 Running 2 (11s ago) 13s
backend-68c4f7bd6f-hfbdk 0/1 Error 2 (12s ago) 14s

FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

kubectl exec deploy/backend -- touch /etc/test
kubectl exec deploy/backend -- touch /tmp/test
kubectl exec deploy/backend -- grep CapEff /proc/1/status
kubectl exec deploy/log -- touch /app/test
uid=999(appuser) gid=999(appuser) groups=999(appuser)
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1
CapEff: 0000000000000000
touch: cannot touch '/app/test': Permission denied
command terminated with exit code 1

Pole read_only: true z docker-compose.yml odpowiada readOnlyRootFilesystem: true, security_opt: [no-new-privileges:true] to allowPrivilegeEscalation: false, cap_drop: [ALL] to capabilities.drop: ["ALL"], a tmpfs: [/tmp] zastępuje wolumen emptyDir z medium: Memory podmontowany w /tmp. Strona przez cały czas działała, ponieważ Deployment wykonuje aktualizację kroczącą (Rolling Update) i nie usuwa starych działających Podów, dopóki nowe nie przejdą w stan Ready. Wartość CapEff: 0000000000000000 oznacza wyzerowaną maskę bitową uprawnień jądra (Linux capabilities), czyli proces działa całkowicie bez specjalnych uprawnień administratora.

╭─ddr43@fedora …/breach-checker on  main !?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{"found":false}
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');" ✔
INSERT 0 1
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876 ✔
1
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{"found":true}
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{"found":true}
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(*) FROM leaked_hashes;" ✔
count
89
(1 row)

[pod/backend-57c4dd799d-7r5xz/backend] check: hash=bc454... cache=hit
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876 ✔
1
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ curl -s -X POST -H "Content-Type: application/json" -d '{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' http://localhost:8080/api/check ✔
{"found":false}

[pod/backend-57c4dd799d-drbv7/backend] check: hash=bc454... cache=miss

Po usunięciu Poda bazy backend nadal zwracał true, ponieważ wynik był zapisany w pamięci podręcznej Redisa (cache=hit) i aplikacja w ogóle nie odpytywała bazy danych. Wolumen emptyDir istnieje tylko tak długo jak sam Pod, więc po jego usunięciu dane zniknęły, a nowy Pod wystartował z pustym katalogiem danych i wykonał skrypt init.sql od nowa (ładując tylko bazową próbkę bez ręcznie dodanego skrótu). W Docker Compose nazwany wolumen pgdata jest trwale zapisany na dysku hosta, dlatego przetrwa docker compose down i up, a init.sql nie uruchamia się ponownie.

╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl exec deploy/frontend -- nslookup backend ✔
Server: 10.96.0.10
Address: 10.96.0.10:53
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl logs -l app=backend --prefix --tail 5 ✔
[pod/backend-57c4dd799d-7r5xz/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-7r5xz/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-7r5xz/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-7r5xz/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-7r5xz/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-drbv7/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-drbv7/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-drbv7/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-drbv7/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-drbv7/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-tnc9p/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-tnc9p/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-tnc9p/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-tnc9p/backend] check: hash=5baa6... cache=hit
[pod/backend-57c4dd799d-tnc9p/backend] check: hash=5baa6... cache=hit
╭─ddr43@fedora …/breach-checker on  main !?
╰─$ kubectl get pods -l app=backend ✔
NAME READY STATUS RESTARTS AGE
backend-57c4dd799d-7r5xz 1/1 Running 2 (9m46s ago) 9m50s
backend-57c4dd799d-drbv7 1/1 Running 2 (9m45s ago) 9m50s

{"found":true}
czas: 0.007837s

Polecenie nslookup backend zwraca w Kubernetesie tylko jeden wirtualny adres IP (ClusterIP) należący do obiektu Service, podczas gdy w Compose przy --scale backend=3 DNS zwracał trzy osobne adresy IP poszczególnych kontenerów. Frontendu nie trzeba było restartować, ponieważ łączy się on cały czas z jednym stałym adresem IP Service, a kube-proxy automatycznie aktualizuje reguły przekierowania ruchu na nowe Pody. Wykonanie kubectl apply -f k8s/backend.yaml zmniejszyło liczbę replik z powrotem do 2, ponieważ w podejściu deklaratywnym źródłem prawdy o stanie pożądanym jest manifest YAML (spec.replicas: 2). Zatrzymanie usługi log spowolniło odpowiedź znacznie mniej niż w Compose, ponieważ obiekt Service dla log nadal istnieje i jego nazwa nie zniknęła z DNS klastra — gdy nie ma pod nim żadnego Poda, kube-proxy natychmiast odrzuca połączenie (Connection refused) zamiast czekać na długi timeout DNS.
