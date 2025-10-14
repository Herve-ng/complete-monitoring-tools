# 📖 Documentation Complète - Blackbox Exporter

## 📌 Table des matières

1. [Qu'est-ce que Blackbox Exporter ?](#quest-ce-que-blackbox-exporter-)
2. [Architecture du système](#architecture-du-système)
3. [Les différents types de surveillance](#les-différents-types-de-surveillance)
4. [Configuration des modules](#configuration-des-modules)
5. [Configuration de Prometheus](#configuration-de-prometheus)
6. [Exemples concrets](#exemples-concrets)
7. [Métriques disponibles](#métriques-disponibles)
8. [Alertes recommandées](#alertes-recommandées)
9. [Dépannage](#dépannage)
10. [Bonnes pratiques](#bonnes-pratiques)

---

## Qu'est-ce que Blackbox Exporter ?

**Blackbox Exporter** est un outil de monitoring qui teste vos services **depuis l'extérieur**, comme le ferait un utilisateur réel.

### 🎯 À quoi ça sert ?

- ✅ Vérifier si vos sites web sont accessibles
- ✅ Tester si vos API retournent les bonnes réponses
- ✅ Surveiller l'expiration des certificats SSL
- ✅ Vérifier que vos services (MySQL, Redis, etc.) répondent
- ✅ Mesurer les temps de réponse et la latence
- ✅ Recevoir des alertes si un service tombe

### 💡 Cas d'usage

| Scénario | Solution Blackbox |
|----------|-------------------|
| "Mon site est-il accessible ?" | HTTP/HTTPS probe |
| "Mon certificat SSL va-t-il expirer ?" | HTTPS probe + alertes |
| "MySQL répond-il sur le port 3306 ?" | TCP probe |
| "Mon serveur est-il vivant ?" | ICMP probe (ping) |
| "Mon API retourne-t-elle un 200 ?" | HTTP probe |

---

## Architecture du système

```
┌─────────────────────────────────────────────────────────────────┐
│                    VPS A - Serveur de Monitoring                │
│                                                                 │
│  ┌──────────────┐      ┌──────────────┐      ┌──────────────┐ │
│  │  Prometheus  │─────▶│   Blackbox   │─────▶│   Grafana    │ │
│  │              │      │   Exporter   │      │  (Tableau    │ │
│  │ Collecte les │      │   Teste les  │      │  de bord)    │ │
│  │  métriques   │      │   services   │      │              │ │
│  └──────────────┘      └──────┬───────┘      └──────────────┘ │
│                                │                                │
└────────────────────────────────┼────────────────────────────────┘
                                 │
                                 │ Teste via Internet
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    VPS B - Serveur Distant                      │
│                                                                 │
│  🌐 https://mon-site.com         (port 443 - HTTPS)            │
│  🌐 http://mon-api.com:3000      (port 3000 - API)             │
│  💾 MySQL                         (port 3306)                   │
│  💾 PostgreSQL                    (port 5432)                   │
│  🔴 Redis                         (port 6379)                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Fonctionnement

1. **Prometheus** demande à **Blackbox** de tester une cible
2. **Blackbox** effectue le test (HTTP, TCP, ICMP, etc.)
3. **Blackbox** retourne les résultats à **Prometheus**
4. **Prometheus** stocke les métriques
5. **Grafana** affiche les données
6. **AlertManager** envoie des notifications si problème

---

## Les différents types de surveillance

### 🌐 1. HTTP/HTTPS - Sites web et API

**Ce qui est testé :**
- ✅ Le port est ouvert (80 ou 443)
- ✅ Un serveur web répond
- ✅ Code HTTP retourné (200, 404, 500, etc.)
- ✅ Contenu de la page accessible
- ✅ Certificat SSL valide (pour HTTPS)
- ✅ Temps de réponse
- ✅ Redirections suivies

**Quand utiliser :**
- Sites web publics
- API REST
- Applications web
- Tout service avec interface HTTP/HTTPS

**Exemple :**
```yaml
- targets:
  - https://mon-site.com
  - http://123.45.67.89:3000
  - https://api.mon-domaine.com/health
```

---

### 🔌 2. TCP - Services et ports

**Ce qui est testé :**
- ✅ Le port est ouvert
- ✅ Le service accepte des connexions TCP
- ✅ Temps de connexion
- ❌ Ne vérifie PAS le contenu
- ❌ Ne vérifie PAS si le service fonctionne vraiment

**Quand utiliser :**
- Bases de données (MySQL, PostgreSQL, MongoDB)
- Cache (Redis, Memcached)
- Services sans interface HTTP
- Vérification de ports spécifiques

**Exemple :**
```yaml
- targets:
  - 123.45.67.89:3306      # MySQL
  - 123.45.67.89:5432      # PostgreSQL
  - 123.45.67.89:6379      # Redis
  - 123.45.67.89:22        # SSH
```

---

### 🏓 3. ICMP - Ping du serveur

**Ce qui est testé :**
- ✅ Le serveur répond au ping
- ✅ Latence réseau
- ✅ Perte de paquets
- ❌ Ne vérifie PAS les services

**Quand utiliser :**
- Vérifier que le serveur est allumé
- Mesurer la latence réseau
- Détecter les pannes complètes du serveur

**Exemple :**
```yaml
- targets:
  - 123.45.67.89           # VPS distant
  - 8.8.8.8                # Google DNS
```

---

### 🌍 4. DNS - Résolution de noms de domaine

**Ce qui est testé :**
- ✅ Le domaine se résout en IP
- ✅ Les enregistrements DNS sont corrects
- ✅ Temps de résolution

**Quand utiliser :**
- Vérifier la configuration DNS
- Surveiller les enregistrements MX (emails)
- Détecter les problèmes DNS

**Exemple :**
```yaml
- targets:
  - google.com
  - mon-domaine.com
```

---

## Configuration des modules

Le fichier **`blackbox/blackbox.yml`** contient les modules de test.

### Module : `http_2xx`

Teste les sites HTTP/HTTPS qui retournent un code 2xx (200, 201, etc.).

```yaml
http_2xx:
  prober: http                    # Type de test : HTTP
  timeout: 5s                     # Timeout après 5 secondes
  http:
    valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
    valid_status_codes: []        # [] = accepte tous les codes 2xx
    method: GET                   # Méthode HTTP utilisée
    preferred_ip_protocol: "ip4"  # Utilise IPv4
    follow_redirects: true        # Suit les redirections (301, 302)
    fail_if_ssl: false           # N'échoue pas si HTTPS
    fail_if_not_ssl: false       # N'échoue pas si HTTP simple
```

**Usage :** Sites web standards, API REST

---

### Module : `https_2xx`

Teste UNIQUEMENT les sites HTTPS avec certificat SSL **valide**.

```yaml
https_2xx:
  prober: http
  timeout: 5s
  http:
    valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
    valid_status_codes: []
    method: GET
    preferred_ip_protocol: "ip4"
    follow_redirects: true
    fail_if_ssl: false
    fail_if_not_ssl: true         # ⚠️ ÉCHOUE si pas HTTPS
    tls_config:
      insecure_skip_verify: false # ⚠️ Vérifie le certificat SSL
```

**Usage :** Sites en production avec SSL obligatoire

---

### Module : `https_insecure`

Teste les sites HTTPS même avec certificat **expiré ou auto-signé**.

```yaml
https_insecure:
  prober: http
  timeout: 5s
  http:
    valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
    method: GET
    preferred_ip_protocol: "ip4"
    follow_redirects: true
    fail_if_not_ssl: true
    tls_config:
      insecure_skip_verify: true  # ⚠️ Ignore les erreurs SSL
```

**Usage :** Environnements de développement, certificats auto-signés

---

### Module : `http_post_2xx`

Teste avec une requête POST au lieu de GET.

```yaml
http_post_2xx:
  prober: http
  timeout: 5s
  http:
    valid_http_versions: ["HTTP/1.1", "HTTP/2.0"]
    method: POST                  # ⚠️ Méthode POST
    preferred_ip_protocol: "ip4"
```

**Usage :** API qui n'acceptent que POST, webhooks

---

### Module : `http_401`

Vérifie qu'une page protégée retourne bien un code 401 (Unauthorized).

```yaml
http_401:
  prober: http
  timeout: 5s
  http:
    valid_status_codes: [401]     # ⚠️ Attend spécifiquement 401
    method: GET
    preferred_ip_protocol: "ip4"
```

**Usage :** Vérifier que la protection fonctionne sur `/admin`

---

### Module : `tcp_connect`

Teste la connexion TCP sur un port.

```yaml
tcp_connect:
  prober: tcp                     # ⚠️ Type : TCP
  timeout: 5s
  tcp:
    preferred_ip_protocol: "ip4"
```

**Usage :** MySQL, PostgreSQL, Redis, MongoDB, SSH

---

### Module : `icmp`

Teste le ping (ICMP).

```yaml
icmp:
  prober: icmp                    # ⚠️ Type : ICMP
  timeout: 5s
  icmp:
    preferred_ip_protocol: "ip4"
```

**Usage :** Ping des serveurs

⚠️ **Note :** Peut nécessiter `cap_add: [NET_RAW]` dans Docker

---

### Module : `dns_query`

Teste la résolution DNS.

```yaml
dns_query:
  prober: dns
  timeout: 5s
  dns:
    preferred_ip_protocol: "ip4"
    query_name: "google.com"      # Domaine à résoudre
    query_type: "A"               # Type A = IPv4
```

**Usage :** Vérifier que les DNS fonctionnent

---

## Configuration de Prometheus

Le fichier **`prometheus/prometheus.yml`** configure les cibles à surveiller.

### Anatomie d'un job Blackbox

```yaml
- job_name: 'blackbox-http'           # Nom du job
  metrics_path: /probe                # ⚠️ Obligatoire pour Blackbox
  params:
    module: [http_2xx]                # Module à utiliser
  static_configs:
    - targets:
      - https://mon-site.com          # Cibles à tester
      - http://123.45.67.89:3000
  relabel_configs:                    # ⚠️ Configuration obligatoire
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115      # Adresse de Blackbox
```

### Explication du `relabel_configs`

C'est la **partie magique** qui fait fonctionner Blackbox :

1. `__address__` contient initialement la cible (ex: `https://mon-site.com`)
2. On copie cette valeur dans `__param_target` (paramètre passé à Blackbox)
3. On met la cible dans le label `instance` (pour l'affichage)
4. On remplace `__address__` par l'adresse de Blackbox (`blackbox:9115`)

**Résultat :** Prometheus appelle `http://blackbox:9115/probe?target=https://mon-site.com&module=http_2xx`

---

## Exemples concrets

### Exemple 1 : Blog WordPress

**Infrastructure :**
- Site : `https://mon-blog.com`
- Admin : `https://mon-blog.com/wp-admin`
- MySQL : port 3306
- Serveur VPS : `123.45.67.89`

**Configuration :**

```yaml
# Surveillance HTTP
- job_name: 'blackbox-http'
  metrics_path: /probe
  params:
    module: [https_2xx]
  static_configs:
    - targets:
      - https://mon-blog.com
      - https://mon-blog.com/wp-admin
      - https://mon-blog.com/wp-login.php
      labels:
        projet: 'blog'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115

# Surveillance MySQL
- job_name: 'blackbox-tcp'
  metrics_path: /probe
  params:
    module: [tcp_connect]
  static_configs:
    - targets:
      - 123.45.67.89:3306
      labels:
        projet: 'blog'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115

# Ping du serveur
- job_name: 'blackbox-icmp'
  metrics_path: /probe
  params:
    module: [icmp]
  static_configs:
    - targets:
      - 123.45.67.89
      labels:
        projet: 'blog'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115
```

---

### Exemple 2 : Application Node.js + PostgreSQL + Redis

**Infrastructure :**
- Frontend React : `http://app.com`
- API Node.js : `http://app.com/api`
- PostgreSQL : port 5432
- Redis : port 6379
- Serveur : `45.67.89.100`

**Configuration :**

```yaml
# Sites web
- job_name: 'blackbox-http-app'
  metrics_path: /probe
  params:
    module: [http_2xx]
  static_configs:
    - targets:
      - http://app.com
      - http://app.com/api/health
      - http://app.com/api/status
      labels:
        projet: 'nodejs-app'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115

# Services backend
- job_name: 'blackbox-tcp-app'
  metrics_path: /probe
  params:
    module: [tcp_connect]
  static_configs:
    - targets:
      - 45.67.89.100:5432    # PostgreSQL
      - 45.67.89.100:6379    # Redis
      - 45.67.89.100:22      # SSH
      labels:
        projet: 'nodejs-app'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115
```

---

### Exemple 3 : E-commerce complet

**Infrastructure :**
- Site : `https://boutique.com`
- API : `https://api.boutique.com`
- Admin : `https://admin.boutique.com`
- MySQL : port 3306
- Redis : port 6379
- Elasticsearch : port 9200

**Configuration :**

```yaml
# Frontend et API
- job_name: 'blackbox-ecommerce'
  metrics_path: /probe
  params:
    module: [https_2xx]
  static_configs:
    - targets:
      - https://boutique.com
      - https://boutique.com/produits
      - https://boutique.com/panier
      - https://api.boutique.com/health
      - https://admin.boutique.com
      labels:
        projet: 'ecommerce'
        criticite: 'haute'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115

# Services critiques
- job_name: 'blackbox-ecommerce-services'
  metrics_path: /probe
  params:
    module: [tcp_connect]
  static_configs:
    - targets:
      - 123.45.67.89:3306     # MySQL (commandes)
      - 123.45.67.89:6379     # Redis (sessions)
      - 123.45.67.89:9200     # Elasticsearch (recherche)
      labels:
        projet: 'ecommerce'
        criticite: 'haute'
  relabel_configs:
    - source_labels: [__address__]
      target_label: __param_target
    - source_labels: [__param_target]
      target_label: instance
    - target_label: __address__
      replacement: blackbox:9115
```

---

## Métriques disponibles

### Métriques universelles

| Métrique | Description | Valeurs |
|----------|-------------|---------|
| `probe_success` | Le test a-t-il réussi ? | `1` = UP, `0` = DOWN |
| `probe_duration_seconds` | Durée totale du test | Secondes |

### Métriques HTTP/HTTPS

| Métrique | Description |
|----------|-------------|
| `probe_http_status_code` | Code HTTP retourné (200, 404, 500, etc.) |
| `probe_http_duration_seconds` | Temps de réponse HTTP total |
| `probe_http_content_length` | Taille du contenu en octets |
| `probe_http_redirects` | Nombre de redirections suivies |
| `probe_http_ssl` | Le site utilise-t-il SSL ? (1 ou 0) |
| `probe_ssl_earliest_cert_expiry` | Timestamp d'expiration du certificat SSL |
| `probe_http_version` | Version HTTP utilisée (1.1, 2.0) |

### Métriques TCP

| Métrique | Description |
|----------|-------------|
| `probe_ip_protocol` | Protocole IP utilisé (4 ou 6) |
| `probe_ip_addr_hash` | Hash de l'IP du serveur |

### Métriques ICMP

| Métrique | Description |
|----------|-------------|
| `probe_icmp_duration_seconds` | Temps de réponse du ping |
| `probe_icmp_reply_hop_limit` | TTL du paquet retourné |

### Métriques DNS

| Métrique | Description |
|----------|-------------|
| `probe_dns_lookup_time_seconds` | Temps de résolution DNS |
| `probe_dns_answer_rrs` | Nombre d'enregistrements DNS retournés |

---

## Requêtes Prometheus utiles

### Vérifier quels sites sont UP/DOWN

```promql
probe_success
```

Résultat : `1` = UP, `0` = DOWN

---

### Temps de réponse des sites web

```promql
probe_http_duration_seconds
```

---

### Sites avec temps de réponse > 2 secondes

```promql
probe_http_duration_seconds > 2
```

---

### Codes HTTP retournés

```promql
probe_http_status_code
```

---

### Sites qui ne retournent pas 200

```promql
probe_http_status_code != 200
```

---

### Certificats SSL expirant dans moins de 30 jours

```promql
(probe_ssl_earliest_cert_expiry - time()) / 86400 < 30
```

---

### Latence moyenne sur 5 minutes

```promql
avg_over_time(probe_http_duration_seconds[5m])
```

---

### Taux de disponibilité sur 24h (en %)

```promql
avg_over_time(probe_success[24h]) * 100
```

---

### Nombre de sites DOWN

```promql
count(probe_success == 0)
```

---

## Alertes recommandées

Ajoutez ces règles dans **`prometheus/alert.rules`** :

```yaml
groups:
- name: blackbox_alerts
  interval: 30s
  rules:

  # ============================================
  # ALERTES CRITIQUES
  # ============================================

  # Site web inaccessible
  - alert: SiteDown
    expr: probe_success == 0
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "🔴 URGENT : Site inaccessible {{ $labels.instance }}"
      description: |
        Le site {{ $labels.instance }} ne répond pas depuis 2 minutes.
        Vérifiez immédiatement l'état du serveur.

  # Code HTTP anormal
  - alert: HTTPStatusNotOK
    expr: probe_http_status_code != 200
    for: 2m
    labels:
      severity: warning
    annotations:
      summary: "⚠️ Code HTTP anormal : {{ $labels.instance }}"
      description: |
        {{ $labels.instance }} retourne le code {{ $value }} au lieu de 200.

  # Certificat SSL expire dans moins de 7 jours
  - alert: SSLCertExpiringSoon
    expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 7
    for: 1h
    labels:
      severity: critical
    annotations:
      summary: "🔴 Certificat SSL expire bientôt : {{ $labels.instance }}"
      description: |
        Le certificat SSL de {{ $labels.instance }} expire dans {{ $value }} jours.
        Renouvelez-le immédiatement !

  # Certificat SSL expiré
  - alert: SSLCertExpired
    expr: (probe_ssl_earliest_cert_expiry - time()) < 0
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "🔴 CRITIQUE : Certificat SSL EXPIRÉ : {{ $labels.instance }}"
      description: |
        Le certificat SSL de {{ $labels.instance }} est EXPIRÉ !

  # Serveur ne répond plus au ping
  - alert: ServerUnreachable
    expr: probe_success{job="blackbox-icmp"} == 0
    for: 1m
    labels:
      severity: critical
    annotations:
      summary: "🔴 Serveur injoignable : {{ $labels.instance }}"
      description: |
        Le serveur {{ $labels.instance }} ne répond plus au ping.

  # Service TCP inaccessible
  - alert: TCPServiceDown
    expr: probe_success{job="blackbox-tcp"} == 0
    for: 2m
    labels:
      severity: critical
    annotations:
      summary: "🔴 Service inaccessible : {{ $labels.instance }}"
      description: |
        Le service TCP sur {{ $labels.instance }} ne répond plus.

  # ============================================
  # ALERTES WARNING (Performance)
  # ============================================

  # Site lent (> 5 secondes)
  - alert: SiteSlow
    expr: probe_http_duration_seconds > 5
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "⚠️ Site lent : {{ $labels.instance }}"
      description: |
        {{ $labels.instance }} répond en {{ $value }}s (> 5s).
        Optimisation recommandée.

  # Taux de disponibilité < 99% sur 24h
  - alert: LowAvailability
    expr: avg_over_time(probe_success[24h]) < 0.99
    for: 1h
    labels:
      severity: warning
    annotations:
      summary: "⚠️ Disponibilité faible : {{ $labels.instance }}"
      description: |
        {{ $labels.instance }} a une disponibilité de {{ $value | humanizePercentage }} sur 24h.
        Objectif : 99%

  # Certificat SSL expire dans moins de 30 jours
  - alert: SSLCertExpiringIn30Days
    expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 30
    for: 1h
    labels:
      severity: warning
    annotations:
      summary: "⚠️ Certificat SSL expire dans 30 jours : {{ $labels.instance }}"
      description: |
        Le certificat de {{ $labels.instance }} expire dans {{ $value }} jours.
        Prévoyez le renouvellement.
```

---

## Dépannage

### ❌ Problème : `context deadline exceeded`

**Symptôme :** Le test échoue avec ce message.

**Causes possibles :**
- Le site est trop lent
- Le site est inaccessible
- Timeout trop court

**Solution :**

Dans `blackbox/blackbox.yml`, augmentez le timeout :

```yaml
http_2xx:
  timeout: 10s    # Au lieu de 5s
```

Puis redémarrez :
```bash
docker-compose restart blackbox
```

---

### ❌ Problème : ICMP ne fonctionne pas

**Symptôme :** `probe_success{job="blackbox-icmp"} = 0`

**Cause :** Manque de permissions réseau dans Docker.

**Solution :**

Dans `docker-compose.yml`, ajoutez la capability :

```yaml
blackbox:
  image: prom/blackbox-exporter:v0.25.0
  cap_add:
    - NET_RAW              # ← Ajoutez cette ligne
  volumes:
    - ./blackbox:/etc/blackbox
  ...
```

Puis :
```bash
docker-compose up -d blackbox
```

---

### ❌ Problème : Certificat SSL auto-signé

**Symptôme :** Le test échoue sur un site avec certificat non valide.

**Solution :**

Utilisez le module `https_insecure` dans `prometheus.yml` :

```yaml
- job_name: 'blackbox-https'
  params:
    module: [https_insecure]    # Au lieu de https_2xx
```

---

### ❌ Problème : "no targets found"

**Symptôme :** Aucune cible n'apparaît dans Prometheus.

**Causes :**
- Liste des targets vide ou commentée
- Erreur de syntaxe YAML

**Solution :**

Vérifiez dans `prometheus.yml` que vos targets sont bien décommentées :

```yaml
static_configs:
  - targets:
    - https://mon-site.com    # ✅ Décommenté
    # - https://autre.com     # ❌ Encore commenté
```

---

### ❌ Problème : Blackbox ne démarre pas

**Symptôme :** `docker-compose ps` montre blackbox en état "Exit"

**Solution :**

Vérifiez les logs :
```bash
docker-compose logs blackbox
```

Souvent, c'est une erreur de syntaxe dans `blackbox.yml`.

Validez votre YAML :
```bash
docker-compose config
```

---

## Bonnes pratiques

### 1. Utilisez des labels pour organiser

```yaml
static_configs:
  - targets:
    - https://mon-site.com
    labels:
      projet: 'blog'
      environnement: 'production'
      criticite: 'haute'
```

Permet de filtrer dans Grafana :
```promql
probe_success{projet="blog", environnement="production"}
```

---

### 2. Testez plusieurs pages importantes

Ne testez pas que la page d'accueil !

```yaml
- targets:
  - https://mon-site.com              # Accueil
  - https://mon-site.com/login        # Login
  - https://mon-site.com/api/health   # API
  - https://mon-site.com/checkout     # Paiement
```

---

### 3. Séparez les jobs par type

Créez des jobs distincts pour chaque type de surveillance :

```yaml
- job_name: 'blackbox-http-production'
  params:
    module: [https_2xx]
  ...

- job_name: 'blackbox-http-dev'
  params:
    module: [https_insecure]    # Certificats auto-signés OK
  ...

- job_name: 'blackbox-tcp-databases'
  params:
    module: [tcp_connect]
  ...
```

---

### 4. Adaptez les intervalles de scraping

Pour les sites critiques, réduisez l'intervalle :

```yaml
- job_name: 'blackbox-http-critical'
  scrape_interval: 15s          # Toutes les 15 secondes
  params:
    module: [https_2xx]
  static_configs:
    - targets:
      - https://api-production.com
```

Pour les sites secondaires, augmentez-le :

```yaml
- job_name: 'blackbox-http-secondary'
  scrape_interval: 60s          # Toutes les 60 secondes
```

---

### 5. Surveillez l'expiration SSL

Ajoutez toujours une alerte pour les certificats :

```yaml
- alert: SSLCertExpiringSoon
  expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 15
  for: 1h
```

---

### 6. Testez depuis plusieurs localisations

Si possible, déployez Blackbox sur plusieurs VPS dans différentes régions pour détecter les problèmes régionaux.

---

### 7. Documentez vos cibles

Ajoutez des commentaires dans `prometheus.yml` :

```yaml
- targets:
  - https://mon-site.com              # Site principal
  - https://api.mon-site.com/v1       # API v1 (deprecated)
  - https://api.mon-site.com/v2       # API v2 (active)
  - 123.45.67.89:3306                 # MySQL principal
  - 123.45.67.89:3307                 # MySQL replica (lecture)
```

---

### 8. Utilisez des endpoints de santé

Créez des endpoints `/health` ou `/status` dans vos applications :

```yaml
- targets:
  - https://mon-api.com/health        # Retourne {"status": "ok"}
  - https://mon-api.com/status        # Retourne les détails
```

---

### 9. Surveillez les temps de réponse

Créez des alertes sur la performance :

```yaml
- alert: APISlow
  expr: probe_http_duration_seconds{instance=~".*api.*"} > 2
  for: 5m
```

---

### 10. Sauvegardez votre configuration

Versionnez vos fichiers de configuration avec Git :

```bash
git add prometheus/prometheus.yml blackbox/blackbox.yml
git commit -m "Ajout surveillance site e-commerce"
git push
```

---

## Commandes utiles

### Démarrer la stack
```bash
docker-compose up -d
```

### Redémarrer Prometheus après modification
```bash
docker-compose restart prometheus
```

### Recharger Prometheus sans interruption
```bash
curl -X POST http://localhost:9990/-/reload
```

### Voir les logs Blackbox
```bash
docker-compose logs -f blackbox
```

### Vérifier la config Prometheus
```bash
docker-compose exec prometheus promtool check config /etc/prometheus/prometheus.yml
```

### Vérifier les règles d'alertes
```bash
docker-compose exec prometheus promtool check rules /etc/prometheus/alert.rules
```

### Tester un module Blackbox manuellement
```bash
curl 'http://localhost:9115/probe?target=https://google.com&module=http_2xx'
```

---

## Interfaces web

| Service | URL | Login | Password |
|---------|-----|-------|----------|
| **Grafana** | http://localhost:3100 | admin | admin |
| **Prometheus** | http://localhost:9990 | admin | admin |
| **Blackbox** | http://localhost:9115 | admin | admin |
| **AlertManager** | http://localhost:9193 | admin | admin |

---

## Dashboards Grafana recommandés

### Importer un dashboard

1. **Grafana** > **Dashboards** > **Import**
2. Entrez l'ID du dashboard
3. Sélectionnez **Prometheus** comme source
4. **Import**

### Dashboards utiles

| ID | Nom | Description |
|----|-----|-------------|
| **13659** | Blackbox Exporter | Dashboard officiel complet |
| **7587** | Prometheus Blackbox Exporter | Alternative avec plus de détails |
| **5345** | Blackbox Exporter - HTTP | Spécialisé HTTP/HTTPS |

---

## Ressources

- [Documentation officielle Blackbox Exporter](https://github.com/prometheus/blackbox_exporter)
- [Documentation Prometheus](https://prometheus.io/docs/)
- [Exemples de configuration](https://github.com/prometheus/blackbox_exporter/tree/master/example)

---

## Résumé

✅ **Blackbox Exporter** teste vos services depuis l'extérieur  
✅ **HTTP/HTTPS** = vérifie que le site fonctionne et retourne du contenu  
✅ **TCP** = vérifie que le port est ouvert  
✅ **ICMP** = vérifie que le serveur répond au ping  
✅ **DNS** = vérifie la résolution de noms de domaine  

**Pour une surveillance complète, utilisez les trois types :** HTTP + TCP + ICMP

---

**Dernière mise à jour :** 14 octobre 2025

