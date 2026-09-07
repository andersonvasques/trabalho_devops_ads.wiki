# Instalação

## Requisitos

Para executar o projeto é necessário possuir o Docker e Docker Compose instalados na máquina.

## Clonando o projeto

Clone o repositório utilizando Git:

```
git clone https://github.com/andersonvasques/trabalho_devops_ads.git
```

Entre no diretório:

```
cd trabalho_devops_ads
```

## Executando

O projeto pode ser executado utilizando o Docker.

Após clonar o projeto, é necessário rodar o comando:

```
docker compose up -d --build
```

Rodando o comando acima será criado os containers: php, nginx e composer.

Depois acesse no navegador:

http://localhost:8000