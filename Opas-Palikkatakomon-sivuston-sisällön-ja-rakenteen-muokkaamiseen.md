Tämä sivu opastaa mitä ja miten asentaa tarvittavat työkalut Palikkatakomon sivuston sisällön ja rakenteen muokkaamiseen.

## Työkalut

Varmista että sinulla on seuraavat työkalut asennettuna:

* [Git](https://git-scm.com/)
* [Docker](https://www.docker.com/)
* Jokin tekstinkäsittelyohjelma

Lisäksi varmista että sinulla on Github-tunnus, joka on konfiguroitu paikalliseen Git-konfiguraatioosi.

## Työympäristön asentaminen

Lataa repo omalle koneellesi
`
git clone git@github.com:InfamousQ/palikkatakomo_frontpage.git
`

Siirry repo-kansioon.
`
cd palikkatakomo_frontpage
`

Luo kansio `.develop`. Kansio on merkitty `.gitignore` tiedostoon joten se ei näy Git:n tiedostolistauksissa.

Luo tiedosto `.develop/Dockerfile` ja lisää seuraava sisältö siihen:

```Dockerfile
FROM python:3.11-slim

# Install system dependencies 
# (imagemagick is highly recommended for Lektor's image thumbnailing features)
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    imagemagick \
    && rm -rf /var/lib/apt/lists/*

# Set the working directory
WORKDIR /app

# Install Lektor via pip
RUN pip install --no-cache-dir Lektor

# Expose Lektor's default development port
EXPOSE 5000

# Start the server and bind to 0.0.0.0 so it is accessible from your Ubuntu host
CMD ["lektor", "server", "--host", "0.0.0.0"]
```

Luo tiedosto `.develop/docker-compose.yml` ja lisää siihen seuraava sisältö:
```yaml
services:
  lektor:
    build:
      context: ..
      dockerfile: .develop/Dockerfile
    ports:
      - "5000:5000"
    volumes:
      - ../:/app
```

## Käyttö

Voit käynnistää Lektor Docker kontin seuraavalla komennolla:

```shell
docker compose -f .develop/docker-compose.yml up 
```

Voit sulkea Lektor Docker kontin `Ctrl+C` painikkeella taikka ajamalla seuraava komento toisesta komentokehotteesta:

```shell
docker compose -f .develop/docker-compose.yml down
```

Kun Lektor on päällä, voit katsoa paikallisen sisällön tuottamaan versiota `http://localhost:5000` osoitteesta.