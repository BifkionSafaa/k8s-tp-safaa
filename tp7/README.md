# TP 7 - Helm et S?curit?

## Partie A : Helm
- Cr?ation du chart `ensah-app` avec param?trage (replicas, image, storage).
- Fichiers `values-dev.yaml` et `values-prod.yaml` cr??s.
- Commandes : `helm install`, `helm upgrade`, `helm rollback`.

## Partie B : RBAC et S?curit?
- Cr?ation du compte de service `lecteur` avec Role et RoleBinding (limit? au namespace dev).
- Test : `kubectl auth can-i list secrets -n dev --as=...` retourne `no`.
- Durcissement des conteneurs : `runAsNonRoot`, `readOnlyRootFilesystem`, `drop: ["ALL"]`.
- Activation de Pod Security Admission (PSA) sur le namespace prod (restricted).

## Partie C : NetworkPolicies
- Mise en place d'un `default-deny-ingress` dans dev.
- Autorisation : API vers PostgreSQL (port 5432) et Gateway vers API/Frontend.
- Test : le pod "pirate" est bloqu?, mais le trafic via la Gateway (simul? par un pod dans `envoy-gateway-system`) fonctionne.

## R?ponses aux questions
**1. Diff?rences entre Role/RoleBinding et ClusterRole/ClusterRoleBinding ?**
Role/RoleBinding : limit? ? un namespace. ClusterRole/ClusterRoleBinding : port?e globale (cluster).

**2. Pourquoi readOnlyRootFilesystem peut-il casser une application ?**
L'application ne peut plus ?crire dans /tmp ou /var/log. Solution : monter un volume `emptyDir` sur les dossiers n?cessitant des ?critures.

**3. Une NetworkPolicy sans policyTypes: ["Egress"] limite-t-elle les sorties ?**
Non, elle ne limite pas les sorties (tout est autoris? par d?faut). Pour limiter, il faut d?clarer `Egress` et sp?cifier les destinations autoris?es (ex: DNS et PostgreSQL).

## D?fi : values.schema.json
Ajout d'un sch?ma JSON validant que `api.replicas >= 1` et que `api.image.tag` n'est pas vide.
