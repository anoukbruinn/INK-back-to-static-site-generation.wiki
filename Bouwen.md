## opzet SSG framework



Het proces van static site generation (SSG) is vrij eenvoudig en biedt voordelen zoals snellere laadtijden, beveiliging en eenvoudigere hosting. Hier zijn de basisstappen om static site generation toe te passen op een website:

1.  Kies een SSG-framework:
Selecteer een static site generation-framework. Svelte/Svelte-kit
2. Installeer de benodigde tools:
Installeer de tools die nodig zijn voor het gekozen framework. Dit kan Node.js zijn voor bepaalde frameworks zoals Gatsby en Next.js, of Go voor Hugo. Volg de installatie-instructies op de officiële website van het gekozen framework.
3. Maak een nieuw project:
Creëer een nieuw project met behulp van het SSG-framework naar keuze. Dit kan gedaan worden met een commando in de terminal, bijvoorbeeld:

```

npx create-react-app my-static-site

```

4. Bouw de inhoud van je site:
Begin met het maken van de inhoud van je website. In veel SSG-frameworks wordt de inhoud opgeslagen in eenvoudige bestandsstructuren zoals Markdown-bestanden. Dit maakt het gemakkelijk om content te schrijven en te beheren.
5. Gebruik sjablonen:
Maak gebruik van sjablonen om de structuur van je site te definiëren. Sjablonen helpen je om herbruikbare componenten te maken en de lay-out van je pagina's te beheren.
6. Genereer de site:
Gebruik het commando om je site te genereren. Dit proces zal de inhoud van je site omzetten in statische HTML-bestanden. Bijvoorbeeld:

```
npm run build

```
7. Host de gegenereerde bestanden:
De gegenereerde bestanden in de 'build' (of een vergelijkbare) map zijn de statische bestanden van je website. Deze bestanden kun je hosten op verschillende platforms, zoals Netlify, Vercel, GitHub Pages, of een andere hostingprovider naar keuze.
8. Automatiseer het bouwproces (optioneel):
Je kunt overwegen om het bouwproces te automatiseren door gebruik te maken van CI/CD-tools (Continuous Integration/Continuous Deployment). Hierdoor wordt je site automatisch bijgewerkt wanneer je wijzigingen aanbrengt in de broncode.