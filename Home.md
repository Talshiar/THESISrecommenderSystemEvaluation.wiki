Korisni izvori:
1) https://en.wikipedia.org/wiki/Information_retrieval
2) pronaci rad koji ti je ostao doma
3) https://github.com/grahamjenson/list_of_recommender_systems
4) https://github.com/caesar0301/awesome-public-datasets
5) https://en.wikipedia.org/wiki/Folksonomy
6) https://github.com/learning-layers/TagRec/blob/sustainOpt/papers/2014wbsc_bll.pdf
7) http://vanderwal.net/folksonomy.html
8) https://www.microsoft.com/en-us/research/publication/automatic-tag-recommendation-algorithms-for-social-recommender-systems/#
9) folksonomy-based recommender systems http://dl.acm.org/citation.cfm?id=2915824

Izvor flickr podatke: Plangprasopchok, A.; Lerman, K.; and Getoor, L., Growing a Tree in the Forest: Constructing Folksonomies by Integrating Structured Metadata. 2010. In Proceedings of the International Conference on Knowledge Discovery and Data Mining (KDD), July. (bibtex) Presentation

Ideja: Koristiti TagRec ( Towards A Standardized Tag Recommender Benchmarking Framework ) za evaluaciju nekih prethodno implementiranih opce poznatih algoritama (zasnovane na suradnji, zasnovane na sadrzaju) te nekih naprednijih aktualnih algoritama unutar TagRec radnog okvira, kao i probati implementirati vlastitu inacicu preporuciteljskog algoritma za koji treba prvo razraditi specifikaciju i odabrati tip. Koristiti ce se jedan od poznatih i vecih javno dostupnih datasetova, moguce je da ce ga se prethodno trebati prilagoditi specificnom formatu koji na ulazu prima TagRec.

2. Skinuti veci reprezentativni dataset za testiranje ( 20 million ratings and 465,000 tag applications applied to 27,000 movies by 138,000 users. Includes tag genome data with 12 million relevance scores across 1,100 tags. Released 4/2015; updated 10/2016). U TagRec formatu koji kombinira tagove i sadrzi 7159 korisnika i 13168 resursa

Podjela podataka: was split into a training and test set using
the leave-one-out pre-processing method of TagRec (i.e., the latest
bookmark for each user was used for testing and the rest for training).

3. Pokrenuti po nekoliko adekvatnih algoritama za small dataset i probati malo analizirati dobivene rezultate. sto znaci output? metrics definirani:

* Recall - is the fraction of relevant documents that are retrieved
* Precision - is the fraction of retrieved documents PRECISION that are relevant
* F1-score - A single measure that trades off precision versus F MEASURE recall is the F measure, which is the weighted harmonic mean of precision and recall
* Mean Reciprocal Rank - https://en.wikipedia.org/wiki/Mean_reciprocal_rank
* Mean Average Precision - https://en.wikipedia.org/wiki/Information_retrieval#Mean_average_precision
* Normalized Discounted Cummulative Gain - https://en.wikipedia.org/wiki/Discounted_cumulative_gain#Normalized_DCG
* User Coverage -
* Diversity (in case of resource recommendations) - ne koristim
* Serendipity (in case of resource recommendations) - ne koristim

5.6 - pokreni sve ispocetka sa leave-one-out metodom, odaberi to za 5 algoritama ()
6.6 - napisi apstrakt novi u vezi tag recommendera, engl i hrv
7.6 - pocni pisat uvod
8.6 - uvod dokraja

Movielens je wide folksonomy, koristit cemo 10m ratings dataset. Koristit cemo i flickr kao narrow folksonomy za usporedbu.

Flickr dataset ima skoro 5GB (Users 319,686; Tags 1,607,879; Resources 28,153,045; Tag assignments 112,900,000).
Ograničimo kroz kod na prvih milijun tag assignmenta radi brzine izvodjenja.

Nedostaci TagRec frameworka: spor rad sa velikim kolicinama podataka (sve ucitava u memoriju umjesto izvrsavanja u batches, uzima previse memorije, manji bugovi ovisno o koristenim datasetovima zahtijevaju izmjene u source kodu).

Algoritmi koje cemo koristiti: bll_c, cf, fr, mp, mp_u_r, 3LT


iz 3LT dokumenta: However, although these time-dependent approaches have shown to outperform
some of the current state-of-the-art tag recommender algorithms, all of
them ignore well-established and long standing research from cognitive psychology
on how humans process information. Therefore, we try to ll this gap by
investigating tagging mechanisms that aim to mimic peoples' tagging behavior.

