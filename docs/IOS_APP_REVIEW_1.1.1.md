# LifeSpinner 1.1.1 (12) — odgovor na Apple Guideline 2.1

Apple je za prijavu 0.23.0 (2) zatražio dodatne informacije. Trenutni kandidat za pregled je build 12 s pravim AdMob oglasnim jedinicama. Postojeća snimka prikazuje build 11. [Appleova prijava](https://appstoreconnect.apple.com/apps/6830084481/distribution/reviewsubmissions/details/ae95e7a8-1f5e-42e1-9cc3-7599b8b43157)

## Prije kopiranja bilješki

- Zamijeni polja u uglatim zagradama. Najsigurnije je snimiti build 12. Ako koristiš postojeću snimku, napiši da prikazuje build 11 i navedi razlike s buildom 12. Provjeri da se video može otvoriti bez prijave i da je snimljen na fizičkom iPhoneu s najnovijim iOS-om koji Apple traži. Snimka treba početi otvaranjem aplikacije i pokazati uobičajen tijek. Ako pokazuje brisanje lokalnog profila, opiši ga kao brisanje podataka s uređaja.
- U odgovoru na šestu točku navedi samo stvarno potvrđene izvore, prava ili dokumentaciju. Provjera trećih izvora i prava na sadržaj još je otvorena. [Evidencija](IOS_ADMOB_HANDOFF.md#rights-001--otvoreni-izvori-tekstovapodataka)
- U App Store Connectu otvori odbijenu prijavu, klikni **Edit** uz iOS App i pronađi polje **Version** na stranici verzije. Ako je dostupno za uređivanje, upiši **1.1.1** i spremi. Zatim u odjeljku **Build** dodijeli **12**, a tekst ispod zalijepi u **App Review Information → Notes**. Appleove odgovore o privatnosti, ocjeni dobi i ostala obavezna polja provjeri prema buildu 12. **Update Review** i **Resubmit to App Review** dolaze nakon provjere cijele prijave.

## English draft for App Review Information → Notes

Hello App Review,

Thank you for your message regarding Guideline 2.1. This submission is LifeSpinner version 1.1.1, build 12.

1. **Demo video**. This recording shows build [actual recorded build number] on a physical iPhone running iOS [version]. It begins at launch and demonstrates the regular user flow. Video: [reviewer-accessible URL]. [If using the build 11 video, add: The video shows the previous TestFlight build. Build 12 uses production ad units and removes the decorative book image from the opening name-entry screen.]

2. **Purpose and audience**. LifeSpinner helps people decide what to cook, read, watch, or do. It offers suggestions in five categories: Eat, Read, Watch, Move, and Go. The intended audience is ages 16 and up. Users can personalize recommendations and save suggestions on their device.

3. **Access and setup**. Launch the app, enter a name or nickname, and tap Continue. Choose Continue without profiling for the shortest path, or Personalize my suggestions to set preferences. Tap Spin or choose a category. Open the result for details and use the heart button to save it. Open the menu and choose Saved picks to revisit it. No account, password, demo credentials, or sample file is required. Under My profile, Delete profile & data clears the profile and associated local data on the device.

4. **External services**. The app uses a Cloudflare-hosted editorial catalog and bundles a reserve catalog for offline use. Google Mobile Ads and Google User Messaging Platform provide ads and applicable ad privacy choices. Build 12 is configured with production Google AdMob ad units. Some suggestions link to external providers for reading or viewing. The app does not require external sign-in or offer in-app purchases.

5. **Regional behavior**. The same recommendation and saved-pick features are available across regions. The user can change the display language and measurement units. Ad consent and ad availability can vary by location. External providers may restrict access to their own services by country.

6. **Third-party materials and documentation**. [List the relevant source, license or authorization documentation for the material included in this build, or explain its scope once verified.]

Thank you for reviewing LifeSpinner.
