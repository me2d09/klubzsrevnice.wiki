## Postup ve zkratce

1. Sehnat min. 1 fotku, upravit na velikost 900x600px a nahrát do složky img/blog.
2. Vytvořit nový soubor ve složce posts. Název musí obsahovat datum publikace, potom název a pak přípona md: `2022-01-01-novy-prispevek.md`
3. Do obsahu vložit:
```
---
layout: post   # to tu musí být
title:  Řevnické děti se dotknou vesmíru  # nadpis, max cca 30 znaků (vyzkoušet)
autor: jitka  # křestní jméno autora, lze nechat prázdné
image: dotkni-se-vesmiru.jpg  # jméno obrázku v adresáři img/blog, velikost 900x600
quote: Bude to pro děti zážitek na celý život.  # citát (nepovinné) - jeho umístění se dělá pomocí <!--quote--> v textu
quotecite: Petr Čermák  # kdo to řekl (nepovinné)
---
Tohle je ukázková aktualita na webu klub zš řevnice.
Text na začátku bude vidět i v souhrnu na první stránce. Doporučuju psát 1-3 věty maximálně!!
Bude tam vše až do značky více (viz další řádek).

<!--vice-->

Sem už se píše vlastní text aktuality, co bude vidět po "rozkliknutí".

Ukázka formátování:

*Kurzíva*, **Tučně**

Odkaz: [google.com](https://www.google.com)

Pokud se do textu vloží značka quote (viz další řádek, bude místo ní citát uvedený v hlavičce)

<!--quote-->

Každá aktualita **musí mít obrázek JPEG velikosti 900x600 px**. Ten nahrát do složky \img\blog a pojmenovat bez mezer a bez háčku. Třeba aktualni_obrazek.jpeg. Název obrázku pak napsat do hlavičky (image)
```