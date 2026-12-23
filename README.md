<div align="center">   
      
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3460,50:16213e,100:1a1a2e&height=210&section=header&text=Cl%C3%A1udio%20Ara%C3%BAjo&fontSize=56&fontColor=ffffff&font=JetBrains%20Mono&animation=fadeIn&fontAlignY=36&desc=Back-end%20Engineer%20%C2%B7%20DevOps%20%C2%B7%20GitOps%20%C2%B7%20AWS&descAlignY=58&descSize=18&descColor=e94560" width="100%" />   
      
</div>      

<div align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&color=e94560&width=900&size=22&center=true&lines=Ol%C3%A1,+eu+sou+o+Cl%C3%A1udio;Back-end+em+Java,+Kotlin+e+Go;Kubernetes,+Helm+e+GitOps+com+ArgoCD;Infraestrutura+AWS+com+Terraform;Do+c%C3%B3digo+ao+cluster" alt="Typing SVG"/>
</div> 

[![My 2026 GitHub Wrapped](https://git-wrapped.com/api/github/wrapped-card?username=Claudio712005&theme=0)](https://git-wrapped.com/profiles/Claudio712005)

<div align="center"> 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/claudiodesenvolvedorjava/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-e94560?style=for-the-badge&logo=vercel&logoColor=white)](https://claudio712005.github.io/portifolio/pt-BR)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:clausilvaaraujo11@gmail.com)
![Location](https://img.shields.io/badge/S%C3%A3o_Paulo_·_Brasil-16213e?style=for-the-badge&logo=googlemaps&logoColor=e94560)

</div>

---

## Sobre

Sou **Back-end Engineer** em São Paulo. Escrevo serviços em **Java**, **Kotlin** e **Go**, e cuido do caminho deles até rodar: imagem, pipeline, **Kubernetes**, **GitOps com ArgoCD** e infraestrutura **AWS em Terraform**.

Gosto de sistema que é "chato" no melhor sentido: previsível, observável e fácil para a próxima pessoa mexer. Isso vale para o código e para o ambiente onde ele roda.

Atualmente estou na **Avanade**, desenvolvendo **APIs reativas para o setor financeiro**, e cursando uma **pós em Arquitetura de Software na FIAP**.

```text
📍 São Paulo, Brasil  ·  🌍 Aberto a remoto (Brasil / Europa)
💼 Backend Engineer Pleno @ Avanade  ·  setor bancário
🎓 Pós em Arquitetura de Software (FIAP)  ·  Eng. de Software (Anhanguera)
🧭 Foco: DevOps, GitOps, AWS e back-end distribuído
```

---

## Projetos em destaque

### ServiceTrack: microsserviços na AWS com GitOps

Plataforma para oficinas mecânicas, com serviços em Kotlin, um BFF e autenticação em Lambda. Cada microsserviço tem repositório, banco, pipeline e manifestos próprios.

```mermaid
flowchart LR
    A[GitHub Actions] -->|publica imagem| B[Amazon ECR]
    A -->|abre PR com a nova tag| C[Git: overlay Kustomize]
    C -->|merge| D[ArgoCD]
    D -->|sincroniza| E[Amazon EKS]
    B -.->|imagem| E
```

- **AWS com Terraform**: VPC, EKS, RDS PostgreSQL, ECR, Lambda, API Gateway com WAF e NLB interno, em ambientes separados de homologação e produção.
- **GitOps**: o pipeline das aplicações não acessa o cluster. O deploy é um PR, e o ArgoCD aplica com *prune* e *self-heal*.
- **Back-end**: arquitetura hexagonal, saga orquestrada e eventos no Kafka com outbox e inbox.

| Repositório | Papel |
|---|---|
| [service-track-aws-iac](https://github.com/Claudio712005/service-track-aws-iac) | Rede, EKS, ArgoCD, API Gateway e Lambda em Terraform |
| [service-track-ordens](https://github.com/Claudio712005/service-track-ordens) | Ordens de serviço e orquestração da saga |
| [service-track-catalogo](https://github.com/Claudio712005/service-track-catalogo) | Catálogo e estoque, com PostgreSQL, MongoDB e Kafka |
| [service-track-bff](https://github.com/Claudio712005/service-track-bff) | Entrada pública que compõe as respostas dos serviços |
| [service-track-lambda](https://github.com/Claudio712005/service-track-lambda) | Autenticação e emissão de JWT em Kotlin e Quarkus |

### Outros projetos

| Repositório | O que mostra |
|---|---|
| [helm-example](https://github.com/Claudio712005/helm-example) | Chart Helm genérico para várias aplicações, HPA, agente OpenTelemetry injetado pelo Kubernetes, Prometheus, Grafana e Jaeger |
| [resilience-reactive-example](https://github.com/Claudio712005/resilience-reactive-example) | API reativa com WebFlux e Resilience4j que continua respondendo quando uma dependência falha |
| [mock-smith](https://github.com/Claudio712005/mock-smith) | Servidor de mocks em Go a partir de contratos OpenAPI, com perfis de caos |

---

## Trajetória

**Avanade** — Backend Engineer Pleno · *abr/2026 – atual*
> APIs REST e BFFs com **Java 21 + Spring WebFlux** e programação reativa (Project Reactor), para consulta de dados financeiros no setor bancário.
> - Ambientes **GitOps com ArgoCD** e evolução de aplicações integradas ao Mainframe.
> - Arquitetura **Hexagonal (Ports & Adapters)**, DDD e Clean Architecture.
> - Resiliência com **Resilience4j** (Circuit Breaker e Retry com backoff exponencial) nas integrações entre microsserviços.
> - Cache com **Redis reativo** no BFF e nos serviços, usando comandos avançados (**JSON.SET**, **SEARCH**) para reduzir chamadas redundantes e latência.
> - Ferramenta interna em **Go** para geração automática de mocks HTTP a partir de contratos OpenAPI, desacoplando o desenvolvimento entre times.

**Stefanini Brasil** — Analista Desenvolvedor · *jan/2024 – abr/2026*
> Setor de energia. Suporte e evolução de sistemas legados de missão crítica, garantindo estabilidade e continuidade do negócio.
> - Gestão de ambientes **Red Hat OpenShift** e atuação como referência técnica do time.
> - Otimizei processos de exportação em sistemas Java legados com **paralelismo e concorrência**, eliminando *timeouts*: relatórios que antes falhavam já a partir de 1 ano de histórico passaram a processar **6+ anos** de dados.
>
> *Trajetória de crescimento: Estágio → Júnior (em 10 meses) → Pleno.*

---

## Stack

**Cloud & Infraestrutura como código**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![EKS](https://img.shields.io/badge/EKS-232F3E?style=flat-square)
![ECR](https://img.shields.io/badge/ECR-232F3E?style=flat-square)
![RDS](https://img.shields.io/badge/RDS-232F3E?style=flat-square)
![Lambda](https://img.shields.io/badge/Lambda-232F3E?style=flat-square)
![API Gateway](https://img.shields.io/badge/API_Gateway-232F3E?style=flat-square)
![VPC](https://img.shields.io/badge/VPC-232F3E?style=flat-square)

**DevOps & GitOps**

![Kubernetes](https://img.shields.io/badge/Kubernetes-02303A?style=flat-square&logo=kubernetes&logoColor=white)
![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?style=flat-square&logo=helm&logoColor=white)
![Kustomize](https://img.shields.io/badge/Kustomize-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)

**Observabilidade**

![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Jaeger](https://img.shields.io/badge/Jaeger-66CFE3?style=flat-square&logo=jaeger&logoColor=black)

**Linguagens**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Frameworks & Runtime**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring WebFlux](https://img.shields.io/badge/Spring_WebFlux-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Project Reactor](https://img.shields.io/badge/Project_Reactor-1a1a2e?style=flat-square&logo=reactivex&logoColor=e94560)
![Quarkus](https://img.shields.io/badge/Quarkus-4695EB?style=flat-square&logo=quarkus&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=gin&logoColor=white)

**Arquitetura & Padrões**

![Hexagonal](https://img.shields.io/badge/Hexagonal_(Ports_&_Adapters)-16213e?style=flat-square)
![Clean Architecture](https://img.shields.io/badge/Clean_Architecture-1a1a2e?style=flat-square)
![DDD](https://img.shields.io/badge/DDD-0f3460?style=flat-square)
![Microservices](https://img.shields.io/badge/Microservices-16213e?style=flat-square)
![Event-Driven](https://img.shields.io/badge/Event--Driven-0f3460?style=flat-square)

**Mensageria & Eventos**

![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)

**Dados & Cache**

![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Testes & Resiliência**

![JUnit5](https://img.shields.io/badge/JUnit5-25A162?style=flat-square&logo=junit5&logoColor=white)
![Mockito](https://img.shields.io/badge/Mockito-78A641?style=flat-square)
![MockK](https://img.shields.io/badge/MockK-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Kotest](https://img.shields.io/badge/Kotest-7F52FF?style=flat-square)
![TDD/BDD](https://img.shields.io/badge/TDD_%26_BDD-25A162?style=flat-square)
![Resilience4j](https://img.shields.io/badge/Resilience4j-1a1a2e?style=flat-square)

---

## Como eu trabalho

Não tenho um manifesto bonito na parede, mas tenho algumas convicções que aparecem no código:

- **Deploy é um commit.** Se o cluster não bate com o Git, quem está certo é o Git.
- **Legibilidade é feature.** Código esperto que ninguém entende em seis meses é dívida, não talento.
- **Teste é contrato, não burocracia.** Se não está testado, está só na esperança — JUnit, Mockito, MockK e companhia entram cedo, não no fim.
- **Resiliência é decisão de design, não remendo.** Circuit breaker, retry e timeout pensados antes da falha, não depois do incidente.
- **Legado merece respeito.** Modernizar sem quebrar quem depende do sistema é metade da engenharia de verdade.

---

## GitHub

<div align="center">

<img width="80%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=claudio712005&theme=radical" />

<img width="32%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=claudio712005&theme=radical" />
<img width="32%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=claudio712005&theme=radical" />
<img width="32%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=claudio712005&theme=radical" />

<img width="80%" src="https://streak-stats.demolab.com/?user=claudio712005&hide_border=true&background=141321&ring=e94560&fire=e94560&currStreakLabel=e94560&sideLabels=a8b2d8&dates=536b8c&currStreakNum=ffffff&sideNums=ffffff&dayLabels=a8b2d8&date_format=M%20j%5B%2C%20Y%5D"/>

</div>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/claudio712005/claudio712005/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/claudio712005/claudio712005/output/github-contribution-grid-snake.svg" />
  <img alt="snake eating my contribution graph" src="https://raw.githubusercontent.com/claudio712005/claudio712005/output/github-contribution-grid-snake.svg" width="100%" />
</picture>

</div>

---

## Formação

- Pós-graduação em **Arquitetura de Software** — FIAP *(em andamento)*
- Graduação em **Engenharia de Software** — Anhanguera *(em andamento)*
- Graduação em **Análise e Desenvolvimento de Sistemas** — SPTech School *(concluída)*

---

<div align="center">

### Aberto a conversas sobre DevOps, cloud, back-end e arquitetura.

**Buscando desafios em FinTech, Banking ou produtos que valorizem arquitetura sólida e impacto real.**

[![LinkedIn](https://img.shields.io/badge/Vamos_conversar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/claudiodesenvolvedorjava/)
[![Email](https://img.shields.io/badge/Me_chamar_no_email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:clausilvaaraujo11@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1a2e,50:16213e,100:0f3460&height=110&section=footer" width="100%" />

</div>
