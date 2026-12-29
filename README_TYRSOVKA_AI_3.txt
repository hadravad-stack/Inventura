TYRSOVKA AI 3.0 – příprava na OpenAI API

SOUBORY
- tyrsovka_inventura_v6.html: aplikace pro lokální testování; lokální analytika funguje i bez serveru.
- tyrsovka-ai-server.mjs: zabezpečený backend, který volá OpenAI Responses API.
- package.json: závislosti a start serveru.
- .env.example: šablona proměnných prostředí.

DŮLEŽITÉ
API klíč nikdy nevkládej do HTML ani do pole v aplikaci. Patří pouze do proměnné OPENAI_API_KEY na serveru.
OpenAI API je samostatně účtované podle API účtu a využití; před spuštěním zkontroluj billing/limity.

SPUŠTĚNÍ SERVERU (na počítači nebo hostingu s Node.js)
1. Zkopíruj .env.example na .env.
2. Do .env vlož OPENAI_API_KEY a vytvoř dlouhý náhodný APP_TOKEN.
3. Nastav ALLOWED_ORIGIN na doménu aplikace (pro lokální test může být *; produkčně omez na konkrétní doménu).
4. V této složce spusť: npm install
5. Spusť: npm start
6. Server musí být dostupný přes HTTPS. Endpoint chatu: https://TVUJ-SERVER/api/chat
   Health check: https://TVUJ-SERVER/health

NASTAVENÍ V APLIKACI
V chatu Tyršovka AI otevři ⚙ Připojení AI, vlož URL endpointu /api/chat a APP_TOKEN, ulož.
Testovací tlačítko ověří /health.

POZNÁMKY
- Samotné otevření HTML souboru nespustí OpenAI. Bez nakonfigurovaného backendu funguje lokální analytický režim.
- Server chrání endpoint přístupovým tokenem a omezuje počet požadavků na IP; pro ostrý provoz přidej autentizaci uživatelů, logování bez citlivých dat a přísné CORS omezení.
- Model je konfigurovatelný přes OPENAI_MODEL; výchozí hodnota odpovídá příkladu z aktuálního OpenAI quickstartu. Pokud daný model není v API účtu dostupný, nastav jiný podporovaný model.
