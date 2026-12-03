zadanie 1

`kubectl get pods -l app=backend -w`
NAME READY STATUS RESTARTS AGE
backend-5dd5cf596-n7r2f 1/1 Running 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 1/1 Running 2 (15m ago) 15m
backend-fd448cb59-5dh2c 0/1 ContainerCreating 0 3s
backend-fd448cb59-5dh2c 1/1 Running 0 4s
backend-5dd5cf596-n7r2f 1/1 Terminating 2 (15m ago) 15m
backend-fd448cb59-79tpn 0/1 Pending 0 0s
backend-5dd5cf596-n7r2f 1/1 Terminating 2 (15m ago) 15m
backend-fd448cb59-79tpn 0/1 Pending 0 0s
backend-fd448cb59-79tpn 0/1 ContainerCreating 0 1s
backend-fd448cb59-79tpn 0/1 ContainerCreating 0 2s
backend-fd448cb59-79tpn 1/1 Running 0 3s
backend-fd448cb59-5dh2c 0/1 Error 0 7s
backend-5dd5cf596-zwzfz 1/1 Terminating 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 1/1 Terminating 2 (15m ago) 15m
backend-fd448cb59-5dh2c 1/1 Running 1 (2s ago) 8s
backend-fd448cb59-79tpn 0/1 Error 0 4s
backend-fd448cb59-79tpn 1/1 Running 1 (1s ago) 5s
backend-fd448cb59-5dh2c 0/1 Error 1 (4s ago) 10s
backend-5dd5cf596-n7r2f 0/1 Completed 2 (15m ago) 15m
backend-fd448cb59-79tpn 0/1 Error 1 (3s ago) 7s
backend-5dd5cf596-n7r2f 0/1 Completed 2 (15m ago) 15m
backend-5dd5cf596-n7r2f 0/1 Completed 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 0/1 Completed 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 0/1 Completed 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 0/1 Completed 2 (15m ago) 15m
backend-5dd5cf596-zwzfz 0/1 Completed 2 (15m ago) 15m
backend-fd448cb59-5dh2c 0/1 CrashLoopBackOff 1 (12s ago) 20s
backend-fd448cb59-5dh2c 1/1 Running 2 (13s ago) 21s
backend-fd448cb59-5dh2c 0/1 Error 2 (14s ago) 22s
backend-fd448cb59-79tpn 0/1 CrashLoopBackOff 1 (13s ago) 20s
backend-fd448cb59-79tpn 1/1 Running 2 (14s ago) 21s
backend-fd448cb59-79tpn 0/1 Error 2 (15s ago) 22s
backend-fd448cb59-5dh2c 0/1 CrashLoopBackOff 2 (22s ago) 43s
backend-fd448cb59-5dh2c 1/1 Running 3 (23s ago) 44s
backend-fd448cb59-5dh2c 0/1 Error 3 (24s ago) 45s
backend-fd448cb59-79tpn 0/1 CrashLoopBackOff 2 (26s ago) 47s
backend-fd448cb59-79tpn 1/1 Running 3 (27s ago) 48s
backend-fd448cb59-79tpn 0/1 Error 3 (28s ago) 49s
backend-fd448cb59-5dh2c 0/1 CrashLoopBackOff 3 (43s ago) 87s
backend-fd448cb59-5dh2c 1/1 Running 4 (44s ago) 88s
backend-fd448cb59-5dh2c 0/1 Error 4 (45s ago) 89s
backend-fd448cb59-79tpn 0/1 CrashLoopBackOff 3 (46s ago) 94s
backend-fd448cb59-79tpn 1/1 Running 4 (47s ago) 95s
backend-fd448cb59-79tpn 0/1 Error 4 (48s ago) 96s

kubectl logs backend-fd448cb59-5dh2c --previous
[2026-12-03 15:10:42 +0000] [1] [INFO] Starting gunicorn 26.2.0
[2026-12-03 15:10:42 +0000] [1] [INFO] Listening at: http://0.0.0.0:5000 (1)
[2026-12-03 15:10:42 +0000] [1] [INFO] Using worker: sync
[2026-12-03 15:10:42 +0000] [1] [ERROR] Unhandled exception in main loop
Traceback (most recent call last):
File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 248, in run
self.manage_workers()
File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 701, in manage_workers
self.spawn_workers()
File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 788, in spawn_workers
self.spawn_worker()
File "/usr/local/lib/python3.12/site-packages/gunicorn/arbiter.py", line 729, in spawn_worker
worker = self.worker_class(self.worker_age, self.pid, self.LISTENERS,
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/base.py", line 66, in **init**
self.tmp = WorkerTmp(cfg)
^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/site-packages/gunicorn/workers/workertmp.py", line 23, in **init**
fd, name = tempfile.mkstemp(prefix="wgunicorn-", dir=fdir)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/tempfile.py", line 404, in mkstemp
prefix, suffix, dir, output_type = \_sanitize_params(prefix, suffix, dir)
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/tempfile.py", line 127, in \_sanitize_params
dir = gettempdir()
^^^^^^^^^^^^
File "/usr/local/lib/python3.12/tempfile.py", line 369, in gettempdir
return \_os.fsdecode(\_gettempdir())
^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/tempfile.py", line 362, in \_gettempdir
tempdir = \_get_default_tempdir()
^^^^^^^^^^^^^^^^^^^^^^
File "/usr/local/lib/python3.12/tempfile.py", line 224, in \_get_default_tempdir
raise FileNotFoundError(\_errno.ENOENT,
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']

Strona w tym czasie nie działała

kubectl exec deploy/backend -- id
uid=999(appuser) gid=999(appuser) groups=999(appuser)

kubectl exec deploy/backend -- touch /etc/test
touch: cannot touch '/etc/test': Read-only file system
command terminated with exit code 1

kubectl exec deploy/backend -- touch /tmp/test

kubectl exec deploy/backend -- grep CapEff /proc/1/status
CapEff: 0000000000000000

kubectl exec deploy/log -- touch /app/test
touch: cannot touch '/app/test': Read-only file system
command terminated with exit code 1

`read_only: true` odpowiada `readOnlyRootFilesystem: true`, `cap_drop: [ALL]` odpowiada `capabilities: drop: ["ALL"]`, `no-new-privileges:true` odpowiada `allowPrivilegeEscalation: false`, a `tmpfs: /tmp` odpowiada `volumeMounts` z `/tmp` i wolumenowi `emptyDir` z `medium: Memory`. Przy zmianie wzoru Poda Deployment robi rolling update i usuwa stare Pody dopiero wtedy, gdy nowe są gotowe. Backend nie ma `readinessProbe`, więc nowy Pod przez kilka sekund był `Running`, Kubernetes uznał go za gotowy i usunął stare Pody, przez co strona przestała działać aż do dodania `/tmp`. `CapEff: 0000000000000000` oznacza, że proces w kontenerze nie ma żadnych uprawnień jądra (capabilities).

zadanie 2

### Sprawdzenie skrótu (przed dodaniem do bazy)

```
'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}
 czas: 0.703410s
```

### Dodanie skrótu do bazy i usunięcie klucza z cache

```
kubectl exec deploy/db -- psql -U breach -d breachdb -c "INSERT INTO leaked_hashes VALUES ('bc45408273d7e1914b741c3407b0b559764f7876');"
INSERT 0 1

kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1
```

### Sprawdzenie po dodaniu

```
'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
 czas: 0.280142s
```

### Usunięcie Poda bazy i sprawdzenie

kubectl delete pod -l app=db
pod "db-99dccd974-z2sfs" deleted from default namespace

kubectl get pods -l app=db -w
NAME READY STATUS RESTARTS AGE
db-99dccd974-85bcf 1/1 Running 0 6s

'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
czas: 0.144862s

### Liczba skrótów w bazie

kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(\*) FROM leaked_hashes;"
count

---

    89

(1 row)

### Logi backendu

kubectl logs -l app=backend --prefix --tail 5
[pod/backend-69db88c886-gxzst/backend] [2026-12-03 15:17:27 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-69db88c886-gxzst/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-gxzst/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-gxzst/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-gxzst/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-nx4fj/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-nx4fj/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-nx4fj/backend] check: hash=bc454... cache=hit
[pod/backend-69db88c886-nx4fj/backend] check: hash=bc454... cache=miss
[pod/backend-69db88c886-nx4fj/backend] check: hash=bc454... cache=hit

### Usunięcie klucza z cache i ostatnie sprawdzenie

kubectl exec deploy/redis -- redis-cli DEL bc45408273d7e1914b741c3407b0b559764f7876
1

'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}
czas: 0.318910s

Po usunięciu Poda bazy backend nadal odpowiadał `true`, bo wynik był zapisany w Redisie (`cache=hit`) i backend nie pytał bazy, dopóki klucz nie wygasł albo nie został usunięty. Baza trzyma dane w `emptyDir`, który żyje tyle co Pod, więc nowy Pod dostał pusty katalog danych i dodany skrót zniknął (`count` = 89). PostgreSQL przy pustym katalogu danych tworzy bazę od nowa i uruchamia skrypty z `/docker-entrypoint-initdb.d`, dlatego `init.sql` wykonał się ponownie i wczytał tylko oryginalną próbkę. W Compose wolumen `pgdata` przetrwałby `docker compose down` i `up` (bez `-v`), więc dodany skrót zostałby w bazie, a `init.sql` by się nie wykonał.

zadanie 3

## 3. Skalowanie i awaria usługi log

### Skalowanie backendu do 3 replik

kubectl scale deployment backend --replicas 3
deployment.apps/backend scaled

kubectl get pods -l app=backend
NAME READY STATUS RESTARTS AGE
backend-69db88c886-gxzst 1/1 Running 0 15m
backend-69db88c886-nx4fj 1/1 Running 0 15m
backend-69db88c886-x48h9 1/1 Running 0 40s

### nslookup backend

kubectl exec deploy/frontend -- nslookup backend
Server: 10.96.0.10
Address: 10.96.0.10:53

\*\* server can't find backend.cluster.local: NXDOMAIN

Name: backend.default.svc.cluster.local
Address: 10.101.252.78

\*\* server can't find backend.svc.cluster.local: NXDOMAIN

\*\* server can't find backend.cluster.local: NXDOMAIN

\*\* server can't find backend.svc.cluster.local: NXDOMAIN

command terminated with exit code 1

### Logi backendu - ruch na trzech Podach

kubectl logs -l app=backend --prefix --tail 5
[pod/backend-69db88c886-x48h9/backend] [2026-12-03 15:32:04 +0000] [8] [INFO] Booting worker with pid: 8
[pod/backend-69db88c886-x48h9/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-x48h9/backend] W bazie jest 89 hashy
[pod/backend-69db88c886-x48h9/backend] check: hash=ff12b... cache=hit
[pod/backend-69db88c886-x48h9/backend] check: hash=5fc62... cache=hit
[pod/backend-69db88c886-gxzst/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-gxzst/backend] check: hash=7c4a8... cache=hit
[pod/backend-69db88c886-gxzst/backend] check: hash=5bcc2... cache=miss
[pod/backend-69db88c886-gxzst/backend] check: hash=5bcc2... cache=hit
[pod/backend-69db88c886-gxzst/backend] check: hash=5fc62... cache=miss
[pod/backend-69db88c886-nx4fj/backend] check: hash=ff12b... cache=miss
[pod/backend-69db88c886-nx4fj/backend] check: hash=c4804... cache=miss
[pod/backend-69db88c886-nx4fj/backend] check: hash=c4804... cache=hit
[pod/backend-69db88c886-nx4fj/backend] check: hash=5fc62... cache=hit
[pod/backend-69db88c886-nx4fj/backend] check: hash=5fc62... cache=hit

### apply i liczba Podów

kubectl apply -f k8s/backend.yaml
deployment.apps/backend configured
service/backend unchanged

kubectl get pods -l app=backend
NAME READY STATUS RESTARTS AGE
backend-69db88c886-gxzst 1/1 Running 0 16m
backend-69db88c886-nx4fj 1/1 Running 0 16m

### Zatrzymanie usługi log i czas odpowiedzi

kubectl scale deployment log --replicas 0
deployment.apps/log scaled

kubectl get pods -l app=log
No resources found in default namespace.

curl -s -w " czas: %{time_total}s\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d "{\"hash\":\"7c4a8d09ca3762af61e59520943dc26494f8941b\"}"
{"found":true}
czas: 0.254450s

kubectl scale deployment log --replicas 1
deployment.apps/log scaled

kubectl get pods -l app=log
NAME READY STATUS RESTARTS AGE
log-67686c447d-47n8r 1/1 Running 0 3s

`nslookup backend` w Kubernetesie zwraca jeden adres (10.101.252.78) - adres Service (ClusterIP), niezależnie od liczby replik, a w Compose przy `--scale backend=3` DNS Dockera zwraca trzy adresy, po jednym dla każdego kontenera. Frontendu nie trzeba było restartować, bo nginx łączy się zawsze z tym samym stałym adresem Service, a Kubernetes sam rozdziela ruch na aktualne Pody z etykietą `app=backend` - w logach widać żądania obsłużone przez trzy różne Pody. `apply` zmienił liczbę replik z powrotem na 2, bo `kubectl scale` zmienia stan pożądany tylko do następnego `apply`, a źródłem prawdy jest manifest w repozytorium (`replicas: 2`). Zatrzymana usługa `log` spowolniła odpowiedź znacznie mniej niż w Compose (0,25 s zamiast ok. 4 s), bo Service `log` dalej istnieje i nazwa `log` nie znika z DNS klastra. Backend od razu dostaje adres, a połączenie do Service bez Podów kończy się szybkim błędem, zamiast kilkusekundowego czekania na DNS jak po `docker compose stop log`.
