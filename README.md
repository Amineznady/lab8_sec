# LAB-8 — Analyse de Posture et Exposition d'Applications Mobiles avec BeVigil et Yaazhini

**Auteur :** Mohamed Amine Znady  
**Filière :** Cycle Ingénieur — CIR (Systèmes d'Information Distribués), EMSI Marrakech  
**Module :** Sécurité Mobile & Analyse Statique Android  

> Aucune exploitation active n'a été réalisée — l'analyse reste dans un cadre strictement pédagogique et autorisé.

---

## Présentation

Ce lab porte sur l'analyse statique et l'évaluation de la **posture de sécurité** d'une application Android, en s'appuyant sur deux outils complémentaires :

- **BeVigil** — exposition externe et reconnaissance OSINT
- **Yaazhini** — analyse interne de l'APK (permissions, vulnérabilités, activités)

L'application cible est **DIVA** (Damn Insecure and Vulnerable App), une application pédagogique intentionnellement vulnérable.

---

## Objectifs

1. Définir un périmètre légal et éthique avant de commencer
2. Préparer un workspace organisé et traçable
3. Calculer le hash SHA-256 de l'APK pour garantir l'intégrité de l'artefact
4. Explorer l'exposition externe avec **BeVigil**
5. Disséquer l'APK avec **Yaazhini** : permissions, URLs, vulnérabilités, activités
6. Regrouper et normaliser les constats dans un fichier CSV
7. Les associer aux catégories **OWASP MASVS**
8. Rédiger un rapport final complet

---

## Structure du projet

```
LAB8-BeVigil-Yaazhini/
│
├── 00-scope/        → Périmètre, APK source
├── 01-bevigil/      → Notes d'analyse BeVigil
├── 02-yaazhini/     → Notes d'analyse Yaazhini
├── 03-triage/       → CSV de triage + mapping OWASP
├── 04-report/       → Rapport final
└── screenshots/     → Toutes les captures d'écran
```

---

## Périmètre et éthique

Un fichier `scope.md` a été rédigé avant toute manipulation pour cadrer l'analyse : cible autorisée, propriétaire, type d'artefact, limites et période d'analyse.

---

## Informations générales de l'analyse

Un fichier `analyse_info.txt` regroupe toutes les métadonnées de la session : date, analyste, cible, hash SHA-256, versions des outils et environnement utilisé — pour assurer la **traçabilité complète** du travail.

---

## Préparation de l'APK

L'APK DIVA est placé dans `00-scope/` et son hash SHA-256 calculé pour garantir l'intégrité de l'artefact analysé :

```powershell
Get-FileHash .\diva-beta.apk -Algorithm SHA256
```

---

## Analyse avec BeVigil

BeVigil a été utilisé pour rechercher des informations publiques liées à l'application : domaines, sous-domaines, endpoints API, emails, technologies exposées.

**Résultat :** aucune donnée exploitable remontée pour DIVA. Ce n'est pas surprenant — DIVA est une application locale pédagogique, non indexée publiquement. Cette limite est documentée dans `01-bevigil/bevigil_notes.md`.

---

## Analyse avec Yaazhini

Yaazhini prend le relais pour l'analyse **interne** de l'APK, sans nécessiter d'appareil physique.

### Permissions détectées

| Permission | Risque |
|---|---|
| `WRITE_EXTERNAL_STORAGE` | Données accessibles à d'autres apps |
| `READ_EXTERNAL_STORAGE` | Lecture de données non isolées |
| `INTERNET` | Communications réseau actives |

> Le stockage externe est particulièrement sensible : des données écrites en clair y deviennent accessibles à l'ensemble des applications installées.

### URLs détectées

Plusieurs URLs ont été repérées, dont `http://payatu.com` et des références Android standards. Toute URL en **HTTP** (non chiffré) mérite vérification pour confirmer si elle est réellement utilisée dans des échanges réseau.

### Vulnérabilités identifiées

| Sévérité | Nombre | Constats principaux |
|---|---|---|
| **High** | 1 | Communication non sécurisée |
| **Medium** | 3 | Debug activé, backup vulnérable, export incorrect de providers |
| **Low** | 1 | JavaScript activé dans WebView |
| **Warning** | 9 | Stockage externe |
| **Information** | 51 | Protections UI manquantes |

### Activités Android identifiées

```
MainActivity              LogActivity               HardcodeActivity
InsecureDataStorage1Activity                        SQLInjectionActivity
APICredsActivity          AccessControl1Activity
```

Chaque activité correspond à une faiblesse de sécurité intentionnelle — cohérent avec la nature pédagogique de DIVA.

---

## Triage des constats

Tous les résultats ont été consolidés dans `03-triage/triage.csv` avec pour chaque constat : source, preuve, niveau de confiance, sévérité, impact, recommandation et référence OWASP.

---

## Mapping OWASP MASVS

| Catégorie MASVS | Constat associé |
|---|---|
| **MASVS-NETWORK** | Communication non sécurisée |
| **MASVS-STORAGE** | Stockage externe, backup activé |
| **MASVS-PLATFORM** | Export incorrect de providers |
| **MASVS-CODE** | `android:debuggable` activé |
| **MASVS-RESILIENCE** | Robustesse globale insuffisante |

---

## Top 5 des constats

| ID | Constat | Sévérité | OWASP |
|---|---|---|---|
| FIND-001 | Communication non sécurisée (HTTP) | **High** | MASVS-NETWORK |
| FIND-006 | `android:debuggable` activé | Medium | MASVS-RESILIENCE |
| FIND-007 | `android:allowBackup` activé | Medium | MASVS-STORAGE |
| FIND-008 | Export incorrect de providers | Medium | MASVS-PLATFORM |
| FIND-002/003 | Permissions de stockage externe | Medium | MASVS-STORAGE |

---

## Recommandations

1. Forcer **HTTPS/TLS** pour toutes les communications réseau
2. Désactiver `android:debuggable` dans les builds de production
3. Désactiver `android:allowBackup` si l'app manipule des données sensibles
4. Limiter les permissions au **strict nécessaire**
5. Protéger ou restreindre les composants Android exposés (activities, providers, services, receivers)
6. Désactiver **JavaScript** dans les WebViews si non indispensable

---

## Limites de l'analyse

- BeVigil n'a rien retourné car DIVA n'est pas indexée publiquement — comportement attendu, non un échec
- DIVA est volontairement vulnérable : les résultats Yaazhini reflètent des failles **intentionnelles**, pas un cas réel
- Certaines URLs détectées sont des références Android standards sans trafic réseau réel
- Aucune exploitation active n'a été menée

---

## Résumé du flux d'analyse

```
DIVA.apk
   │
   ├─ [Scope]       Périmètre éthique défini → scope.md
   ├─ [Intégrité]   Hash SHA-256 calculé et vérifié
   ├─ [BeVigil]     Reconnaissance externe → aucune exposition publique détectée
   ├─ [Yaazhini]    Analyse interne APK :
   │                  ├─ 3 permissions dont stockage externe
   │                  ├─ URLs HTTP non chiffrées
   │                  ├─ 1 High + 3 Medium + vulnérabilités multiples
   │                  └─ 7 activités listées
   ├─ [Triage]      Constats consolidés → triage.csv
   ├─ [MASVS]       Mapping OWASP → 5 catégories couvertes
   └─ [Rapport]     Rapport final → 04-report/ ✓
```

---

*Mohamed Amine Znady — EMSI Marrakech, 2024-2025*
