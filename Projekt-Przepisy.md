# "Przepisy"


## Problem

Jak wyciągać składniki z kuchennych przepisów i je agregować? Jak z listy posiłków zrobić liste
zakupów?

Informacja na temat ostatnich postępów i zmian w projekcie znajduje się na stronie [[Notatki ze spotkań]]

## Inne rozwiązania

"Wyciąganie" składników i ich ilości z przepisów w języku angielskim:
- New York Time miał małe podejście: 
  [Extracting Structured Data From Recipes Using Conditional Random Fields](https://open.blogs.nytimes.com/2015/04/09/extracting-structured-data-from-recipes-using-conditional-random-fields/)

- Czytałem o startupie: [Grouping products and naming groups](https://ai.stackexchange.com/questions/9494/grouping-products-and-naming-groups)

  > As far as I am aware there is not really much written about this kind of work. The main advice
  > I can give you is to look at as many recipes as possible to get an idea for what you will 
  > encounter, and cut corners wherever possible -- it's a big job to do it perfectly, and you can
  > get very far by using simple methods.

- Problem wydaje się dosyć popularny, rozwiązania mniej ;-)
  - https://stackoverflow.com/questions/46596821/how-to-identify-patterns-inside-a-text-and-categorize-them
  - https://stackoverflow.com/questions/12413705/parsing-natural-language-ingredient-quantities-for-recipes
  - https://stackoverflow.com/questions/203684/how-can-i-use-nlp-to-parse-recipe-ingredients

## Dane

* **Przepisy**: [jadlonomia.com](http://www.jadlonomia.com/), [kuchnialidla.pl](http://kuchnialidla.pl),
  [kwestiasmaku.com](https://kwestiasmaku.com)
* **Produkty**: [frisco.pl](https://frisco.pl) ([dump](https://commerce.frisco.pl/api/integration/feeds/public?language=pl) 
  udostępniany przez firmę)

## ML

- **Custom entity extraction**: liczby, jednostki, produkty i reszta w jakiś sposób muszą być wyciągnięte.
- **Entity linking**:  Skąd wiemy, że "pomidory" i "dojrzałe pomidory" są o tym samym produkcie? Albo jak łączymy składnik z encją produktu? W jaki sposób odróżniamy, ze pomidory i puszka pomidorów odnoszą się do różnych produktów?

## Wyzwania

* **Niejednoznaczność**:

  - Jedna linijka może zawierać kilka składników: "4 szklanki mąki pszennej, tradycyjnej lub orkiszowej",
    "4 łyżki masła (ja użyłam roślinnej margaryny dobrej jakości)"
  - Synonimy: kumin -> kmin rzymski
  - Brak produktu w bazie produktów: 6 młodych, umytych gałązek sosny
  - Kilka produktów pasujących do jednego składnika: "1 puszka pomidorów" to
    "Pomidory całe w puszce", "Pomidory krojone w puszce".
  - Czasem partial match też może być dobry: dla "1/2 łyżeczki ekstraktu waniliowego" idealne
    dopasowanie to "https://www.frisco.pl/pid,43169/n,nielsen-massey-ekstrakt-waniliowy-madagascar-bourbon/stn,product", 
    ale są też tańsze alternatywy: "https://www.frisco.pl/pid,89505/n,delecta-aromat-do-ciast-waniliowy/stn,product"

* **Ewaluacja**: 

  - Ocena rozwiązań wymaga dużo pracy z ręcznym anotowaniem korpusów
   
* **Język polski**
  
  - Niektóre elementy NLP wymagają dobrego wsparcie do shallow parsing, np. CRF wymaga POS tagging, a nie znalazłem dobrych darmowych narzędzi w Pythonie, które to robią.

## Dotychczasowe efekty

1. [Scrapery i parsery do przepisów i produktów](https://github.com/dzieciou/shopping-lists).
2. [Stemmer do języka polskiego w Pythonie](https://github.com/dzieciou/pystempel).
3. [Ewaluacja Ingredient-Product Matching w opaciu o TF/IDF](https://github.com/dzieciou/shopping-lists/blob/master/Ingredient-Product%20Matching.ipynb)

