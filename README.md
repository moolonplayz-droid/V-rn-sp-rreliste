# Værn – spærreliste

Dette repo indeholder `revoked.json`, spærrelisten for Værn-adblockeren.

- Værn henter filen én gang om dagen og tjekker, om ens egen aktiveringskode står på listen. Står nummeret der, slår Værn sig fra.
- Filen indeholder kun et tidsstempel, en liste med kodenumre (fx `7`) og en digital underskrift. Der er **ingen persondata** i den: ingen navne, mails eller koder.
- Listen er underskrevet med Ed25519. Kun Isaaks hemmelige nøgle kan lave en gyldig underskrift, så hvis andre ændrer filen, afviser Værn den bare og bruger den sidste gyldige liste.
- Er listen tom (`"serials": []`), er ingen spærret, og alle aktiverede brugere fortsætter som normalt.

Ret ikke filen i hånden. Den laves med `revoke.mjs`, som underskriver den igen.
