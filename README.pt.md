# LocalMetrics

![.NET](https://img.shields.io/badge/.NET-10.0-512BD4)
[![CI](https://github.com/louresb/LocalMetrics/actions/workflows/build-and-test.yml/badge.svg?branch=main)](https://github.com/louresb/LocalMetrics/actions/workflows/build-and-test.yml?query=branch%3Amain)

LocalMetrics é uma prova de conceito multiplataforma que coleta o uso de CPU, memória e disco da máquina em que é executada. Um único processo nativo do ASP.NET Core disponibiliza um dashboard Blazor em tempo real, uma API JSON e um endpoint compatível com Prometheus.

## Dashboard

<p align="center">
  <img src="https://raw.githubusercontent.com/louresb/LocalMetrics/main/docs/media/localmetrics-dashboard.gif" alt="Protótipo original do LocalMetrics executando no macOS e exibindo métricas de CPU, memória e disco em tempo real" width="600" />
</p>

<p align="center"><sub>Protótipo original executando no macOS sob carga.</sub></p>

## Arquitetura

~~~mermaid
flowchart LR
    OS["Windows, Linux ou macOS"] --> Collector["Coletor nativo da plataforma"]
    Collector --> Cache["Cache em memória de 5 segundos"]
    Cache --> Host["ASP.NET Core host"]
    Host --> UI["Dashboard Blazor"]
    Host --> JSON["API JSON"]
    Host --> Prometheus["Endpoint Prometheus"]
    NGINX["Proxy NGINX opcional"] --> Host
~~~

- Coletores específicos de cada plataforma leem as métricas da máquina por meio de APIs e utilitários do sistema operacional.
- `SystemMetricsService` compartilha uma amostra em cache entre todas as saídas.
- O dashboard mantém um histórico curto em memória para seus gráficos em tempo real.
- A lógica central de coleta é isolada do host web e coberta por testes.
- O NGINX permanece como um exemplo opcional de proxy reverso; a coleta de métricas sempre é executada nativamente na máquina monitorada.

## Executar localmente

Requisitos:

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0), versão 10.0.300 ou mais recente
- Docker, apenas para o proxy NGINX opcional

Inicie o LocalMetrics na máquina que deseja monitorar:

~~~bash
dotnet run --project src/LocalMetrics.App
~~~

Acesse `http://localhost:5050`.

Para colocar o NGINX à frente da aplicação nativa, permita que o contêiner do proxy consiga acessá-la:

~~~bash
dotnet run --project src/LocalMetrics.App -- --urls http://0.0.0.0:5050
docker compose up --build
~~~

Em seguida, acesse `http://localhost`. Use a vinculação acessível pelo contêiner apenas em uma máquina de desenvolvimento confiável com um firewall adequado.

## Endpoints

| Endpoint | Finalidade |
| --- | --- |
| `GET /api/systemmetrics` | Amostra atual de CPU, memória e disco em JSON |
| `GET /metrics` | A mesma amostra no formato de texto do Prometheus |
| `GET /swagger` | Documentação interativa da API no ambiente Development |

## Testes e CI

~~~bash
dotnet test LocalMetrics.sln --configuration Release
~~~

O GitHub Actions compila a solução, executa os testes e exercita o coletor nativo no Linux, Windows e macOS.

## Escopo

O LocalMetrics monitora uma máquina e intencionalmente não mantém histórico de telemetria. É uma demonstração focada em coleta nativa multiplataforma, design de APIs ASP.NET Core, integração com Prometheus e uma interface Blazor renderizada no servidor — não é um substituto para uma plataforma de observabilidade em produção.

Contribuições e relatos de bugs são bem-vindos por meio de issues e pull requests.
