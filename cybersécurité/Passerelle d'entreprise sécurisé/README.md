# Passerelle DNS d'entreprise sécurisée

> TP « DNS souverain » : **Pi-hole v6 + Unbound** sous Ubuntu 24.04, avec résolution récursive, validation DNSSEC, filtrage par Threat Intelligence, DNS interne, durcissement du serveur et sauvegarde.
> Projet réalisé en novembre 2026 – Bachelor Systèmes, Réseaux et Cybersécurité (BSRC), Metz Numeric School.

## Objectif

Remplacer les résolveurs DNS publics par une passerelle interne qui **résout elle-même** les noms (sans résolveur tiers), **authentifie** les réponses (DNSSEC), **filtre** les menaces (phishing, malwares, serveurs C2), reste **durcie** et **sauvegardée**.

## Architecture

![Schéma d'architecture](images/schema_architecture.png)

- **LAN** : VMnet0 (host-only) `192.168.10.0/24` — serveur `192.168.10.10`, client Windows `192.168.10.20`
- **WAN** : VMnet1 (NAT) `192.168.100.0/24`
- Trajet d'une requête : client → Pi-hole (port 53) → Unbound (127.0.0.1:5335, récursif) → serveurs racine, TLD et domaines

## Documentation en 3 parties

| Partie | Contenu | Document |
|---|---|---|
| **1. Résolveur DNS local** | Architecture, Pi-hole, Unbound récursif, DNSSEC, comparaison forwarder DoT et récursif | [`01-resolveur-dns-local.pdf`](docs/01-resolveur-dns-local.pdf) |
| **2. Filtrage et DNS interne** | Groupes Invités / Admin, Regex et Allowlist, listes URLhaus, zone privée `.lab` | [`02-filtrage-et-dns-interne.pdf`](docs/02-filtrage-et-dns-interne.pdf) |
| **3. Durcissement et sauvegarde** | UFW et NAT, SSH, Fail2ban, comptes, Lynis, rkhunter, Teleporter et Cron | [`03-durcissement-et-sauvegarde.pdf`](docs/03-durcissement-et-sauvegarde.pdf) |

Chaque document est autonome : notions expliquées simplement, mise en œuvre avec captures légendées, bilan et conclusion.

## Technologies

| Rôle | Outil |
|---|---|
| Filtrage DNS, groupes, listes | Pi-hole v6 |
| Résolveur local récursif, validation DNSSEC | Unbound |
| Renseignement sur les menaces | Liste URLhaus (malware-filter, dérivée d'Abuse.ch), DNS sinkhole `0.0.0.0` |
| DNS interne | Split-DNS `.lab` (A, CNAME) |
| Pare-feu et NAT | UFW |
| Durcissement | SSH, comptes (UMASK 027), Fail2ban, rkhunter |
| Audit | Lynis |
| Sauvegarde | Teleporter (Pi-hole), script Bash, Cron |

## Résultats

- **DNSSEC** : `sigfail.verteiltesysteme.net` → `SERVFAIL`, `sigok.verteiltesysteme.net` → `NOERROR` avec le flag `ad`
- **Récursion** : captures `tcpdump` montrant des requêtes vers des serveurs `.org`, Akamai, Microsoft…, aucune vers un résolveur public
- **Variante testée** : forwarder DNS-over-TLS vers Quad9, trafic TLS 1.3 vérifié sous Wireshark
- **Filtrage** : `ad.doubleclick.net` résolu en `0.0.0.0`, exception `stats.g.doubleclick.net` autorisée (groupe Invités)
- **Fail2ban** : adresse bannie après 5 échecs SSH
- **Lynis : 57 → 67 / 100**

## Limites assumées

- Requêtes sortantes non chiffrées en mode récursif (le DoT n'est possible qu'en mode forwarder, qui reporte la confiance sur un tiers).
- Pi-hole est un point unique de défaillance ; son interface d'administration est servie en HTTP.
- Filtrage par nom de domaine uniquement : une connexion directe à une IP ou le DoH le contournent.
- Serveur installé en Ubuntu Desktop ; SSH encore accessible par mot de passe ; trafic routé non filtré.
- Sauvegardes stockées sur le serveur lui-même, restauration non testée.
- Durcissement *inspiré* des recommandations CIS / ANSSI, sans audit de conformité complet.

## Structure du dépôt

```
README.md
docs/
  01-resolveur-dns-local.pdf
  02-filtrage-et-dns-interne.pdf
  03-durcissement-et-sauvegarde.pdf
images/
  schema_architecture.png
```

## Auteur

Soulayman Almozighi – BSRC, Metz Numeric School
