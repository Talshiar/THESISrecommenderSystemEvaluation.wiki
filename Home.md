Korisni izvori:
1) https://en.wikipedia.org/wiki/Information_retrieval
2) pronaci rad koji ti je ostao doma
3) https://github.com/grahamjenson/list_of_recommender_systems
4) https://github.com/caesar0301/awesome-public-datasets
5) https://en.wikipedia.org/wiki/Folksonomy

Ideja: Koristiti TagRec ( Towards A Standardized Tag Recommender Benchmarking Framework ) za evaluaciju nekih prethodno implementiranih opce poznatih algoritama (zasnovane na suradnji, zasnovane na sadrzaju) te nekih naprednijih aktualnih algoritama unutar TagRec radnog okvira, kao i probati implementirati vlastitu inacicu preporuciteljskog algoritma za koji treba prvo razraditi specifikaciju i odabrati tip. Koristiti ce se jedan od poznatih i vecih javno dostupnih datasetova, moguce je da ce ga se prethodno trebati prilagoditi specificnom formatu koji na ulazu prima TagRec.

1. SKinuo MovieLens small dataset (Small: 100,000 ratings and 1,300 tag applications applied to 9,000 movies by 700 users. Last updated 10/2016.), convertao ga u TagRec format, zatim pokrenuo split_8020 za splitanje u training i test datasetove. Prvi koristeni algoritam je bll+c baziran na act-r teoriji (Kowald, ...).
2. Skinuti veci reprezentativni dataset za testiranje ( 20 million ratings and 465,000 tag applications applied to 27,000 movies by 138,000 users. Includes tag genome data with 12 million relevance scores across 1,100 tags. Released 4/2015; updated 10/2016).

Podjela podataka: was split into a training and test set using
the leave-one-out pre-processing method of TagRec (i.e., the latest
bookmark for each user was used for testing and the rest for training).

3. Pokrenuti po nekoliko adekvatnih algoritama za small dataset i probati malo analizirati dobivene rezultate. sto znaci output? metrics definirani:

*     Recall - 
*     Precision
*     F1-score
*     Mean Reciprocal Rank
*     Mean Average Precision
*     Normalized Discounted Cummulative Gain
*     User Coverage
*     Diversity (in case of resource recommendations)
*     Serendipity (in case of resource recommendations)


