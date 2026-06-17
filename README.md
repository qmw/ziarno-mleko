# Ziarno & Mleko — strona wizytówkowa

Przykładowa strona wizytówkowa kameralnej kawiarni i cukierni „Ziarno & Mleko"
z siedzibą w Krakowie. Projekt wykonany jako element portfolio stronainternetowa.biz.

## Styl i design

- **Paleta:** mleczna biel (#faf6ef), mokka/brąz (#6f4e37), karmel (#c8956a),
  szałwiowa zieleń (#9cae8f), ciemny tekst (#34291f)
- **Fonty:** Quicksand (nagłówki), Karla (tekst), Caveat (akcenty odręczne)
- **Charakter:** przytulny, ciepły, pastelowy, ręczne akcenty, miękkie kształty

## Sekcje

1. **Nawigacja** — fixed, logo + CTA, menu mobilne
2. **Hero** — pełnoekranowe zdjęcie wnętrza, hasło, CTA
3. **O nas** — historia kawiarni, kolaż zdjęć, statystyki
4. **Oferta** — menu z tabs (kawa / wypieki / śniadania) z cenami w zł
5. **Galeria** — grid zdjęć z lightboxem
6. **Opinie** — 4 karty z ocenami gości
7. **Kontakt** — godziny otwarcia, dane kontaktowe, mapa OpenStreetMap
8. **Footer** — linki, dane, credit stronainternetowa.biz

## Stack technologiczny

- **Astro 5** — framework SSG
- **Tailwind CSS 4** — stylowanie przez `@tailwindcss/vite`
- **Google Fonts** — Quicksand, Karla, Caveat

## Komendy

```bash
npm install       # instalacja zależności
npm run dev       # serwer deweloperski (localhost:4321)
npm run build     # build produkcyjny do katalogu dist/
npm run preview   # podgląd buildu produkcyjnego
```

## Hosting

Gotowy do wdrożenia na [Vercel](https://vercel.com) — wystarczy połączyć
repozytorium z projektem Vercel, a deploy dzieje się automatycznie.
