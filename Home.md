Korisni izvori:
1) https://en.wikipedia.org/wiki/Information_retrieval
2) pronaci rad koji ti je ostao doma
3) https://github.com/grahamjenson/list_of_recommender_systems
4) https://github.com/caesar0301/awesome-public-datasets

Ideja: Koristiti TagRec ( Towards A Standardized Tag Recommender Benchmarking Framework ) za evaluaciju nekih prethodno implementiranih opce poznatih algoritama (zasnovane na suradnji, zasnovane na sadrzaju) te nekih naprednijih aktualnih algoritama unutar TagRec radnog okvira, kao i probati implementirati vlastitu inacicu preporuciteljskog algoritma za koji treba prvo razraditi specifikaciju i odabrati tip. Koristiti ce se jedan od poznatih i vecih javno dostupnih datasetova, moguce je da ce ga se prethodno trebati prilagoditi specificnom formatu koji na ulazu prima TagRec.

1. SKinuo MovieLens small dataset, convertao ga u TagRec format, zatim pokrenuo split_8020 za splitanje u training i test datasetove.