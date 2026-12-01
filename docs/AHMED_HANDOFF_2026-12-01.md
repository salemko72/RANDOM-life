# Predaja Ahmedovom Codexu — LifeSpinner, 1. decembar 2026.

Repozitorij je `salemko72/RANDOM-life`. Zajednička osnova za naredni rad je commit **`edbdc71fa28164efd3474690efceaa2e540153e0`**, dostupan na `codex/salem-dec01-ahmed-handoff`. U njegovoj historiji su i iOS build 11 i tvoja završena grana `codex/ahmed-android12-ios11` na commitu `e1a74a0bdf5b7a576752a938fc9bad45e78a8736`. Tako su Android profil `ads-live-apk`, rezultati provjera i predaja artefakata već u novoj osnovi.

## Šta je u osnovi

- Uređeni meni i profil, šest jezika s oznakom HRV, regionalne mjerne jedinice i naslovi knjiga po jeziku. Kad nedostaje lokalni naslov, aplikacija koristi engleski. Bibliografska provjera 93 privremena engleska naslova ostaje otvorena. [Izvori i ISBN-ovi](../collaboration/sessions/2026-11-25-salem-book-editions-02.md)
- Postepeno blijedenje sadržaja pri skrolanju u detaljima i zaštićen dodir strelice za povratak, stabilizacija povratka iz pozadine, popravak ponovnog Spin zvuka i pravilo oglasa na sljedeći izričit Spin poslije pet završenih vrtnji.
- Slika knjiga sada je uklonjena i s početnog unosa imena. TypeScript, izrada previewa i provjera u Chromiumu na širini 390 px prošli su za unos i spremanje imena, odabir personalizacije, prehrambene opcije i uređivanje profila.

## Postojeći buildovi

| Platforma | Stanje |
| --- | --- |
| iOS 1.1.1 (11) | Arhiva iz `f9a676af09f634b5aaeb818c9e1b0f8db49c0092` prenesena Appleu. Dostupnost testerima još nije potvrđena. [Dokazi i linkovi](../collaboration/sessions/2026-11-25-salem-ios11-01.md) |
| Android 1.1.1 / code 12 | Već postoje provjereni live APK i AAB iz Android osnove `22dd484dd30049802afb63cf9f19b35b06f5fb8f`. Fizički QA i Play stanje su odvojeni. [EAS linkovi, SHA-256 i rezultati](ANDROID12_RELEASE.md) |

Zadnje uklanjanje slike s prvog ekrana nalazi se u zajedničkom sourceu iznad. Navedene binarne datoteke nastale su prije te izmjene.

## Kako nastaviti

1. Provjeri svoj checkout s `git status --short`. Ako već imaš lokalni rad, ostavi ga u njegovom checkoutu i pripremi zaseban worktree iz ove osnove.
2. U svom repozitoriju dohvati granu i otvori svoju novu granu iz pinovanog commita:

   ```sh
   git fetch origin refs/heads/codex/salem-dec01-ahmed-handoff:refs/remotes/origin/codex/salem-dec01-ahmed-handoff
   git switch -c codex/ahmed-next-android edbdc71fa28164efd3474690efceaa2e540153e0
   ```

3. Prvo pročitaj `AGENTS.md`, `collaboration/STATUS.md` i `collaboration/TASKS.md`. Evidentiraj svoj zadatak na GitHubu prije izmjena. Ako tvoja trenutna grana ima dodatne izmjene, prvo usporedi commitove i prenesi samo svoj dio koji ovdje nedostaje.
4. Za provjere pokreni `npm ci`, `npm test`, `npm run typecheck` i `npm run build:preview`. Na fizičkom Androidu provjeri čistu instalaciju i unos imena bez slike, promjenu jezika, knjige online i offline, mjerne jedinice, više Spinova i povratak iz pozadine. Za testiranje oglasa na uređaju koristi testne oglase ili testni uređaj.
5. Ako korisnik zatraži novi Android build, prvo provjeri Play App Bundle Explorer, draftove, EAS inventar, besplatnu kvotu i postojeći signer. Odaberi slobodan `versionCode` prema stvarnom stanju. Iz istog čistog commita napravi APK za uređaj s profilom `ads-test-apk` ili odobrenim `ads-live-apk`, a AAB s odobrenim `ads-live` profilom. Zabilježi source SHA, EAS linkove, SHA-256, potpis i rezultate na uređaju u svom sesijskom zapisu. Prijenos u trgovinu, merge i web ili DB deploy trebaju zasebno odobrenje.
