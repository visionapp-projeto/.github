<div align="center">

# VISIONAPP

### Reconhecimento facial para apoiar a identificação de pessoas em abordagens policiais

O VisionApp captura o rosto pela câmera do celular, compara com uma base de identidades por similaridade vetorial e retorna os dados da pessoa e a situação da ficha criminal, indicando quando há mandado de prisão em aberto. Toda consulta fica registrada com a matrícula do policial que a fez.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_+_pgvector-4169E1?logo=postgresql&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?logo=minio&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?logo=keycloak&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Traefik](https://img.shields.io/badge/Traefik-24A1C1?logo=traefikproxy&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?logo=sonarqube&logoColor=white)

</div>

---

## Equipe

<table>
  <tr>
    <td align="center"><a href="https://github.com/and3510"><img src="https://github.com/and3510.png?size=100" width="80" alt="Anderson"/><br/><b>Anderson</b></a><br/><sub>@and3510</sub></td>
    <td align="center"><a href="https://github.com/whosbea"><img src="https://github.com/whosbea.png?size=100" width="80" alt="Beatriz"/><br/><b>Beatriz</b></a><br/><sub>@whosbea</sub></td>
    <td align="center"><a href="https://github.com/cristovam10000"><img src="https://github.com/cristovam10000.png?size=100" width="80" alt="Cristovam"/><br/><b>Cristovam</b></a><br/><sub>@cristovam10000</sub></td>
    <td align="center"><a href="https://github.com/gustavodovale"><img src="https://github.com/gustavodovale.png?size=100" width="80" alt="Gustavo"/><br/><b>Gustavo</b></a><br/><sub>@gustavodovale</sub></td>
    <td align="center"><a href="https://github.com/lucascesar1107"><img src="https://github.com/lucascesar1107.png?size=100" width="80" alt="Lucas"/><br/><b>Lucas</b></a><br/><sub>@lucascesar1107</sub></td>
    <td align="center"><a href="https://github.com/Furvos"><img src="https://github.com/Furvos.png?size=100" width="80" alt="Nicolas"/><br/><b>Nicolas</b></a><br/><sub>@Furvos</sub></td>
  </tr>
</table>

## Repositórios

| Repositório | Stack | Responsáveis |
|---|---|---|
| **[visionapp-app-api](https://github.com/visionapp-projeto/visionapp-app-api)** | Python · FastAPI · face_recognition · OpenCV · PostgreSQL/pgvector · MinIO | @and3510 · @whosbea · @cristovam10000 · @gustavodovale · @lucascesar1107 · @Furvos |
| **[visionapp-app-mobile](https://github.com/visionapp-projeto/visionapp-app-mobile)** | Dart · Flutter · Google ML Kit · Keycloak (OIDC + PKCE) | @and3510 · @whosbea · @cristovam10000 · @gustavodovale · @lucascesar1107 |

## Princípios

| | |
|---|---|
| **Consulta auditável** | Cada reconhecimento e cada busca por CPF geram um registro com a matrícula do policial, o resultado e a foto de referência usada |
| **Decisão humana** | Quando a semelhança não é conclusiva, o sistema mostra as identidades possíveis em vez de escolher uma, e o policial decide |
| **Acesso autenticado** | Login via Keycloak com OIDC e PKCE no aplicativo, e a API valida o JWT (RS256) pelas chaves públicas do provedor |
| **Dados separados** | Identidades e fichas criminais ficam em um banco, usuários e registros de consulta em outro, e as imagens faciais no MinIO |

## Arquitetura

```mermaid
flowchart LR
    PM(["Policial"]) --> APP

    subgraph campo["Aplicativo"]
        APP["visionapp-app-mobile<br/>câmera + ML Kit"]
    end

    KC(["Keycloak<br/>OIDC + PKCE"])
    APP <-->|"login"| KC

    APP -->|"foto + JWT via HTTPS"| TRF["Traefik"]
    TRF --> API

    subgraph backend["API"]
        API["visionapp-app-api<br/>CLAHE + vetor de 128 dimensões"]
    end

    API -.->|"valida JWT"| KC

    CRI[("ssp_criminosos<br/>PostgreSQL + pgvector")]
    USR[("ssp_usuarios<br/>registros de consulta")]
    S3[("MinIO<br/>imagens faciais")]

    API -->|"busca por similaridade"| CRI
    API --> USR
    API --> S3
```

| # | Etapa | Módulo |
|:-:|---|---|
| 1 | **Autenticação** | [`visionapp-app-mobile`](https://github.com/visionapp-projeto/visionapp-app-mobile) |
| 2 | **Captura do rosto** | [`visionapp-app-mobile`](https://github.com/visionapp-projeto/visionapp-app-mobile) |
| 3 | **Reconhecimento facial** | [`visionapp-app-api`](https://github.com/visionapp-projeto/visionapp-app-api) |
| 4 | **Consulta da ficha criminal** | [`visionapp-app-api`](https://github.com/visionapp-projeto/visionapp-app-api) |
| 5 | **Exibição do resultado** | [`visionapp-app-mobile`](https://github.com/visionapp-projeto/visionapp-app-mobile) |

## Plataforma e DevOps

**Containers com build multi-stage** · **Traefik com HTTPS automático** · **SonarQube em todo pull request** · **Testes com pytest e cobertura** · **SSO com Keycloak** · **Armazenamento de objetos com MinIO**

## Documentação

Requisitos, fluxo do software, modelo de tabelas e resultados estão no README de cada repositório: **[API](https://github.com/visionapp-projeto/visionapp-app-api)** e **[Mobile](https://github.com/visionapp-projeto/visionapp-app-mobile)**.

---

<div align="center">

<sub>O reconhecimento facial é probabilístico e pode errar. O resultado apresentado pelo VisionApp é um apoio à identificação e não substitui a verificação pelo policial.</sub>

</div>
