# Busuioc 1.0.3 pentru Android recent

Joc românesc în care alungi dracii scuturând telefonul cu busuioc în mână.
Jocul original aparține **Concept Apps** (`com.conceptapps.busuiocapp`) și nu mai este disponibil în magazine.

Acest repo conține o versiune **modificată neoficial**, ca să poată fi instalată și rulată pe Android recent (testat pe Android 16, One UI 8).

## Descărcare

Ia fișierul `Busuioc-1.0.3-debug.apk` din secțiunea **Releases** a acestui repo.

SHA-256:

```
2d209b1e2fc698c47f68f8a11520bf2ec420743bf084220aeb75fed0bfecbb5f
```

## Instalare

1. Dacă ai instalată o versiune veche a jocului, dezinstaleaz-o întâi (semnătura s-a schimbat).
2. Descarcă APK-ul pe telefon.
3. Permite instalarea din surse necunoscute pentru aplicația cu care îl deschizi (browser sau manager de fișiere).
4. Deschide fișierul și apasă „Instalează".
5. Dacă telefonul are „Auto Blocker" (Samsung) și blochează instalarea, dezactiveaz-o temporar din Setări → Securitate și confidențialitate.

## Cum se joacă

Apasă **SFINȚEȘTE** și scutură telefonul cât poți de tare timp de 30 de secunde. Cu cât scuturi mai bine, cu atât alungi mai mulți draci și urci în rang, de la „Păgân bine intenționat" până la „Nietzsche".

## Ce am modificat

- Am schimbat `targetSdkVersion` din 21 în 24, pentru că Android 14 și 15 refuză aplicațiile cu valori mai vechi.
- Am adăugat un mic logger de erori: dacă jocul se oprește din cauza unei erori, la următoarea pornire arată un mesaj cu detaliile.
- Am semnat APK-ul cu un certificat de debug generat automat. **Nu este semnătura originală** a dezvoltatorilor.

Codul și resursele jocului nu au fost modificate în rest.

## Limitări

- Funcțiile legate de Facebook (partajare, login) probabil nu mai funcționează, pentru că folosesc un SDK din 2015.
- Jocul e vechi și poate avea probleme pe unele telefoane.
- Nu am nicio legătură cu Concept Apps. Dacă ești autorul și vrei să retrag fișierul, deschide un issue și îl șterg.

## Probleme

Dacă jocul se oprește, deschide un issue și atașează un screenshot cu fereastra „Crash log" care apare la repornire, plus modelul telefonului și versiunea de Android.
