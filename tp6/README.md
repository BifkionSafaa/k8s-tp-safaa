\# TP 6 Kubernetes : Application 3-tiers prête pour la production



\## Environnement

\- Windows, PowerShell, Docker Desktop ; cluster kind `tp-k8s` (1 control-plane + 2 workers, Kubernetes v1.37.0)

\- Namespace `dev` (PostgreSQL et Secret `db-cred` repris du TP 5)

\- Envoy Gateway v1.10.0 (Helm), metrics-server v0.9.1



\## Partie A : image de l'API

API Flask (`api/app.py`) avec trois routes : `/api/health` (santé), `/api/visites` (compteur stocké dans PostgreSQL, renvoie aussi le nom du Pod) et `/api/cpu` (calcul lourd pour tester l'autoscaling). L'image `ensah/api:1.0` (Python 3.12-slim, servie par \*\*gunicorn\*\*, exécutée en non-root avec `USER 1000`) a été construite avec `docker build` puis chargée dans les trois nœuds avec `kind load docker-image`, sans registre.



Gunicorn est utilisé à la place du serveur intégré de Flask : celui-ci est un serveur de développement, non durci et sans supervision de processus, donc inadapté à la production.



\## Partie B : déploiement

`api.yaml` : Deployment de 2 réplicas (`imagePullPolicy: IfNotPresent`, `envFrom` sur le Secret `db-cred`, `DB\_HOST=postgres`), avec `requests` (100m / 128Mi), `limits` (500m / 256Mi), une readiness probe (toutes les 5 s) et une liveness probe (délai 10 s, période 10 s) sur `/api/health`, plus un Service `api` (port 8000).

`frontend.yaml` : nginx avec une ConfigMap `frontend-config` (`index.html` qui appelle `fetch('/api/visites')`) et un Service `frontend` (port 80).



Les appels à `/api/visites` renvoient un compteur croissant, partagé par les deux Pods car il est stocké dans PostgreSQL. Au démarrage, la readiness a brièvement échoué (`connection refused`, gunicorn n'écoutait pas encore), puis les Pods sont passés en `1/1`.



\## Partie C : Gateway API

Envoy Gateway installé avec Helm (`--version v1.10.0`). `gateway.yaml` crée une GatewayClass `eg`, une Gateway `eg` (HTTP, port 80) et une HTTPRoute `app` : `/api` vers le Service `api`, `/` vers `frontend`. La GatewayClass est `Accepted` et la route est `Accepted` / `ResolvedRefs`. La Gateway reste `Programmed: False` (`AddressNotAssigned`) car kind n'a pas de load balancer pour attribuer une adresse : l'accès se fait par `kubectl port-forward` sur le port 8888. La page `http://localhost:8888` affiche le Pod et le nombre de visites.



\## Partie D : autoscaling horizontal

metrics-server est resté `0/1` après l'installation : le scrape des nœuds échouait avec `x509: cannot validate certificate ... doesn't contain any IP SANs` (certificats auto-signés des kubelets de kind). L'option `--kubelet-insecure-tls` a été ajoutée par `kubectl patch` (acceptable en local, à éviter en production), puis `kubectl top nodes` a fonctionné.



HPA créé avec `kubectl autoscale deployment api --cpu-percent=50 --min=2 --max=8`. Au repos : `cpu: 1%/50%`, 2 réplicas. Pendant la charge (Pod `busybox` qui appelle `/api/cpu` en boucle), `TARGETS` est monté à `<X>%/50%` et `REPLICAS` est passé de 2 à `<N>`.



\*\*Capture de `kubectl get hpa` pendant la charge :\*\*



!\[HPA pendant la charge](captures/hpa-charge.png)



\## Défi : déploiement canary

Une version `ensah/api:2.0` (réponse enrichie avec `version` et `message`) a été déployée dans un Deployment `api-v2` séparé (label `app: api-v2`, Service `api-v2`). La HTTPRoute répartit le trafic de `/api` avec des `backendRefs` pondérés : `weight: 90` pour `api` (v1) et `weight: 10` pour `api-v2` (v2). Sur 100 requêtes : \*\*91 réponses v1 et 9 réponses v2\*\*. Pour revenir en arrière, il suffit de remettre le poids de la v2 à 0.



\## Réponses aux questions



\*\*1. Différence entre readiness et liveness ? Que se passe-t-il si la base est arrêtée ?\*\*

La \*readiness probe\* décide si un Pod peut recevoir du trafic : en cas d'échec, le Pod est retiré du Service, mais il n'est pas redémarré. La \*liveness probe\* décide si le conteneur est vivant : après 3 échecs consécutifs, kubelet le redémarre.

Avec `kubectl scale sts postgres --replicas=0`, `/api/health` répond toujours `ok`, car cette route ne contacte pas la base. Les deux probes réussissent donc : les Pods `api` restent `1/1 Running`, sans redémarrage, et restent dans le Service. En revanche, `/api/visites` renvoie une erreur 500 (`failed to resolve host 'postgres'` : le Service headless n'a plus de Pod, donc plus d'adresse). Quand la base revient, l'API refonctionne sans intervention et le compteur reprend. Pour que la readiness détecte la panne de la base, il faudrait un endpoint de santé qui teste la connexion.



\*\*2. Que se passe-t-il si un conteneur dépasse sa limite mémoire ? Et sa limite CPU ?\*\*

Au-delà de `limits.memory`, le conteneur est tué par le noyau (statut `OOMKilled`, code de sortie 137) puis redémarré par kubelet selon sa `restartPolicy`. Au-delà de `limits.cpu`, le conteneur n'est \*\*pas tué\*\* : il est simplement bridé (\*throttling\*), donc plus lent. La mémoire n'est pas compressible, le CPU l'est.



\*\*3. Pourquoi l'HPA ne fonctionne-t-il pas sans `requests.cpu` ?\*\*

L'HPA calcule l'utilisation comme un \*\*pourcentage de `requests.cpu`\*\* (ici 50 % de 100m, soit 50m par Pod). Sans `requests.cpu`, il n'y a pas de valeur de référence : le pourcentage n'est pas calculable, la cible reste `<unknown>` et aucune décision de mise à l'échelle n'est prise.



\*\*4. Quels avantages la Gateway API apporte-t-elle par rapport à l'Ingress ?\*\*

\- \*\*Séparation des rôles\*\* : la \*GatewayClass\* (fournisseur d'infrastructure) décrit l'implémentation, la \*Gateway\* (administrateur du cluster) décrit le point d'entrée (ports, protocoles), et les \*HTTPRoute\* (équipes applicatives) décrivent le routage de chaque application. Avec l'Ingress, tout est mélangé dans une seule ressource.

\- \*\*Plus expressive et portable\*\* : le routage par poids (canary, comme dans ce TP), par en-tête ou par méthode est natif, alors que l'Ingress dépend d'annotations propres à chaque contrôleur.

\- \*\*Plus de protocoles\*\* (gRPC, TCP, TLS) et un partage entre namespaces maîtrisé (ReferenceGrant).

\- C'est le successeur recommandé de l'Ingress, dont le contrôleur ingress-nginx n'est plus maintenu depuis mars 2026.



\## Fichiers du TP

`api/app.py`, `api/Dockerfile`, `api.yaml`, `frontend.yaml`, `gateway.yaml`, `api-v2/`, `api-v2.yaml`, `httproute-canary.yaml`, `metrics-server-patch.json`. Le Secret `db-cred` est volontairement exclu du dépôt.

