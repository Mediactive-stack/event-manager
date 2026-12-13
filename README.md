# Event Manager (by Mediactive Events)

Un plugin Claude pour les organisateurs d'événements. Il transforme la description d'un événement en **cahier des charges technique** complet, prêt à envoyer aux prestataires.

*English summary below.*

## Ce que fait le plugin

Vous décrivez votre événement (convention, salon, congrès, lancement, événement hybride). Claude reprend ce que vous avez déjà, pose les questions qui manquent, puis rédige un cahier des charges sur les volets concernés :

- **Réseau et connectivité** : accès internet, WiFi des participants, réseau de production, secours.
- **Captation et diffusion** : caméras, régie, direct, replay, intervenants à distance.
- **Plateformes et parcours participant** : inscription, billetterie, badges, contrôle d'accès, application, interactivité.

Le document obtenu est neutre vis-à-vis des prestataires. Il distingue ce qui est indispensable, souhaité ou en option, nomme les replis attendus en cas de panne, liste les questions à poser aux prestataires et les points qui restent à confirmer.

Le plugin ne donne aucun prix : il vous aide à en demander de comparables.

## Installation

Dans Claude Code (version 2.1.275 ou plus récente) :

```
/plugin install event-manager --marketplace Mediactive-stack/event-manager
```

## Utilisation

Après installation, demandez simplement :

> Prépare le brief technique de notre convention du 12 mars, 600 personnes sur site et une diffusion en direct pour nos filiales.

ou appelez la skill directement :

```
/event-manager:event-tech-brief
```

## Contenu

| Élément | Rôle |
| --- | --- |
| `skills/event-tech-brief/SKILL.md` | La méthode, en sept étapes |
| `skills/event-tech-brief/references/` | Une grille par volet et la trame du document final |

## Données et confidentialité

Le plugin ne contient que du texte : aucun programme, aucun serveur, aucun appel réseau. Il ne collecte et ne transmet aucune donnée. Ce que vous confiez à Claude reste dans votre conversation, selon les conditions de votre abonnement Claude.

## À propos de Mediactive Events

Mediactive Events est un prestataire technique et digital de l'événementiel, au sein de Mediactive Group : plateformes pour les organisateurs, production audiovisuelle et diffusion live, réseaux et WiFi sur les sites d'accueil d'événements.

Site : https://mediactive-events.com

Contact, pour nous adresser votre cahier des charges : contact@mediactive.center (Mediactive Events Solutions)

## Licence

MIT. Voir [LICENSE](LICENSE).

---

## English summary

Event Manager is a Claude plugin for event organisers. Describe your event and Claude writes a complete, vendor-neutral **technical brief** you can send to suppliers. It covers network and WiFi, live production and streaming, and registration, access control and audience engagement platforms.

The brief separates must-have, nice-to-have and optional requirements, names the fallback expected for each critical function, lists the questions to ask suppliers and tracks what is still to be confirmed. It contains no prices.

The skill is written in French and answers in the language you write in.

The plugin contains text only: no code, no server, no network calls, no data collection.

Made by Mediactive Events, an event technology provider and part of Mediactive Group: https://mediactive-events.com. To send us your brief: contact@mediactive.center (Mediactive Events Solutions).
