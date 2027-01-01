# NewLife.Presto — driver ADO.NET para Presto/Trino

[![AOT](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/aot.yml/badge.svg?label=AOT)](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/aot.yml)
![GitHub License](https://img.shields.io/github/license/NewLifeX/NewLife.Presto?logo=github)
![NuGet Downloads](https://img.shields.io/nuget/dt/NewLife.Presto?logo=nuget)
![NuGet](https://img.shields.io/nuget/v/NewLife.Presto?logo=nuget)
![NuGet prerelease](https://img.shields.io/nuget/vpre/NewLife.Presto?label=dev%20nuget&logo=nuget)
[![test](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/test.yml/badge.svg?branch=master)](https://github.com/NewLifeX/NewLife.Presto/actions/workflows/test.yml)
[![locales](https://img.shields.io/badge/locales-33-2ea44f?logo=dotnet)](Doc/多语言本地化.md)
![platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-blue)
![arch](https://img.shields.io/badge/arch-x64%20%7C%20arm64%20%7C%20loongarch64%20%7C%20riscv64-orange)
[![contributors](https://img.shields.io/github/contributors/NewLifeX/NewLife.Presto?logo=github)](https://github.com/NewLifeX/NewLife.Presto/graphs/contributors)

<!-- lang:start -->
🌐 [English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Español](README.es.md) | [Deutsch](README.de.md) | [日本語](README.ja.md) | [Français](README.fr.md) | [Русский](README.ru.md) | [한국어](README.ko.md) | [العربية](README.ar.md)
<!-- lang:end -->

**NewLife.Presto** é um driver ADO.NET em C# puro para PrestoDB e Trino da equipe NewLife. Ele usa o protocolo cliente HTTP REST v1 oficial, depende apenas de `NewLife.Core` com **zero dependências de terceiros**, inclui **33 idiomas de execução**, oferece suporte de `net45` a `net11` e está **pronto para NativeAOT** em `net8.0+`. PrestoDB e Trino compartilham um único pacote; `Protocol=Trino` (ou `TrinoHeaders=true`) alterna os cabeçalhos de solicitação.

> **Estado do projeto**: implementado e testado — driver ADO.NET principal mais provedores EF Core e EF6 somente leitura, entregues como três pacotes NuGet pelo mesmo pipeline de publicação. 574 testes unitários do núcleo, testes dos provedores EF e integração real com Trino/PrestoDB passam; o Spooling cobre segmentos JSON não compactados e, caso contrário, recorre ao protocolo direto. Ver a [lista de funções](Doc/功能清单.md).

**Conteúdo**: [Início rápido](#início-rápido) · [Por que NewLife.Presto](#por-que-newlifepresto) · [Comparação e benchmarks](#comparação-e-benchmarks) · [Principais recursos](#principais-recursos) · [Suporte de plataformas](#suporte-de-plataformas) · [Localização](#localização) · [Documentação](#documentação) · [Contribuição](#contribuição) · [Mapa do ecossistema](#mapa-do-ecossistema) · [Equipe](#equipe) · [Licença](#licença)

---

## Início rápido

```bash
dotnet build NewLife.Presto.slnx -c Release
dotnet test UnitTest/UnitTest.csproj -c Release
dotnet run --project AotSmoke/AotSmoke.csproj -c Release -- --no-db
```

```text
Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test;Password=xxx
```

```csharp
using NewLife.Presto;

using var conn = new PrestoConnection(
    "Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test;Password=xxx");
await conn.OpenAsync();

using var cmd = conn.CreateCommand();
cmd.CommandText = "select count(*) from tpch.tiny.nation where nationkey > @minKey";
cmd.Parameters.Add(new PrestoParameter("@minKey", 0));

var count = await cmd.ExecuteScalarAsync();
```
```csharp
// Entity Framework Core (read-only)
using Microsoft.EntityFrameworkCore;
using NewLife.Presto.EntityFrameworkCore;

var options = new DbContextOptionsBuilder<MyDbContext>()
    .UsePresto("Host=localhost;Port=8080;Catalog=hive;Schema=default;User=test")
    .Options;
```
```csharp
// Entity Framework 6 (read-only)
using System.Data.Entity;
using NewLife.Presto.EntityFramework;

DbConfiguration.SetConfiguration(new PrestoEFConfiguration());
```

---

## Por que NewLife.Presto

- **Um pacote para PrestoDB e Trino**: a mesma implementação de protocolo, com cabeçalhos `X-Presto-*` / `X-Trino-*` escolhidos por configuração.
- **XCode primeiro**: fábrica, aliases de string de conexão, parâmetros `@`, metadados e limites de capacidade projetados para o modelo Presto do XCode.
- **Zero dependências de terceiros**: apenas `NewLife.Core`; JSON, HTTP e logs vêm da BCL ou da pilha NewLife.
- **Todos os frameworks e plataformas**: `net45` ~ `net11`, Windows / Linux / macOS, x64 / arm64, além de LoongArch64 e musl em builds de observação.
- **33 idiomas de execução**: exceções, logs e metadados do driver localizados, com inglês como origem e fallback.
- **Pronto para NativeAOT**: sem reflexão em tempo de execução nos codecs de protocolo ou tipos; teste AOT em cada plataforma suportada.

## Comparação e benchmarks

Na mesma rodada de medições, comparamos este driver com os demais drivers .NET ADO.NET de Presto/Trino e com uma linha de base HTTP v1 sem abstração: um processo, o mesmo SQL, mediana de três execuções, em Trino 476 e PrestoDB 0.300.

| Aspecto | Resultado |
|---------|-----------|
| Latência de consulta | A menor ou empatada do grupo ADO em todos os cenários de consulta, da conexão mais primeira consulta até a varredura de 15.000 linhas e a tabela larga de 16 colunas, com a maior vantagem nas varreduras |
| Alocação gerenciada | A menor em todos os cenários e abaixo da linha de base HTTP: 9%–52% do concorrente mais rápido |
| Concorrência de 8 vias | No nível ou um pouco abaixo da linha de base HTTP; um pouco abaixo do concorrente mais rápido no Trino e um pouco acima no PrestoDB |
| Ambiente | Loopback local, texto simples, sem autenticação; a ordem se mantém entre rodadas e os valores absolutos variam 20%–80% |

São medições próprias de um único ambiente. Tabelas completas, método e reprodução estão em [性能测试](Doc/性能测试.md); versões dos pacotes e a matriz de recursos, em [竞品分析](Doc/竞品分析.md).

**Trade-offs e limites**

- Transações, DDL, colunas de identidade e procedimentos armazenados ficam fora do escopo do driver; os provedores EF Core e EF6 são somente leitura e recusam gravações e migrações.
- O spooling cobre apenas segmentos JSON sem compressão; outras codificações voltam ao protocolo direto.
- A análise de fluxo UTF-8 existe apenas em `net6.0+`; `net45`, `net461` e `netstandard2.x` usam o caminho de dicionário e alocam mais.
- Ainda fora do benchmark: throughput após publicação AOT, células acima de 64 KB e gateways JWT/OAuth2 reais.
- O escopo é ADO.NET e provedores EF somente leitura; não há API de consulta no estilo SDK.

## Principais recursos

<details>
<summary><b>Conexão e protocolo</b> (6 itens)</summary>

| Recurso | O que oferece |
|---------|---------------|
| Aliases de string de conexão | `Host`/`Server`/`Data Source`, `Catalog`/`Database`, `Schema`/`Owner` e sintaxe XCode |
| Cabeçalhos PrestoDB / Trino | `Protocol=Presto` por padrão; `Protocol=Trino` ou `TrinoHeaders=true` para Trino 351+ |
| Contexto de sessão | Catalog, schema, usuário, origem, fuso horário, propriedades de sessão e cabeçalhos personalizados |
| Autenticação | Basic, JWT/Bearer, credenciais de cliente OAuth2 e cabeçalhos de gateway personalizados, sem segredos nos logs |
| TLS e proxies | Validação estrita de certificados por padrão; exceção explícita para CAs privadas |
| Transporte HTTP compartilhado | Reutiliza `HttpClient` por endpoint, com proxy, compactação e tempos limite |

</details>

<details>
<summary><b>Consultas e tipos</b> (8 itens)</summary>

| Recurso | O que oferece |
|---------|---------------|
| Ciclo de vida da instrução | `POST /v1/statement`, polling de `nextUri` e detecção de conclusão |
| Estados compatíveis com versões futuras | Estados são strings; novos estados do servidor não quebram a análise |
| Repetição transitória | 429/502/503/504 com `Retry-After` ou backoff exponencial |
| Parâmetros `@name` | Substituição no cliente que ignora strings, identificadores e comentários |
| Fidelidade de tipos | Booleano, inteiro, decimal, data/hora, timestamp with time zone, UUID, IP e binário |
| Tipos complexos | `array`/`map`/`row` retornam strings brutas por padrão; `ComplexTypes=Structured` retorna `object[]` e dicionários |
| `DbBatch` (.NET 6+) | Comandos em lote sequenciais, linhas afetadas somadas e cancelamento propagado para o lote inteiro |
| Spooling (Trino 466+) | `Spooling=true` solicita segmentos JSON sem compressão, baixa do armazenamento de objetos e confirma |

</details>

<details>
<summary><b>Integração e diagnóstico</b> (6 itens)</summary>

| Recurso | O que oferece |
|---------|---------------|
| `GetSchema` | `MetaDataCollections`, `Tables`, `Columns`, `DataTypes` |
| Integração com XCode | Troca para o driver padrão com fallback para o anterior; sem promessas de transação, DDL ou auto-incremento |
| Localização | 33 idiomas de execução, gerados em tempo de compilação e compatíveis com AOT |
| Diagnóstico | ID da consulta, código de erro, SQLState e duração preservados em exceções e logs; API de diagnóstico de consultas e nós somente leitura |
| OpenTelemetry | `ActivitySource("NewLife.Presto")` em frameworks modernos |
| Empacotamento | Nome forte, SourceLink, pacote de símbolos e README.nuget.md |

</details>

## Suporte de plataformas

| Área | Suportado |
|------|-----------|
| Sistemas operacionais | Windows, Linux (glibc e musl), macOS |
| Arquiteturas | x64, arm64; LoongArch64 e riscv64 por builds de observação |
| Frameworks de destino | net45, net461, netstandard2.0, netstandard2.1, net6.0, net8.0, net10.0, net11.0 |
| NativeAOT | net8.0+ sem avisos do analisador de trim/AOT; teste bloqueante em win-x64, linux-x64, linux-arm64 |
| Matriz CI | Windows, Linux x64, Linux arm64, contêineres musl, macOS e Windows arm64 (observação) |

## Localização

| Escopo | Cobertura |
|--------|-----------|
| Mensagens de execução | 33 idiomas incluindo inglês; traduções ausentes retornam ao inglês |
| README | 11 idiomas gerados a partir de `readme-languages.json` |
| Metadados | O título e a descrição do assembly são texto de origem em inglês e traduzidos na exibição |

> As chaves de tradução são o texto de origem em inglês. Após adicionar uma mensagem no código, adicione a mesma chave em cada arquivo de idioma; `tools/check-locales.ps1 -RequireTranslated` valida chaves, marcadores e completude na CI.

## Documentação

- [需求文档](Doc/需求文档.md) — requisitos e escopo
- [功能清单](Doc/功能清单.md) — status de implementação/testes/comentários
- [架构设计](Doc/架构设计.md) — componentes, fluxo do protocolo, mapeamento de tipos, decisões
- [竞品分析](Doc/竞品分析.md) — projetos de referência, matriz de recursos, lacunas
- [性能测试](Doc/性能测试.md) — benchmark da mesma rodada contra concorrentes ADO e uma linha de base HTTP

## Contribuição

- Build: `dotnet build NewLife.Presto.slnx -c Release`
- Testes: `dotnet test UnitTest/UnitTest.csproj -c Release`
- Localização: `pwsh -File tools/check-locales.ps1 -RequireTranslated`
- Siga as convenções C# da NewLife e mantenha cada mensagem de execução nas tabelas de idioma.
- Não altere `ChangeLog.md` nem as notas de versão do pacote fora do processo de release.

## Mapa do ecossistema

O ecossistema NewLife organiza-se em camadas por dependências, com versões e lançamentos independentes para cada projeto. O mapa seguinte é idêntico, palavra por palavra, em todos os repositórios NewLife; cada projeto apresenta ligações para o seu repositório de código e para o pacote NuGet correspondente.

| Projeto | O que faz | Transferências |
| --- | --- | --- |
| **Base fundamental** | | |
| [NewLife.Core](https://github.com/NewLifeX/X) | A biblioteca central do ecossistema NewLife: reúne, de forma unificada, registo de eventos, configuração, cache, rede, serialização, agendamento e rastreio APM, com elevado desempenho e baixa alocação. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Core?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Core) |
| [NewLife.XCode](https://github.com/NewLifeX/NewLife.XCode) | Middleware de dados .NET de elevado desempenho: usa cache multinível, fragmentação automática de tabelas e bases de dados e consultas fortemente tipadas para suportar tabelas individuais de dezenas de mil milhões de linhas, com compatibilidade com dezenas de motores de bases de dados. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCode?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCode) |
| [NewLife.Net](https://github.com/NewLifeX/NewLife.Net) | Biblioteca de comunicações de rede .NET de elevado desempenho, com suporte para TCP/UDP e SRMP; medições numa única máquina registam 1,77 milhões de pps e 4 milhões de ligações persistentes. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Net?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Net) |
| [NewLife.Remoting](https://github.com/NewLifeX/NewLife.Remoting) | Framework unificado de comunicação remota para .NET: suporta RPC, envio de dados em fluxo, envio de comandos para dispositivos e atualizações automáticas através de SRMP, HTTP e WebSocket. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Remoting?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Remoting) |
| [NewLife.Agent](https://github.com/NewLifeX/NewLife.Agent) | Framework de serviços multiplataforma para aplicações .NET de longa duração: instala o programa como serviço do sistema e gere de forma unificada o arranque, a paragem, a monitorização, o reinício e a autorrecuperação. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Agent?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Agent) |
| [NewLife.Templates](https://github.com/NewLifeX/NewLife.Zero) | Conjunto de modelos `dotnet new` para projetos NewLife: abrange painéis de administração, WebApi, camada de dados, tarefas em segundo plano, daemons do sistema e serviços de rede. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Templates?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Templates) |
| **Armazenamento de dados e mensagens** | | |
| [NewLife.Redis](https://github.com/NewLifeX/NewLife.Redis) | Cliente Redis para .NET de elevado desempenho: latência na ordem dos microssegundos, pool de ligações e filas de mensagens integrados, com adaptação ao Redis da Alibaba Cloud, Tencent Cloud e Huawei Cloud. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Redis?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Redis) |
| [NewLife.RocketMQ](https://github.com/NewLifeX/NewLife.RocketMQ) | Cliente RocketMQ .NET totalmente gerido: suporta Remoting e gRPC, não tem dependências de terceiros e é compatível com o Apache RocketMQ e com vários serviços de filas de mensagens na nuvem. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.RocketMQ?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.RocketMQ) |
| [NewLife.MQTT](https://github.com/NewLifeX/NewLife.MQTT) | Implementação do protocolo MQTT sem dependências de terceiros: o mesmo pacote fornece cliente e broker, abrange as versões 3.1 a 5.0 e inclui clusters, bridge e motor de regras. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MQTT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MQTT) |
| [NewLife.NovaDb](https://github.com/NewLifeX/NewLife.NovaDb) | Base de dados híbrida em C# puro: funciona em modo incorporado ou em rede e combina num único motor armazenamento relacional, séries temporais, filas de mensagens e chave-valor; basta copiar a pasta para criar cópias de segurança e migrar. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.NovaDb?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.NovaDb) |
| [NewLife.MySql](https://github.com/NewLifeX/NewLife.MySql) | Driver ADO.NET MySQL em C# puro, sem dependências de terceiros: melhora o débito com escritas em lote canalizadas e assincronismo de ponta a ponta, e suporta XCode e EF. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MySql?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MySql) |
| [NewLife.TDengine](https://github.com/NewLifeX/NewLife.TDengine) | Driver ADO.NET TDengine em C# puro: seleciona automaticamente REST, WebSocket ou RPC nativo conforme o endereço; os dois primeiros dispensam bibliotecas dinâmicas locais. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.TDengine?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.TDengine) |
| [NewLife.Presto](https://github.com/NewLifeX/NewLife.Presto) | Driver ADO.NET em C# puro e sem dependências de terceiros: um único pacote é compatível com PrestoDB e Trino, dá prioridade à adaptação ao XCode e suporta EF Core/EF6 em modo apenas de leitura. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Presto?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Presto) |
| **Web e distribuído** | | |
| [NewLife.Cube](https://github.com/NewLifeX/NewLife.Cube) | Infraestrutura de desenvolvimento rápido de back office para .NET: ao definir uma entidade, obtém-se um painel de administração com permissões de utilizador e API normalizada, com SSO, servidor OAuth e suporte multi-inquilino integrados. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube) |
| [NewLife.Cube.Vue](https://github.com/NewLifeX/NewLife.Cube/tree/master/NewLife.Cube.Vue) | Tema de front-end Vue 3 + Element Plus para o Cube: depois de definir os controladores e os metadados dos campos no back end, obtêm-se páginas CRUD prontas a usar, com suporte para sobreposições parciais e montagem em micro frontends. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.Vue?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.Vue) |
| [NewLife.Cube.React](https://github.com/NewLifeX/NewLife.Cube.React) | Tema de front-end React 19 + Ant Design 6 para o Cube: gera listas e formulários a partir dos metadados dos campos do back end; em conjunto com o NewLife.Cube, basta referenciar o pacote para obter um painel de administração completo. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.React?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.React) |
| [Stardust](https://github.com/NewLifeX/Stardust) | Plataforma única para registo e descoberta de serviços, configuração, monitorização, publicação e gateway de aplicações distribuídas: basta acrescentar duas linhas de código à aplicação e instalar um agente em cada nó para ficar integrada. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Stardust?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Stardust) |
| [AntJob](https://github.com/NewLifeX/AntJob) | Plataforma distribuída de agendamento de tarefas e processamento de dados em tempo real, totalmente em .NET: divide grandes tarefas em partições paralelas e repete automaticamente as tentativas falhadas; do lado do negócio, basta escrever um Handler. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AntJob?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AntJob) |
| **IA, interfaces e visão** | | |
| [NewLife.AI](https://github.com/NewLifeX/NewLife.AI) | Biblioteca de base de IA de código aberto para .NET: integra 47 fornecedores de serviços de modelos através da interface unificada IChatClient e oferece chamadas a funções, MCP, multimodalidade e capacidades multiagente. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AI) |
| [ChatAI](https://github.com/NewLifeX/NewLife.AI/tree/master/NewLife.ChatAI) | Conjunto de código aberto formado por um sistema padrão de conversação Web e um gateway de IA baseados no NewLife.AI: oferece conversas com vários modelos, gestão de competências e de consumo, e pode ser implementado de forma autónoma ou incorporado no ASP.NET Core. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ChatAI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ChatAI) |
| [NewLife.Imaging](https://github.com/NewLifeX/NewLife.Imaging) | Biblioteca de base de imagens para .NET, totalmente gerida: realiza codificação e descodificação de vários formatos, processamento de píxeis e renderização 2D sem necessidade de componentes gráficos do sistema, com suporte para NativeAOT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Imaging?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Imaging) |
| [NewLife.UI](https://github.com/NewLifeX/NewLife.UI) | Framework de interface multiplataforma para HMI de controlo industrial, painéis de monitorização e aplicações de escritório assentes em tecnologias de informação nacionais: oferece, em modo totalmente gerido, árvore de interface, layout, estilos e encaminhamento de entrada, com pontes nativas como primeira opção e desenho próprio como alternativa. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UI) |
| [NewLife.Vision](https://github.com/NewLifeX/NewLife.Vision) | Biblioteca de compreensão visual para .NET: transforma píxeis em texto, códigos de barras, objetos e rostos pesquisáveis e úteis para a tomada de decisões, com motores de reconhecimento substituíveis. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Vision?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Vision) |
| [NewLife.ML](https://github.com/NewLifeX/NewLife.ML) | Biblioteca de aprendizagem automática para .NET dedicada a dados tabulares e em fluxo: em quatro passos — obter os dados, treinar, guardar e prever — transforma tabelas de negócio em modelos prontos a implementar, e reaproveita resultados de treino externos através do ONNX. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.ML?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.ML) |
| **Indústria e Internet das Coisas** | | |
| [NewLife.IoT](https://github.com/NewLifeX/NewLife.IoT) | Biblioteca padrão da Internet das Coisas: define interfaces de driver, modelos de dispositivos (thing models) e contratos de transporte uniformes, desacopla as plataformas IoT dos drivers de hardware e fornece drivers genéricos para porta série, TCP, HTTP e outros meios. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IoT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IoT) |
| [NewLife.Modbus](https://github.com/NewLifeX/NewLife.Modbus) | Biblioteca do protocolo industrial Modbus: disponibiliza mestre e escravo, abrange 19 códigos de função e os transportes TCP/UDP/RTU/ASCII e suporta aquisição em lote com agregação de endereços contíguos. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Modbus?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Modbus) |
| [NewLife.Siemens](https://github.com/NewLifeX/NewLife.Siemens) | Biblioteca do protocolo Siemens S7: acede de forma totalmente gerida às séries S7-200 a S7-1500 e a outras, permite ler e escrever nas áreas DB e de entradas/saídas, inclui um simulador de PLC e pode ser utilizada como driver normalizado de IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Siemens?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Siemens) |
| [NewLife.Omron](https://github.com/NewLifeX/NewLife.Omron) | Biblioteca de protocolos para PLC Omron: abrange modelos com ligação em rede e por porta série através de FINS/TCP, FINS/UDP e HostLink, e realiza leitura e escrita de áreas de memória e monitorização de dispositivos sem dependências de terceiros. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Omron?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Omron) |
| [NewLife.Melsec](https://github.com/NewLifeX/NewLife.Melsec) | Biblioteca de comunicação para PLC Mitsubishi: cobre as séries FX, Q, iQ-R e outras através de FxLinks por porta série e de frames Ethernet MC e SLMP, é totalmente gerida e não depende de bibliotecas comerciais licenciadas. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Melsec?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Melsec) |
| [NewLife.Schneider](https://github.com/NewLifeX/NewLife.Schneider) | Driver de comunicação para PLC Schneider: interpreta endereços nativos como %MW, %M, %I e %QW sobre Modbus TCP e oculta os detalhes do protocolo através de leitura e escrita por etiquetas e de conversão automática de tipos. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Schneider?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Schneider) |
| [NewLife.OPC](https://github.com/NewLifeX/NewLife.OPC) | Drivers dos protocolos OPC UA e OPC DA: unificam os dois tipos de servidores OPC numa interface de leitura e escrita de pontos IoT, devolvem resultados com código de qualidade e marca temporal e destinam-se ao controlo de processos e à aquisição de dados na indústria transformadora. | [![OPC UA](https://img.shields.io/nuget/dt/NewLife.OpcUa?style=flat-square&logo=nuget&label=OPC%20UA)](https://www.nuget.org/packages/NewLife.OpcUa) [![OPC DA](https://img.shields.io/nuget/dt/NewLife.OpcDa?style=flat-square&logo=nuget&label=OPC%20DA)](https://www.nuget.org/packages/NewLife.OpcDa) |
| [NewLife.BACnet](https://github.com/NewLifeX/NewLife.BACnet) | Pilha do protocolo BACnet/IP para automação de edifícios: implementada de forma totalmente gerida, disponibiliza descoberta de dispositivos, leitura e escrita de propriedades, subscrição de alterações COV e tratamento de alarmes, com cliente e servidor, podendo servir como driver de plataformas IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.BACnet?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.BACnet) |
| [NewLife.LoRa](https://github.com/NewLifeX/NewLife.LoRa) | Pilha completa de servidor de rede e de aplicação LoRaWAN: implementada em C# puro, liga gateways Semtech e realiza a adesão à rede por OTAA/ABP, o agendamento de downlinks em Class A/C e a persistência de dados. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.LoRa?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.LoRa) |
| [ZeroIoT](https://github.com/NewLifeX/ZeroIoT) | Plataforma de Internet das Coisas e gateway de edge leve: na interface southbound, recolhe dados dos dispositivos com drivers NewLife.IoT; na interface northbound, reporta dados e envia comandos por HTTP/MQTT; pode servir de esqueleto para plataformas personalizadas. | — |
| **Telemática veicular** | | |
| [NewLife.JT808](https://github.com/NewLifeX/NewLife.JT808) | Cadeia completa do protocolo JT/T 808 de localização e monitorização de veículos: abrange as três versões de 2011, 2013 e 2019 e mais de 70 corpos de mensagem, com gateway TCP, administração Web e serviços de consumo de dados associados. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT808?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT808) |
| [NewLife.JT809](https://github.com/NewLifeX/NewLife.JT809) | Protocolo de interligação de plataformas JT/T 809: fornece cliente e servidor para plataformas de supervisão de transportes de nível superior e inferior, suporta cifragem da ligação e abrange as mensagens de serviço das três versões de 2011, 2013 e 2019. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT809?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT809) |
| [NewLife.JT1078](https://github.com/NewLifeX/NewLife.JT1078) | Protocolo de vídeo a bordo JT/T 1078: analisa RTP e reencapsula em FLV/fMP4, oferece acesso TCP/UDP, transmissão em direto por HTTP/WebSocket e reprodução de gravações. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT1078?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT1078) |
| **Componentes de domínio** | | |
| [NewLife.Office](https://github.com/NewLifeX/NewLife.Office) | Biblioteca de documentos de escritório de código aberto para .NET: lê e escreve Excel, Word, PPT, PDF e outros formatos de forma unificada e sem dependências externas, e fornece snapshots estruturais e patches por âncoras para edição com IA. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Office?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Office) |
| [NewLife.Audio](https://github.com/NewLifeX/NewLife.Audio) | Biblioteca de processamento de áudio multiplataforma para .NET: prioriza uma implementação totalmente gerida de codificação e descodificação, DSP, pré-processamento de voz e leitura e escrita de contentores, com uma cadeia de sinal livremente combinável. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Audio?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Audio) |
| [NewLife.Video](https://github.com/NewLifeX/NewLife.Video) | Biblioteca de vídeo .NET para monitorização IoT e streaming em tempo real: organiza codificação e descodificação, contentores e publicação de fluxos através de uma API ao nível do frame, cobrindo cenários de vídeo como ONVIF e GB/T 28181. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Video?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Video) |
| [NewLife.Map](https://github.com/NewLifeX/NewLife.Map) | Unifica serviços de mapas como Baidu, AMap, Tencent e Tianditu através de uma única interface IMap, com conversão mútua de coordenadas e proteção por disjuntor para várias chaves integradas; mudar de fornecedor não exige alterar o código de negócio. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Map?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Map) |
| [NewLife.IP](https://github.com/NewLifeX/NewLife.IP) | Biblioteca de localização geográfica de IPv4 para servidores: em modo offline, usa pesquisa binária em memória mapeada para evitar carregar a tabela inteira; a opção online usa cache e os ficheiros de dados são atualizados automaticamente. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IP?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IP) |
| [NewLife.Holiday](https://github.com/NewLifeX/NewLife.Holiday) | Biblioteca offline de feriados chineses para assiduidade, escalas e faturação: integra os feriados e os dias de trabalho compensatório de vários anos, permite calcular anos futuros e inclui ainda o calendário lunar e os 24 termos solares. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Holiday?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Holiday) |
| **Ferramentas e produtos** | | |
| [CrazyCoder](https://github.com/NewLifeX/XCoder) | Caixa de ferramentas offline multiplataforma para programadores e operações de TI: integra geração de código, depuração de redes e equipamentos industriais, cifragem e decifragem, expressões regulares e processamento de texto, entre outras capacidades de uso corrente. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCoder?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCoder) |
| [NewLife.UnitTest](https://github.com/NewLifeX/NewLife.UnitTest) | Biblioteca de controlo da ordem de execução de testes xUnit: permite executar segundo a ordem do código-fonte ou definir prioridades com o atributo TestOrder, para que os casos de teste com dependências de ordem sejam executados como esperado. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UnitTest?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UnitTest) |
| [XProxy](https://github.com/NewLifeX/XProxy) | Host de servidores proxy: aloja simultaneamente no mesmo processo o encaminhamento de portas NAT e os proxies HTTP diretos e reversos, pode ser instalado como serviço do sistema e suporta atualização a quente da configuração e NativeAOT. | — |
| [GitCandy](https://github.com/NewLifeX/GitCandy) | Plataforma Git auto-hospedada pronta a usar: suporta repositórios públicos e privados e permissões de dois níveis, de equipa e pessoal, e inclui navegação de código, revisão Blame e auditoria de operações. | — |
| [LuckyClover](https://github.com/NewLifeX/LuckyClover) | Instalador do runtime .NET que pode ser executado a partir de um host mais antigo: seleciona automaticamente a versão LTS/STS adequada ao sistema e instala-a silenciosamente, abrangendo versões antigas do Windows e do Linux. | — |

> Os emblemas correspondem ao pacote NuGet principal de cada projeto; no OPC, são apresentados lado a lado os dois pacotes, UA e DA. Outros pacotes de temas, extensões e satélites encontram-se nas respetivas páginas do NuGet. Os restantes componentes não incluídos na tabela (extensões do Office, vários drivers de protocolo, temas e outros) estão disponíveis na [organização NewLifeX](https://github.com/NewLifeX) e em [newlifex.com](https://newlifex.com).

## Equipe

<img src="https://newlifex.com/logo.png" width="48" align="right" alt="NewLife" />

A equipa NewLife foi fundada em 2002 e dedica-se há mais de duas décadas ao ecossistema tecnológico de .NET, Internet das Coisas (IoT) e IA. Lidera perto de uma centena de projetos de código aberto, dos quais 48 são projetos principais incluídos no mapa do ecossistema, e tem como lema «não há primeiro nem último na aprendizagem — o domínio conquista o respeito».

Os projetos de código aberto abrangem energia, logística e entrega de encomendas, saúde, eletrónica automóvel, controlo industrial, educação, comércio eletrónico transfronteiriço, gestão empresarial, Internet, big data e tecnologias de informação de origem nacional, para os quais oferecem soluções integradas de software e hardware.

Os componentes de código aberto já foram descarregados <!--nuget-total:start-->6.97M<!--nuget-total:end--> vezes do NuGet (dados de todo o ecossistema, até dezembro de 2026).

Site oficial: https://newlifex.com · Organização de código aberto: https://github.com/NewLifeX · NuGet: https://www.nuget.org/profiles/newlife

<details>
<summary>Conta oficial no WeChat: 智能大石头 (escaneie para seguir)</summary>

![智能大石头](https://newlifex.com/stone.jpg)

</details>

## Licença

[MIT](LICENSE)
