# Ernest Yaw Baah

Étudiant en **Master Intelligence Artificielle à JUNIA** (Lille). Je construis des outils d'IA générative, des
automatisations et des tableaux de bord, et je teste la sécurité des agents IA.

**Recherche :** alternance ou stage en Data & IA · [LinkedIn](https://www.linkedin.com/in/ernest-yaw-baah-5a6b87313) · Lille, France

---

## Projets à voir

### 🛡️ [LLM-redteam](https://github.com/ernestyaw/llm-redteam) : tester et protéger un agent IA
Un agent IA relié à des outils peut être détourné par une instruction cachée dans une question ou dans un document.
J'ai mesuré ce risque sur l'assistant d'une mutuelle fictive (lecture de contrat, base documentaire, envoi d'e-mails).
- 37 attaques et 20 demandes légitimes, notées automatiquement par du code
- 7 configurations de protection comparées : attaques réussies de **65 % à 0 %**, sans bloquer de demande légitime
- Le classifieur open source bloquait à tort 35 % des demandes légitimes, surtout en français
- API FastAPI avec journal d'audit, déployable avec Docker

`Python` `LLM` `Hugging Face` `FastAPI` `Docker`

### 📊 [Tableau de bord des raccordements Enedis](https://github.com/ernestyaw/enedis-raccordements) : Power BI
Analyse de 84 000 installations raccordées au réseau Enedis (open data 2025) : raccordements BT/HTA, filières,
postes sources, territoires.
- Données nettoyées et contrôlées en Python, chiffres clés recalculés pour vérifier le tableau de bord
- Projet Power BI généré automatiquement : Power Query, 11 mesures DAX, 5 pages
- Réalisé avec l'aide d'outils d'IA

`Power BI` `DAX` `Power Query` `Python` `Pandas`

### 🔬 [Muon vs AdamW sur les embeddings](https://github.com/ernestyaw/muon-embeddings) : recherche
L'optimiseur utilisé pour entraîner un modèle d'embeddings change-t-il la forme de l'espace de recherche ?
- Apprentissage contrastif sur MS MARCO, évaluation sur BEIR (SciFact, NFCorpus)
- Résultat préliminaire (petit modèle, 3 graines) : rang effectif environ 14 % plus bas avec Muon qu'avec AdamW
  (p = 0,003 sur SciFact et NFCorpus), sans gain de qualité de recherche

`PyTorch` `RAG` `Recherche d'information`

---

## Produits (code privé, démonstration sur demande)

### 👗 [Closet](https://closet.pictures) : application de mode avec IA générative
Application mobile sur l'App Store : tenues proposées à partir de la garde-robe, essayage virtuel, et recréation
d'une tenue vue sur TikTok en retrouvant les pièces en boutique. Espace partenaires pour les boutiques
(Shopify, WooCommerce). Je l'ai conçue et développée seul, et j'ai créé ma micro-entreprise pour la lancer.

`Expo / React Native` `Django` `PostgreSQL` `IA générative`

### 💬 Allo : plateforme de chatbots RAG pour les entreprises
Les entreprises importent leurs documents, images et textes. Ils sont transformés en embeddings, et la plateforme
fournit un chatbot personnalisable à intégrer sur leur site web via un widget JavaScript, selon l'offre choisie.

`RAG` `Embeddings` `Django` `JavaScript`

### 🏆 Onyx : assistant IA pour la gouvernance des indicateurs
**Hackathon Oney × JUNIA, décembre 2026 : 2e place (équipe de 4).** Assistant qui aide les analystes à contrôler la
qualité de plus de 1 000 KPI (doublons, responsable, formule, définition) et à les interroger en langage naturel.

`MCP` `RAG` `Recherche hybride` `Multi-agents` `Power BI` `Snowflake` `Microsoft Copilot` `Power Automate`

---

## Compétences

**IA générative :** LLM, RAG, recherche hybride, agents et workflows multi-agents, MCP<br>
**Microsoft :** Copilot, Power Automate, Power BI (DAX, Power Query), SharePoint, Excel<br>
**Sécurité de l'IA :** red teaming, injection de prompt, garde-fous (NeMo Guardrails)<br>
**Développement :** Python, FastAPI, Flask, Django, SQL, Git, Docker
