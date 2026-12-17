# Politique de sécurité de Jeedom

[English version](#jeedom-security-policy)

Cette politique couvre le Core, les plugins officiels et les services en ligne de Jeedom, dont le Market et le Cloud. Pour un plugin tiers, contactez directement son auteur en privé.

## Signaler une vulnérabilité

**Merci de ne pas publier les détails dans une issue, une pull request ou sur le forum Jeedom.**

Sur le dépôt GitHub concerné, ouvrez **Security and quality** puis **Report a vulnerability**. Vous pouvez rédiger votre signalement en français ou en anglais.

Si le bouton est absent, si vous ne savez pas quel dépôt choisir ou si vous n’avez pas de compte GitHub, écrivez à [contact@jeedom.com](mailto:contact@jeedom.com) avec l’objet **[Sécurité] Demande de contact**. Indiquez uniquement le produit concerné et demandez un canal confidentiel avant de transmettre les détails techniques.

## Informations utiles dans le rapport privé

- Le composant concerné, sa version exacte et, pour un plugin, la version du Core et le canal du plugin (stable ou bêta).
- Les conditions nécessaires, notamment les droits du compte et le type d’accès (local ou distant).
- Les étapes pour reproduire le problème, le résultat observé et ses conséquences pour les utilisateurs.

Masquez les mots de passe, clés API, jetons, liens d’accès à distance et données personnelles dans les extraits de logs et les captures d’écran. Ne joignez pas de sauvegarde complète de votre box.

## Divulgation coordonnée

Limitez vos tests aux systèmes que vous êtes autorisé à tester. Si vous accédez par inadvertance aux données d’un tiers, interrompez vos tests et signalez-le sans copier ni transmettre ces données.

Merci de convenir avec nous d’une date de publication afin de laisser aux utilisateurs le temps d’appliquer un correctif ou une mesure de protection.

---

# Jeedom security policy

This policy covers Jeedom Core, official plugins and Jeedom online services, including Market and Cloud. For a third-party plugin, contact its author privately.

## Reporting a vulnerability

**Please keep vulnerability details out of public issues, pull requests and the Jeedom forum.**

In the affected GitHub repository, open **Security and quality** and select **Report a vulnerability**. You can submit your report in English or French.

If the button is missing, you are unsure which repository to use or you do not have a GitHub account, email [contact@jeedom.com](mailto:contact@jeedom.com) with the subject **[Security] Contact request**. Name only the affected product and ask for a confidential channel before sharing technical details.

## What to include in your private report

- The affected component and its exact version. For a plugin, include the Core version and the plugin release channel (stable or beta).
- Any prerequisites, including account permissions and whether local or remote access is required.
- Steps to reproduce the issue, what you observed and how it affects users.

Redact passwords, API keys, tokens, remote access links and personal data from log excerpts and screenshots. Do not attach a full backup of your Jeedom installation.

## Coordinated disclosure

Only test systems you are authorized to test. If you accidentally access someone else’s data, stop testing and report the incident without copying or sharing that data.

Please agree on a disclosure date with us so users have time to apply a fix or take protective measures.
