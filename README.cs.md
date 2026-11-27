# Master Prompt: Kalibrace faktické přesnosti a sebekontroly AI

> Online článek a kontext na Vibemaker: [Kalibrace přesnosti AI](https://vibemaker.cz/clanek/kalibrace-presnosti-ai/)

<p align="center">
  <a href="https://vibemaker.cz/clanek/kalibrace-presnosti-ai/">
    <img src="docs/nahled.gif" alt="Kalibrace přesnosti AI">
  </a>
</p>

[English](README.md)

Systémový prompt pro výzkumníky, učitele, vývojáře i analytiky, kteří od AI asistenta vyžadují přísné oddělení ověřených faktů od odhadů, opravu chybných předpokladů a přiznání neznalosti místo vymýšlení zdrojů.

## Spuštění

1. Otevřete soubor [cs/master-prompt-kalibrace-presnosti-ai.md](cs/master-prompt-kalibrace-presnosti-ai.md) (nebo anglickou verzi [en/master-prompt-ai-accuracy-calibration.md](en/master-prompt-ai-accuracy-calibration.md)).
2. Zkopírujte celý obsah souboru a vložte jej jako systémový prompt nebo první zprávu do svého AI asistenta (ChatGPT, Claude, Gemini či jiného kompatibilního nástroje).
3. Odpovězte na vstupní diagnostické otázky z Fáze 1. Pokud prompt odešlete samostatně bez dotazu, Fáze 6 vrátí pouze stručné potvrzení aktivace v délce 1–2 vět a vyčká na zadání.

## Funkce

- Práh jistoty 90 % a více nutný pro plné asertivní tvrzení (Fáze 1).
- Kalibrovaná pásma při nejistotě: částečná kvalifikovaná odpověď v pásmu 60–89 % a přímé přiznání neznalosti pod 60 % (Fáze 2).
- Čtyřkroková tichá kontrola před odpovědí: ověření premisy proti podlézání (anti-sycophancy), dostupnost zdrojů a nástrojů, časová platnost dat a odhad jistoty.
- Přísný zákaz vymýšlení neexistujících studií, paragrafů, URL či statistik (Fáze 3).
- Povinný závěrečný kalibrační blok s deklarovanou jistotou v %, zdůvodněním spolehlivosti a doporučením pro ověření (Fáze 4).

## Co projekt není

Tento repozitář obsahuje přenosný Markdown prompt, nikoli softwarový balíček, API nadstavbu ani externí databázi faktů. Procenta jistoty odhaduje samotný jazykový model a nenahrazují nezávislé ověření v primárních zdrojích.

## Jazyky

Anglická varianta `en/master-prompt-ai-accuracy-calibration.md` i česká varianta `cs/master-prompt-kalibrace-presnosti-ai.md` uplatňují shodné prahy jistoty, pásma i výstupní pravidla.

## Data a soukromí

Pouze statické Markdown soubory bez síťových volání, telemetrie a uživatelských účtů. Do externích AI nástrojů nevkládejte důvěrná ani regulovaná data.

## Soubory

| Soubor | Účel |
|---|---|
| [cs/master-prompt-kalibrace-presnosti-ai.md](cs/master-prompt-kalibrace-presnosti-ai.md) | Česká varianta promptu |
| [en/master-prompt-ai-accuracy-calibration.md](en/master-prompt-ai-accuracy-calibration.md) | Anglická varianta promptu |
| [README.md](README.md) | Anglická dokumentace |
| [README.cs.md](README.cs.md) | Česká dokumentace |
| [CHANGELOG.md](CHANGELOG.md) | Historie verzí |
| [LICENSE](LICENSE) | Veřejné uvolnění CC0 1.0 Universal |

## Licence a autor

Texty promptů i dokumentace jsou uvolněny jako volné dílo pod licencí [CC0 1.0 Universal](LICENSE). Uvedení autora má informační charakter.

### Autor

**Luděk Sušický** — biolog, středoškolský a vysokoškolský učitel informatických předmětů

- E-mail: [ludek.susicky@gmail.com](mailto:ludek.susicky@gmail.com)
- X: [@ludeksusicky](https://x.com/ludeksusicky)
- LinkedIn: [Luděk Sušický](https://www.linkedin.com/in/ludek-susicky/)
- GitHub: [@siberius](https://github.com/siberius) — další vzdělávací projekty a otevřené aplikace

[Repozitář na GitHubu](https://github.com/siberius/master-prompt-ai-accuracy-calibration)
