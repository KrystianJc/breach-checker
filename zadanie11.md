zadanie 1

1.1
docker stats --no-stream --format "{{.Name}} {{.MemUsage}}"
k8s_db_db-9c8d7b548-7xtmb_default_a1e379bc-f70a-47cf-a068-eec300b9bd5c_0 24.43MiB / 2.765GiB
k8s_backend_backend-6486f476f-z5j6c_default_894c4ee8-dd76-4c70-af41-8394ca4f0105_0 70.77MiB / 2.765GiB
k8s_backend_backend-6486f476f-j7r8n_default_a478b90d-dbcc-484b-80e4-94e67db2b193_0 74.23MiB / 2.765GiB
k8s_frontend_frontend-58c86c6476-sdjqk_default_909e1f5b-dc3b-464f-ae5b-01911bee47db_0 8.426MiB / 2.765GiB
k8s_redis_redis-64b9d7575c-8qgm7_default_f64cc660-5a60-435e-976c-3f854bbb43d1_0 13.66MiB / 2.765GiB
k8s_log_log-67686c447d-hqrs2_default_0eb4b798-5b96-443f-8e1b-a87d5431f914_0 41.4MiB / 2.765GiB
1.2
kubectl get pods -l app=log -w
NAME READY STATUS RESTARTS AGE
log-5bd9f9cbfd-c4tnf 0/1 ContainerCreating 0 3s
log-6d6579bc5f-qlxrt 1/1 Running 0 3m32s
log-5bd9f9cbfd-c4tnf 1/1 Running 0 4s
log-6d6579bc5f-qlxrt 1/1 Terminating 0 3m34s
log-6d6579bc5f-qlxrt 1/1 Terminating 0 3m34s
log-5bd9f9cbfd-c4tnf 0/1 OOMKilled 0 10s
log-5bd9f9cbfd-c4tnf 1/1 Running 1 (2s ago) 11s
log-6d6579bc5f-qlxrt 0/1 Completed 0 3m42s
log-6d6579bc5f-qlxrt 0/1 Completed 0 3m43s
log-6d6579bc5f-qlxrt 0/1 Completed 0 3m43s
log-5bd9f9cbfd-c4tnf 0/1 OOMKilled 1 (6s ago) 15s
1.3
kubectl describe pod -l app=log
Last State: Terminated
Reason: OOMKilled
Exit Code: 137
Started: Thu, 10 Dec 2026 16:04:19 +0100
Finished: Thu, 10 Dec 2026 16:04:21 +0100
1.4
'{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":true}
1.5
requests to ile kontener deklaruje na starcie — scheduler szuka węzła z taką ilością wolnych zasobów; limits to górna granica w trakcie działania. Kod wyjścia 137 oznacza proces zabity sygnałem 9 (128 + 9) — tutaj przez OOMKiller jądra po przekroczeniu limitu pamięci. Przekroczenie limitu procesora nie zabija procesu — jest tylko spowalniany (throttling). Strona działała, bo frontend (nginx) i backend nie zależą od loga — log tylko zapisuje zdarzenia, więc jego restarty nie blokują sprawdzania haseł.

zadanie 2
2.1
kubectl describe pod -l app=db
Liveness: tcp-socket :5432 delay=0s timeout=1s period=10s #success=1 #failure=3
Readiness: exec [sh -c pg_isready -h localhost -U "$POSTGRES_USER" -d "$POSTGRES_DB"] delay=0s timeout=3s period=5s #success=1 #failure=3
2.2

> kubectl get pods -w
> NAME READY STATUS RESTARTS AGE
> backend-588998678b-74fjk 0/1 Running 0 6s
> backend-588998678b-fxdb2 1/1 Terminating 0 10m
> backend-588998678b-lkqd6 0/1 Completed 0 10m
> backend-588998678b-zg59t 0/1 Running 0 6s
> db-6848dd7d6b-8pqpx 0/1 Running 0 6s
> frontend-87b8cd8f4-5mhjj 1/1 Running 0 5s
> log-5f4b4957f-knskb 0/1 ContainerCreating 0 5s
> redis-68fd9446d-mnpgg 0/1 ContainerCreating 0 4s
> backend-588998678b-fxdb2 0/1 Completed 0 10m
> redis-68fd9446d-mnpgg 1/1 Running 0 5s
> log-5f4b4957f-knskb 0/1 Running 0 6s
> backend-588998678b-fxdb2 0/1 Completed 0 10m
> backend-588998678b-lkqd6 0/1 Completed 0 10m
> backend-588998678b-lkqd6 0/1 Completed 0 10m
> backend-588998678b-lkqd6 0/1 Completed 0 10m
> backend-588998678b-fxdb2 0/1 Completed 0 10m
> backend-588998678b-fxdb2 0/1 Completed 0 10m
> log-5f4b4957f-knskb 1/1 Running 0 14s
> log-5f4b4957f-knskb 1/1 Running 0 14s
> backend-588998678b-zg59t 0/1 Error 0 16s
> backend-588998678b-74fjk 0/1 Error 0 16s
> backend-588998678b-zg59t 0/1 Running 1 (2s ago) 17s
> backend-588998678b-74fjk 0/1 Running 1 (1s ago) 17s
> backend-588998678b-zg59t 0/1 Error 1 (10s ago) 25s
> backend-588998678b-74fjk 0/1 Error 1 (9s ago) 25s
> db-6848dd7d6b-8pqpx 1/1 Running 0 28s
> db-6848dd7d6b-8pqpx 1/1 Running 0 28s
> backend-588998678b-74fjk 0/1 CrashLoopBackOff 1 (7s ago) 31s
> backend-588998678b-zg59t 0/1 CrashLoopBackOff 1 (7s ago) 31s
> backend-588998678b-74fjk 0/1 Running 2 (13s ago) 37s
> backend-588998678b-zg59t 0/1 Running 2 (13s ago) 37s
> 2.3
> kubectl exec deploy/db -- psql -U breach -d breachdb -c "SELECT count(\*) FROM leaked_hashes;"

count

    89

(1 row)
'{"hash":"bc45408273d7e1914b741c3407b0b559764f7876"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-'
{"found":false}
2.4
Backend był restartowany, mimo że baza ma sondę readiness, bo readiness bazy wpływa tylko na to, czy Service db kieruje do niej ruch — nie wstrzymuje startu backendu. Backend rusza od razu, a jego sonda liveness (TCP 5000) nie przechodzi, dopóki aplikacja nie połączy się z bazą, więc kubelet go restartuje aż baza będzie gotowa. Dane dodane na zajęciach zniknęły, bo kubectl delete -f k8s/ usuwa też PVC pgdata, a klasa hostpath ma politykę Delete — razem z PVC znika wolumen i dane; init.sql odtworzył tylko próbkę 89 skrótów. Można je ochronić dwoma sposobami: trzymać PVC w osobnym pliku i nie usuwać go razem z resztą (kubectl delete -f k8s/ --ignore-not-found bez pliku PVC, albo usuwać pojedyncze obiekty), lub ustawić PV politykę Retain zamiast Delete.

zadanie 3
3.1
Przed restartem:
kubectl exec deploy/backend -- printenv LOG_URL
http://log:5001/log
Po restarcie:
kubectl exec deploy/backend -- printenv LOG_URL
http://log:5999/log
3.2
'{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}' | curl.exe -s -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '@-' -w " czas: %{time_total}s\n"
{"found":true}
 czas: 1.345408s
kubectl logs deploy/backend
log: usługa niedostępna - odpowiadam bez zapisu próby

3.3
Po apply ConfigMap backend nadal miał starą wartość, bo zmienne środowiskowe (envFrom) są wstrzykiwane raz, przy starcie kontenera — zmiana ConfigMap nie dociera do już działających Podów. rollout restart nie zmienia obrazu ani pliku; tworzy nowy ReplicaSet (nową rewizję) z tym samym wzorem Poda, więc nowe Pody startują od zera i dopiero one odczytują aktualny ConfigMap. Odpowiedź trwała około sekundy dłużej, bo backend przy sprawdzeniu próbował wysłać log pod log:5999, gdzie nikt nie nasłuchuje, i czekał na timeout połączenia (timeout=1s) zanim zwrócił wynik.
