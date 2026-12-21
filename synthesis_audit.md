# Audit méthodologique de la synthèse (`P19-HBase`)

Ce document présente l'évaluation comparative des trois sources d'entrée initiales et justifie les choix de sélection, fusion, rejet et vérification ayant conduit au rapport définitif `rapport_P19_HBase.pdf`.

- **Document 1 (`Apache HBase Academic Research.md`)** : projet LaTeX complet en texte (15 chapitres, 29 références BibLaTeX APA, 6 figures TikZ), très solide sur les spécifications ACID, le format HFile v2/v3, le dimensionnement des RegionServers, Phoenix 5.3.2/5.2.2 et les sources scientifiques primaires, mais non compilé en PDF et contenant des résidus de balisage `[cite: N]` / images base64 hors LaTeX.
- **Document 2 (`deep-research-report.md`)** : rapport de synthèse en français plus court (15 chapitres, 12 références BibTeX), apportant deux cas industriels historiques valides issus de *Powered by HBase* (Adobe, Axibase TSDB), mais comportant des faiblesses critiques (cadre 3V daté, diagramme d'architecture erroné envoyant les requêtes client via le HMaster, liens 404 vers `docs/2.6.5/`, recours à Wikipédia/TechTarget, Row Key IoT non salée en `[timestamp]#[userId]` génératrice de *hotspotting*, et sortie de compilation simulée).
- **Document 3 (`p19-apache-hbase/` projet LaTeX)** : rapport compilé à 25 pages de corps de texte avec 38 références vérifiées et 6 schémas TikZ compilés sous Tectonic + Biber, particulièrement abouti sur PACELC, Accordion, YCSB empirique, les prérequis OS (`ulimit`), les filtres avancés et les cas d'usage Bloomberg/Apple/Flipkart CDC, mais auquel il manquait notamment les schémas de comparaison relationnel vs HBase et d'exemple visuel de stockage distribué sur HDFS, ainsi que les annexes techniques dédiées.

---

## 1. Ce qui a été retenu de chaque document

| Source | Apports majeurs conservés et intégrés |
|---|---|
| **Document 1** | Caractérisation scientifique des **5 V** (`gandomi2015beyond`), promotion **Apache TLP du 4 mai 2010**, spécification officielle **ACID par ligne** et nuances `hflush()` vs `fsync()`, structure binaire 24 octets des blocs HFile v2/v3 et `Trailer` Protobuf, formule de dimensionnement `N_regions/RS` (cible 5--10 Go optimal / 10--20 Go max), files RPC (`read.ratio`/`scan.ratio`), sécurité Web UI LDAP (`HBASE-29244`), compatibilité vérifiée **Apache Phoenix 5.3.2 / 5.2.2** (4 juillet 2026) et Omid 1.1.3, `kafka-proxy` de `hbase-connectors`, études Salesforce/Facebook/Flipkart `StochasticLoadBalancer`, tableau comparatif 9 critères et étude de cas IoT quantitative (`5 000` capteurs, clé `<salt:2>_<sensorId:6>_<invertedEpochSec:10>`), plus le schéma `relational_vs_hbase.tex`. |
| **Document 2** | Signalement de la présence historique d'**Adobe** (grappe de 30 nœuds HDFS/Hadoop/HBase en 5--14 nœuds) et d'**Axibase Time Series Database (ATSD)** dans l'écosystème HBase (conservés uniquement après vérification directe sur `hbase.apache.org/powered-by-hbase/`). |
| **Document 3** | Ancrage théorique **CAP + PACELC (`PC/EC`)** (`brewer2000cap`, `gilbert2002cap`, `abadi2012pacelc`), description détaillée de **ZooKeeper** (znode `meta-region-server`, nœuds éphémères), algorithme de compaction en mémoire **Accordion** (`bortnikov2018accordion`), **Time Based Priority** (`HBASE-28463`), matrices exactes de compatibilité JDK/Hadoop (`2.5.16` / `2.6.7` / `3.0.0`) et prérequis OS (`ulimit -n`/`nproc`), couverture étendue des filtres Shell (`KeyOnlyFilter`, `FirstKeyOnlyFilter`), mécanismes CDC (**Flipkart WAL `ReplicationEndpoint`**), multi-location (**Bloomberg**), réplicas de lecture (**Apple**) et limites face aux moteurs TSDB spécialisés (`wang2020iotdb`), ainsi que les résultats YCSB empiriques (`abramova2014nosql`). |

---

## 2. Ce qui a été fusionné et amélioré

1. **Architecture et flux client-serveur (Ch. 4) :** combinaison du diagramme clair de `hbase_architecture.tex`, de l'avertissement sur la non-prise en charge de régions par le HMaster (HBase 2.x+), du passage à `RpcConnectionRegistry` (2.5+/3.0) et de la création d'un **nouveau diagramme vectoriel dédié `distributed_storage_example.tex`** illustrant le découpage horizontal par plages de clés entre RegionServers et la réplication $\times 3$ des blocs sur DataNodes HDFS.
2. **Structure en 16 chapitres + Bibliographie + Annexes :** séparation explicite de la *Présentation générale* (Ch. 2) et de l'*Historique et évolution* (Ch. 3) avec tableau chronologique 2006--2026, conformément au plan de synthèse demandé, et ajout d'un chapitre d'*Annexes techniques* structuré (paramètres XML, aide-mémoire Shell, matrice complète de traçabilité des 51 sources).
3. **Stockage interne LSM-Tree (Ch. 6) :** unification des explications sur `AsyncFSWAL`/`MultiWAL`, `MSLAB` (2 Mo), `Accordion`, `LruBlockCache`/`BucketCache` hors-tas, `ByteBuffAllocator`, `Time Based Priority` (`HBASE-28463`), format HFile v2/v3 (24 octets + Tags) et objets MOB (100 Ko--10 Mo).
4. **Étude de cas IoT décisionnelle (Ch. 14) :** fusion de la modélisation quantitative rigoureuse du Document 1 (clé salée à horodatage inversé, pré-découpage en 16 régions, TTL 180 jours, `SingleColumnValueFilter` et `TableSnapshotScanner`) avec le schéma architectural clair du Document 3 (`case_study_arch.tex`).

---

## 3. Ce qui a été écarté et pourquoi

- **Cadre des « 3 V » (Document 2) :** remplacé par le modèle académique des **5 V** (`gandomi2015beyond`).
- **Diagramme client $\rightarrow$ HMaster du Document 2 :** rejeté comme techniquement inexact pour le chemin des données ; les clients interrogent directement les *RegionServers* après résolution de `hbase:meta` (via ZooKeeper ou `RpcConnectionRegistry`).
- **Clé IoT `[timestamp]#[userId]` (Document 2, Ch. 13) :** écartée car elle crée un point chaud (*hotspotting*) systématique sur la dernière région.
- **Cas d'usage Spotify (Document 2) :** rejeté car issu d'une page Wikipédia non corroborée par le registre officiel `hbase.apache.org/powered-by-hbase/`.
- **Marqueurs `[cite: N]` et images base64 (Document 1) :** entièrement nettoyés et convertis en citations `\textcite` / `\parencite` et figures vectorielles TikZ reproductibles.
- **Affirmation de PDF généré de 42 pages / taille `<pdf_size>` (Document 2) :** rejetée comme sortie simulée non vérifiée.

---

## 4. Corrections et vérifications de sources effectuées

- **Liens HTTP 404 remplacés :**
  - Les URL `https://hbase.apache.org/docs/2.6.5/quickstart.html` (Document 2) retournant `HTTP 404` ont été remplacées par la documentation active (`https://hbase.apache.org/docs/single-page/`, `configuration/basic-prerequisites`, etc.).
  - Le lien `https://www.usenix.org/conference/usenixatc10/...` (Document 1, `HTTP 404`) a été corrigé vers l'URL exacte `usenix-atc-10` (`HTTP 200`).
  - La page obsolète `https://opentsdb.net/schema.html` (marquée dépréciée) a été remplacée par la documentation active OpenTSDB 2.4 (`http://opentsdb.net/docs/build/html/user_guide/backends/hbase.html`).
- **Sources tertiaires éliminées :** suppression de `WikipediaHBase` et `TechTarget3V` (Document 2) au profit d'articles scientifiques évalués par les pairs et des documentations officielles ASF.
- **Vérification des sorties et dates 2026 :**
  - Contrôle en direct sur `phoenix.apache.org/downloads/` confirmant **Apache Phoenix 5.3.2** et **5.2.2** publiés le **4 juillet 2026** et **Phoenix Omid 1.1.3** (4 avril 2025), mettant ainsi à jour la référence 5.3.1 utilisée antérieurement dans le Document 3.
  - Contrôle de `news.apache.org` confirmant la date exacte d'accession au statut Apache Top-Level Project : **4 mai 2010**.
  - Contrôle sur Crossref API des 16 DOI scientifiques utilisés (`10.1016/...`, `10.1145/...`, `10.1109/...`, `10.14778/...`, `10.5121/...`) confirmant auteurs, années, revues, volumes et pages.
  - Confirmation de la date de publication de l'article d'Andrew Purtell (Salesforce Engineering) : **31 mars 2016**.

---

## 5. Recherches complémentaires et limites non résolues

- **Recherches complémentaires conduites :** interrogation directe du guide officiel unifié (`hbase.apache.org/docs/single-page/`), du registre `hbase.apache.org/powered-by-hbase/`, de `phoenix.apache.org/downloads/`, de `hive.apache.org/docs/latest/user/hbaseintegration/`, de `hbase.apache.org/acid-semantics/`, de `hbasecon-archives.html`, de l'API Crossref et d'OpenLibrary pour recouper toutes les métadonnées.
- **Limites et réserves explicites :**
  1. Les sites `blog.flipkart.tech`, `bloomberg.com` et le portail `dl.acm.org` renvoient un code `HTTP 403` aux requêtes `curl` automatisées (pare-feu anti-bot) ; leurs métadonnées ont été vérifiées respectivement via les résumés indexés et l'API officielle Crossref.
  2. Ce rapport présente une recherche documentaire et une conception conceptuelle (Ch. 14) : aucune exécution réelle sur grappe HBase distribuée ni mesure de benchmark propre n'ont été réalisées dans l'environnement de rédaction.
