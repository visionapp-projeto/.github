# VisionApp

O VisionApp é um sistema de apoio à segurança pública que usa reconhecimento facial para identificar pessoas durante abordagens policiais. O policial tira uma foto pelo aplicativo, a imagem é comparada com uma base de dados cadastrada e o sistema mostra os dados da pessoa (nome, CPF, nome da mãe) e se ela tem pendências judiciais, como mandado de prisão em aberto.

O projeto está dividido em dois repositórios: a API, que faz o reconhecimento facial e guarda os dados, e o aplicativo mobile, que é usado pelo policial em campo.

## Projetos

### VisionApp API

API em Python com FastAPI. Recebe a imagem, extrai a face, gera um vetor facial de 128 dimensões e compara com os vetores já cadastrados. Também faz o cadastro de pessoas e o gerenciamento das fichas criminais.

- Repositório: [visionapp-projeto/visionapp-app-api](https://github.com/visionapp-projeto/visionapp-app-api)
- Tecnologias: Python, FastAPI, OpenCV, dlib, face_recognition, SQLAlchemy, PostgreSQL, MinIO, Keycloak, Docker

Responsáveis:

- Anderson do Vale - [and3510](https://github.com/and3510)
- Beatriz Barreto - [whosbea](https://github.com/whosbea)
- Cristovam Paulo - [cristovam10000](https://github.com/cristovam10000)
- Gustavo do Vale - [gustavodovale](https://github.com/gustavodovale)
- Lucas Cesar - [lucascesar1107](https://github.com/lucascesar1107)
- Nicolas Leao - [Furvos](https://github.com/Furvos)

### VisionApp Mobile

Aplicativo em Flutter usado pelo policial. Faz login, captura a foto pela câmera, envia para a API e exibe o resultado da consulta, com alerta quando existe mandado de prisão ativo.

- Repositório: [visionapp-projeto/visionapp-app-mobile](https://github.com/visionapp-projeto/visionapp-app-mobile)
- Tecnologias: Dart, Flutter, Firebase, Android

Responsáveis:

- Anderson do Vale - [and3510](https://github.com/and3510)
- Beatriz Barreto - [whosbea](https://github.com/whosbea)
- Cristovam Paulo - [cristovam10000](https://github.com/cristovam10000)
- Gustavo do Vale - [gustavodovale](https://github.com/gustavodovale)
- Lucas Cesar - [lucascesar1107](https://github.com/lucascesar1107)

## Como os projetos se conectam

1. O policial faz login no aplicativo mobile.
2. O aplicativo captura a foto e envia para a API.
3. A API identifica a pessoa pelo reconhecimento facial e consulta a ficha criminal.
4. O aplicativo mostra o resultado e avisa se existe mandado de prisão em aberto.
