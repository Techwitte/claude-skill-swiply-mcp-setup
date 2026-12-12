---
name: swiply-mcp-setup
description: Guide l’utilisateur pour vérifier et configurer le serveur MCP Swiply dans Claude Desktop. Utiliser quand l’utilisateur veut installer, connecter ou dépanner Swiply dans Claude.
---

# Configurer Swiply MCP dans Claude Desktop

Aide l’utilisateur à configurer le connecteur MCP Swiply dans Claude Desktop. Réponds dans la langue de l’utilisateur.

## Distinguer Skill et connecteur

Un Agent Skill fournit des instructions à Claude; il ne peut pas ajouter lui-même un serveur MCP à Claude Desktop. Le connecteur doit être configuré séparément dans l’application.

## Procédure

1. Demande à l’utilisateur de confirmer qu’il souhaite configurer le connecteur Swiply dans Claude Desktop.
2. Utilise uniquement l’URL fournie par l’utilisateur ou publiée par une source officielle Swiply. L’URL précédemment mentionnée était `https://mcp.swiply.pro/mcp`, mais elle n’a pas pu être vérifiée et son domaine ne se résolvait pas depuis l’environnement de création du Skill. Ne la présente jamais comme validée; demande confirmation avant de l’utiliser.
3. Explique à l’utilisateur comment ouvrir les paramètres de Claude Desktop, accéder aux connecteurs et ajouter un connecteur personnalisé avec l’URL confirmée. L’emplacement précis des menus peut varier selon la version.
4. Demande à l’utilisateur d’examiner les permissions demandées par le serveur et de ne les accepter que s’il fait confiance à l’éditeur.
5. Aide à tester la connexion à partir de l’état affiché par Claude Desktop. Si elle échoue, vérifie d’abord l’URL, l’accessibilité du service et les messages d’erreur; ne prétends pas avoir installé ou testé le connecteur toi-même.

Ne demande jamais de secret, jeton d’accès ou mot de passe à l’utilisateur. Ne fabrique pas d’URL, de commande d’installation ou de capacités du serveur.