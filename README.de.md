# Codex von den Grundlagen zur Projektpraxis - Codelistings

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | Deutsch | [Español](README.es.md)

## Über dieses Buch

Dieses Buch ist eine systematische, praxisnahe Einführung in OpenAI Codex. Codex ist kein „Completion“-artiges Code-Vorschlagswerkzeug, sondern ein agentischer Coding-Assistent, der direkt das Dateisystem bedienen, Befehle ausführen und Git verwalten kann — das Buch erklärt sein Konfigurationssystem, seine Erweiterungsmechanismen und seine Sicherheitsgrenzen umfassend und hilft Entwicklern, KI-Programmierung wirklich in ihre täglichen Engineering-Abläufe zu integrieren.

Das Buch ist nach dem Prinzip „anwendungszielgetrieben“ aufgebaut: Jedes Kapitel beginnt mit der klaren Aussage, was Sie nach dem Kapitel liefern können, und alle Lieferziele sind real nutzbare Engineering-Ergebnisse statt „ein Konzept zu verstehen“. Band 1 bis 3 legen die Grundlagen in CLI, Konfiguration, Erweiterung und Zusammenarbeit; Band 4 und Band 5 übertragen die Fähigkeiten mit zwei vollständigen Produktionsprojekten (einem Laborverwaltungssystem für das Bauwesen und einer SaaS-Plattform für mandantenfähige, einheitliche Identitätsverwaltung) in die reale Geschäftswelt. Geeignet ist das Buch für Entwickler, die von „Completions nutzen“ zu „Agenten orchestrieren“ aufsteigen wollen, für technische Leiter sowie für Teams, die die Einführung von KI-Programmierwerkzeugen bewerten.

## Merkmale dieses Buchs

**Erstens: anwendungszielgetrieben.** Jedes Kapitel beginnt beim lieferbaren Ergebnis und erklärt die Funktionen rückwärts; das Gelernte lässt sich direkt im Arbeitsalltag wiederverwenden, ohne Aufzählungen im Stil eines Parameterhandbuchs.

**Zweitens: zwei vollständige Produktionsprojekte.** Band 4 und Band 5 sind an zwei real lauffähige Next.js-15-Full-Stack-Projekte (Laborverwaltungssystem und SaaS-Identitätsplattform) gebunden und durchlaufen den agentischen Entwicklungsprozess vollständig von der Anforderung bis zur Bereitstellung.

**Drittens: Konfiguration und Sicherheitsgrenzen werden gründlich erklärt.** Mehrstufige Konfigurationsverwaltung, das AGENTS.md-Regelwerk, Genehmigungs- und Sandbox-Modi — nicht nur „wie man konfiguriert“, sondern auch „wann man es nutzt und was passiert, wenn man es nicht tut“.

**Viertens: eine aktuelle Versionsbasis.** Das Buch basiert auf dem Stand von Codex CLI / App / IDE-Erweiterung und dem Modell GPT-5.4 von Mai 2026; das SDK wird in TypeScript und Python abgedeckt.

## Fall-Repositories

| Repository | Beschreibung |
| :--- | :--- |
| [lab-management-system-nextjs](https://github.com/zcqiand/lab-management-system-nextjs) @ v0.3.86-20260926 | Praxisprojekt eines Laborverwaltungssystems für das Bauwesen auf Basis von Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, das Geschäftsmodule wie Prüfproben, Prüfpunktkatalog und Berichtsabläufe abdeckt |
| [saas-identity-platform-nextjs](https://github.com/zcqiand/saas-identity-platform-nextjs) @ v0.7.69-20260926 | Praxisprojekt einer SaaS-Plattform für mandantenfähige, einheitliche Identitätsverwaltung auf Basis von Next.js 15 (App Router) / React 19 / TypeScript 5.7 strict / Drizzle ORM, das Mandantenfähigkeit, JWT-Authentifizierung, OAuth-Tokens und Audit-Interception abdeckt |

> Die begleitenden Fall-Repositories sind eigenständig lauffähige Projekte mit eingefrorenen Tags, vollständigen Tests und CI; klonen und loslegen.

## Zu den Codelistings

Alle Codelistings des Buchs sind in diesem Verzeichnis gesammelt und entsprechen den Überschriftenblöcken „代码清单 N-M“ (Listing N-M) im Manuskript.

### Laufzeitumgebung

```bash
# Umgebungsanforderungen: Node.js 18+ (die CLI wird über npm verteilt; das TypeScript SDK setzt eine Node.js-Laufzeit voraus), Python-SDK-Beispiele erfordern Python 3.10+
npm install -g @openai/codex
codex --version
# Die Praxis-Kapitel (Band 4/5) setzen die Fall-Repositories voraus: nach dem Klonen auf den eingefrorenen Tag wechseln, in das Projektverzeichnis gehen und Abhängigkeiten installieren
npm install
```

### Verzeichnisstruktur

```
src/
├── 代码清单2-* … 代码清单41-*   # Kapitel 2–41, insgesamt 176 Listing-Dateien (benannt 「代码清单N-M_ 描述.扩展名」, d. h. ListingN-M_ Beschreibung.Endung)
└── extracted_code_manifest.json   # Index aller Listings (title/lang/chapter_file/line/extracted_file/source)
```
