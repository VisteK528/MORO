# Sprawozdanie MORO

## Struktura

```
main.tex        # preambuła, strona tytułowa, spis treści i lista \include rozdziałów
chapters/       # jeden plik na rozdział, bez preambuły, zaczyna się od \chapter{...}
images/         # rysunki
```

## Kompilacja (Docker)

```bash
docker compose run --rm latex                              # buduje main.pdf
docker compose run --rm latex latexmk -pvc -view=none      # przebudowuje przy każdym zapisie (Ctrl-C kończy)
docker compose run --rm latex latexmk -c                   # sprząta pliki pośrednie (-C usuwa też PDF)
docker compose run --rm latex bash                         # powłoka w kontenerze
```

Pierwsze uruchomienie pobiera obraz (kilka GB), kolejne trwają sekundy.

Jeśli Twój UID/GID to nie 1000, przekaż je, żeby pliki wyjściowe nie należały do roota:

```bash
DOCKER_UID=$(id -u) DOCKER_GID=$(id -g) docker compose run --rm latex
```

Flagi `latexmk` (pdflatex, `-halt-on-error`, plik `main.tex`) są w `.latexmkrc`.
