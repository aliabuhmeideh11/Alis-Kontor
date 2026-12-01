# Ali's AI Headquarters — MVP

En första React/Vite-prototyp för ett visuellt AI-kontor med människoliknande robotavatarer.

## Funktioner
- Dashboard och organisationskarta.
- Huvudagenter och underagenter.
- Skapa egna agenter och välj överordnad agent.
- Boss Agent-demofunktion som föreslår en agent utifrån kompetensbehov.
- HR & AI Development med preliminära, regelbaserade kompetensförslag.
- Agentdata sparas i webbläsarens localStorage.
- Exportera agentstrukturen som JSON.

## Kör lokalt
Kräver Node.js 20 eller senare.

```bash
npm install
npm run dev
```

Öppna adressen som Vite visar (normalt http://localhost:5173).

## Bygg
```bash
npm run build
```
Färdig webbplats skapas i `dist/`.

## GitHub
1. Skapa ett nytt GitHub-repository.
2. Lägg upp projektfilerna.
3. Kör `git init`, `git add .`, `git commit -m "Initial AI Headquarters MVP"`.
4. Koppla repositoryt och pusha till GitHub.
5. Publicera exempelvis via Vercel, Netlify eller GitHub Pages.

## Viktig begränsning i denna MVP
Boss Agent och HR-agenten är ännu regelbaserade demonstrationer. De använder inte en riktig språkmodell, kan inte delegera riktiga arbetsuppgifter och har inte tillgång till externa verktyg. För nästa version behövs backend, säker hantering av API-nycklar, agentorkestrering (exempelvis LangGraph), databas/minne, autentisering, loggning och godkännandeflöden.

Lägg aldrig API-nycklar i frontend eller i ett publikt GitHub-repository.

## Säkerhetsprincip
Ali är yttersta beslutsfattare. Boss får föreslå nya roller. HR får föreslå förbättringar. Externa meddelanden, publicering, betalningar, avtal och ändringar av känsliga uppgifter ska kräva godkännande.
