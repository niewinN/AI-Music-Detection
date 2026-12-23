# Wykrywanie muzyki generowanej przez algorytmy AI

Kod do pracy magisterskiej „Wykrywanie muzyki generowanej przez algorytmy AI na podstawie cech akustycznych i symbolicznych MIDI” (Politechnika Warszawska, WEiTI).

Porównano trzy zestawy cech: akustyczne (185), symboliczne z transkrypcji MIDI (43) oraz ich fuzję, dla czterech klasyfikatorów: regresji logistycznej, SVM, Random Forest i MLP.

## Notatniki

Notatniki działają w Google Colab na zwykłym CPU. Należy je uruchamiać w podanej kolejności.

| Plik | Zawartość | Wynik na Dysku Google (`MyDrive/magisterka/`) |
|---|---|---|
| `01_przygotowanie_danych.ipynb` | pobranie GTZAN, FMA, FakeMusicCaps i SONICS, podział na segmenty 10 s, ujednolicenie | `segments/`, `meta/` |
| `02_cechy_akustyczne.ipynb` | 185 cech akustycznych (librosa) | `features/acoustic_*.csv` |
| `03_cechy_symboliczne.ipynb` | transkrypcja do MIDI (Basic Pitch), 43 cechy symboliczne | `features/symbolic_*.csv`, `midi/` |
| `04_klasyfikacja.ipynb` | dobór hiperparametrów, ocena, fuzja, walidacja krzyżowa, test McNemara | `results/` |
| `05_eksperymenty_dodatkowe.ipynb` | pominięty generator, uogólnianie między zbiorami, ważność cech, ablacja, kompresja MP3 | `results/extra/` |
| `06_wykresy.ipynb` | rysunki do pracy | `results/figures/` |

## Dane

Repozytorium nie zawiera nagrań. Notatnik 01 pobiera je ze źródeł:

- [GTZAN (Kaggle)](https://www.kaggle.com/datasets/andradaolteanu/gtzan-dataset-music-genre-classification), wymaga tokenu Kaggle,
- [FMA](https://github.com/mdeff/fma), podzbiór `fma_small`,
- [FakeMusicCaps (Zenodo)](https://zenodo.org/records/15063698),
- [SONICS (Hugging Face)](https://huggingface.co/datasets/awsaf49/sonics), plik `fake_songs/part_01.zip`.

Zbiór końcowy liczy 11 966 segmentów: 5981 z muzyką ludzką i 5985 z muzyką AI. Eksperymenty używają ziarna losowego 42.
