# 🔔 Configuration des Alertes Discord pour Blackbox Exporter

## 📋 Alertes Configurées

Votre système envoie maintenant **15 alertes différentes** sur Discord pour surveiller vos sites et services.

---

## 🔴 Alertes CRITIQUES

Ces alertes nécessitent une action **IMMÉDIATE** :

| Alerte | Déclenchement | Délai | Action |
|--------|---------------|-------|--------|
| **SiteWebDown** | Site inaccessible | 2 min | Vérifier le serveur immédiatement |
| **ServeurDistantDown** | Serveur ne ping plus | 1 min | Le serveur est peut-être éteint |
| **ServiceTCPDown** | Port fermé (MySQL, Redis, etc.) | 2 min | Vérifier que le service tourne |
| **CertificatSSLExpire** | SSL expiré | 5 min | Certificat EXPIRÉ - urgent ! |
| **CertificatSSLExpireBientot** | SSL < 7 jours | 1 heure | Renouveler le certificat |
| **ErreurServeur5xx** | Erreur 500, 502, 503 | 2 min | Application plantée |

---

## ⚠️ Alertes WARNING

Ces alertes nécessitent une **surveillance** :

| Alerte | Déclenchement | Délai | Action |
|--------|---------------|-------|--------|
| **ErreurClient4xx** | Erreur 404, 403, etc. | 5 min | Vérifier la configuration |
| **SiteWebTresLent** | Temps réponse > 5s | 5 min | Optimisation urgente |
| **SiteWebLent** | Temps réponse > 2s | 10 min | Optimisation recommandée |
| **CertificatSSLExpireDans30Jours** | SSL < 30 jours | 6 heures | Prévoir le renouvellement |
| **DisponibiliteFaible** | Disponibilité < 99% | 1 heure | Enquêter sur les pannes |
| **DNSNonResolu** | DNS ne résout pas | 5 min | Vérifier la configuration DNS |
| **LatenceReseauElevee** | Ping > 100ms | 10 min | Problème réseau possible |

---

## ✅ Alertes INFO

Ces alertes sont **informatives** (bonnes nouvelles !) :

| Alerte | Déclenchement | Information |
|--------|---------------|-------------|
| **SiteWebRecupere** | Site revenu UP | Le site fonctionne à nouveau |
| **CertificatSSLRenouvele** | Nouveau certificat | SSL renouvelé avec succès |

---

## 🔧 Configuration du Webhook Discord

### Étape 1 : Créer le webhook

1. Ouvrez **Discord** et allez sur votre serveur
2. **Clic droit** sur le canal où vous voulez recevoir les alertes
3. **Modifier le salon** > **Intégrations** > **Webhooks**
4. **Créer un webhook**
5. **Nom** : `Monitoring Critique` (ou ce que vous voulez)
6. **Icône** : Optionnel (vous pouvez mettre une icône d'alerte)
7. **Copier l'URL du webhook**

Exemple d'URL :
```
https://discord.com/api/webhooks/123456789012345678/abcdefghijklmnopqrstuvwxyz1234567890ABCDEFGHIJ
```

### Étape 2 : Configurer AlertManager

Éditez le fichier **`alertmanager/config.yml`** :

**Ligne 18 et 38**, remplacez `VOTRE_WEBHOOK_DISCORD_ICI` par votre URL :

```yaml
receivers:
- name: 'discord-critical'
  webhook_configs:
  - url: 'https://discord.com/api/webhooks/123456789012345678/VOTRE_TOKEN_ICI'
    send_resolved: true
    ...

- name: 'discord-warning'
  webhook_configs:
  - url: 'https://discord.com/api/webhooks/123456789012345678/VOTRE_TOKEN_ICI'
    send_resolved: true
    ...
```

**💡 Astuce :** Vous pouvez utiliser le même webhook pour les deux, ou créer deux webhooks différents (un pour critical, un pour warning).

### Étape 3 : Redémarrer AlertManager

```bash
docker-compose restart alertmanager
docker-compose restart prometheus
```

---

## ✅ Vérifier que ça fonctionne

### Méthode 1 : Tester avec une fausse URL

Dans `prometheus/prometheus.yml`, ajoutez temporairement :

```yaml
- job_name: 'blackbox-http'
  params:
    module: [http_2xx]
  static_configs:
    - targets:
      - https://site-qui-nexiste-pas-123456.com
```

Redémarrez Prometheus :
```bash
docker-compose restart prometheus
```

Attendez 2 minutes → Vous devriez recevoir une alerte Discord ! 🔔

**N'oubliez pas de retirer cette ligne après le test !**

---

### Méthode 2 : Vérifier dans Prometheus

1. Allez sur **Prometheus** : `http://localhost:9990`
2. Menu **Alerts**
3. Vous verrez toutes les alertes configurées

---

### Méthode 3 : Vérifier dans AlertManager

1. Allez sur **AlertManager** : `http://localhost:9193`
2. Vous verrez les alertes actives
3. Cliquez sur une alerte pour voir les détails

---

## 📊 Exemple de messages Discord

### Message d'alerte CRITIQUE

```
🚨 ALERTE CRITIQUE

SiteWebDown

🖥️ Serveur: https://mon-site.com
⏰ Heure: 14:35:20

📝 Description:
Le site https://mon-site.com ne répond pas depuis 2 minutes. Vérification urgente requise !

🔧 Action requise: Vérification immédiate nécessaire !
```

---

### Message d'alerte WARNING

```
⚠️ Alerte Warning

SiteWebLent

🖥️ Serveur: https://mon-site.com
⏰ Heure: 14:40:15

📝 Description:
Le site https://mon-site.com répond en 3.2s (> 2 secondes).

👀 Action: Surveillance recommandée
```

---

### Message RÉSOLU

```
✅ RÉSOLU

SiteWebDown

🖥️ Serveur: https://mon-site.com
⏰ Heure: 14:42:00

Le site est de nouveau accessible !
```

---

## 🎨 Personnaliser les messages Discord

Pour personnaliser les messages, éditez **`alertmanager/config.yml`** :

```yaml
- name: 'discord-critical'
  webhook_configs:
  - url: 'VOTRE_WEBHOOK'
    send_resolved: true
    title: '🚨 ALERTE CRITIQUE'    # ← Changez le titre
    text: |                         # ← Changez le contenu
      **{{ .GroupLabels.alertname }}**
      
      🌐 **Site:** {{ .GroupLabels.instance }}
      🕐 **Quand:** {{ .StartsAt.Format "02/01/2006 15:04:05" }}
      
      💥 **Problème:**
      {{ .CommonAnnotations.description }}
      
      🔧 **À faire:** {{ .CommonAnnotations.summary }}
```

---

## 📱 Recevoir des notifications sur mobile

1. **Installez Discord** sur votre téléphone
2. **Activez les notifications** pour le canal d'alertes
3. **Paramètres** > **Notifications** > Configurez selon vos préférences

**💡 Conseil :** Mettez les alertes **critiques** en notification push, et les warnings en notification silencieuse.

---

## 🔕 Ajuster la fréquence des alertes

Dans **`alertmanager/config.yml`** :

```yaml
route:
  group_by: ['alertname', 'instance']
  group_wait: 10s           # Attendre 10s avant d'envoyer
  group_interval: 10s       # Regrouper les alertes sur 10s
  repeat_interval: 1h       # Répéter toutes les heures si non résolu
```

**Modifier `repeat_interval` :**
- `30m` = Répéter toutes les 30 minutes
- `2h` = Répéter toutes les 2 heures
- `24h` = Répéter 1 fois par jour

---

## 🛠️ Dépannage

### ❌ Problème : Aucune alerte reçue

**Solution 1 :** Vérifiez l'URL du webhook
```bash
docker-compose logs alertmanager | grep discord
```

**Solution 2 :** Vérifiez que Prometheus voit les alertes
```
http://localhost:9990/alerts
```

**Solution 3 :** Testez manuellement le webhook
```bash
curl -X POST "VOTRE_WEBHOOK_URL" \
  -H "Content-Type: application/json" \
  -d '{"content": "Test de webhook Discord"}'
```

---

### ❌ Problème : Trop d'alertes

**Solution :** Augmentez les délais dans `alert.rules` :

```yaml
- alert: SiteWebDown
  expr: probe_success{job=~"blackbox-http.*"} == 0
  for: 5m    # Au lieu de 2m
```

---

### ❌ Problème : Format du message bizarre

AlertManager utilise un format spécial pour Discord. Si vous voulez un format personnalisé, utilisez un **proxy Discord** comme [alertmanager-discord](https://github.com/benjojo/alertmanager-discord).

---

## 📋 Checklist Finale

- [ ] Webhook Discord créé
- [ ] URL webhook ajoutée dans `alertmanager/config.yml` (ligne 18 et 38)
- [ ] AlertManager redémarré : `docker-compose restart alertmanager`
- [ ] Prometheus redémarré : `docker-compose restart prometheus`
- [ ] Test effectué avec une fausse URL
- [ ] Alerte reçue sur Discord ✅
- [ ] Notifications mobile configurées
- [ ] Équipe informée du canal d'alertes

---

## 🎉 Vous êtes prêt !

Votre système d'alertes Discord est maintenant **opérationnel** ! Vous recevrez des notifications en temps réel pour tous les problèmes sur vos sites et services.

---

## 💡 Conseils Pro

1. **Créez plusieurs webhooks** :
   - Un pour les alertes critiques (avec @everyone)
   - Un pour les warnings (sans notification)
   - Un pour les infos

2. **Utilisez des rôles Discord** :
   - `@DevOps` pour les alertes critiques
   - `@Développeurs` pour les warnings

3. **Créez des canaux différents** :
   - `#alertes-critiques` → Alertes urgentes
   - `#alertes-warning` → Surveillance
   - `#alertes-info` → Informations

4. **Documentez vos procédures** :
   - Que faire si alerte "SiteWebDown" ?
   - Qui contacter pour chaque type d'alerte ?

---

**Dernière mise à jour :** 14 octobre 2025

