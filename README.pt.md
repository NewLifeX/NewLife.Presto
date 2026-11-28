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

> **Estado do projeto**: implementado e testado — driver ADO.NET principal mais provedores EF Core e EF6 somente leitura, entregues como três pacotes NuGet pelo mesmo pipeline de publicação. 561 testes unitários do núcleo, testes dos provedores EF e integração real com Trino/PrestoDB passam; o Spooling cobre segmentos JSON não compactados e, caso contrário, recorre ao protocolo direto. Ver a [lista de funções](Doc/功能清单.md).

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

NewLife é um ecossistema em camadas de projetos de código aberto com versionamento independente. O mapa abaixo é compartilhado literalmente por todos os repositórios NewLife; cada projeto aponta para o seu repositório e o seu pacote principal no NuGet.

| Projeto | O que faz | Downloads |
| --- | --- | --- |
| **Base** | | |
| [NewLife.Core](https://github.com/NewLifeX/X) | Log, configuração, cache, rede, serialização, agendamento e rastreamento APM. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Core?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Core) |
| [NewLife.XCode](https://github.com/NewLifeX/NewLife.XCode) | Middleware de dados: tabelas únicas na escala de dezenas de bilhões de linhas, particionamento automático, separação de leitura e escrita, mais de 10 bancos de dados. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCode?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCode) |
| [NewLife.Net](https://github.com/NewLifeX/NewLife.Net) | Biblioteca de rede de alto desempenho: 1,77M pps / 14,5 Gbps em uma máquina (TCP 1KB, 2026-10), 4M de conexões TCP persistentes. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Net?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Net) |
| [NewLife.Remoting](https://github.com/NewLifeX/NewLife.Remoting) | Framework de comunicação por protocolo e RPC para aplicações cliente/servidor e dispositivos IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Remoting?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Remoting) |
| [NewLife.Agent](https://github.com/NewLifeX/NewLife.Agent) | Instala aplicações .NET como daemons do sistema operacional: serviços do Windows e systemd do Linux. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Agent?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Agent) |
| [NewLife.Templates](https://github.com/NewLifeX/NewLife.Zero) | Modelos de projeto `dotnet new` para console, web, API, serviço, dados e IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Templates?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Templates) |
| **Dados e mensagens** | | |
| [NewLife.Redis](https://github.com/NewLifeX/NewLife.Redis) | Cliente Redis com latência em microssegundos, milhões de operações por segundo e filas de mensagens integradas. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Redis?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Redis) |
| [NewLife.RocketMQ](https://github.com/NewLifeX/NewLife.RocketMQ) | Cliente RocketMQ totalmente gerenciado para Apache RocketMQ e Alibaba Cloud Message Queue. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.RocketMQ?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.RocketMQ) |
| [NewLife.MQTT](https://github.com/NewLifeX/NewLife.MQTT) | Cliente e servidor MQTT, incluindo conectividade com o Alibaba Cloud IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MQTT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MQTT) |
| [NewLife.NovaDb](https://github.com/NewLifeX/NewLife.NovaDb) | Banco de dados híbrido em C#: embarcado ou em rede, relacional, séries temporais, fila de mensagens e KV em um só. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.NovaDb?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.NovaDb) |
| [NewLife.MySql](https://github.com/NewLifeX/NewLife.MySql) | Driver MySql e camada auxiliar construídos sobre a pilha de dados NewLife. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.MySql?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.MySql) |
| [NewLife.TDengine](https://github.com/NewLifeX/NewLife.TDengine) | Driver ADO.NET do TDengine totalmente gerenciado, com transportes REST, WebSocket e RPC nativo, sem dependências nativas. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.TDengine?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.TDengine) |
| [NewLife.Presto](https://github.com/NewLifeX/NewLife.Presto) | Driver ADO.NET Presto/Trino em C# puro, sem dependências de terceiros e com integração ao XCode ORM. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Presto?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Presto) |
| **Web e distribuído** | | |
| [NewLife.Cube](https://github.com/NewLifeX/NewLife.Cube) | Framework de plataforma administrativa rápida: permissões, SSO, servidor OAuth e scaffolding CRUD. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube) |
| [NewLife.Cube.React](https://github.com/NewLifeX/NewLife.Cube.React) | Exemplo desacoplado do Cube: backend WebAPI com Swagger e clientes React, Vue e Blazor. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Cube.React?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Cube.React) |
| [Stardust](https://github.com/NewLifeX/Stardust) | Plataforma de serviços distribuídos: gestão de nós, APM, centro de configuração, registro e centro de publicação. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Stardust?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Stardust) |
| [AntJob](https://github.com/NewLifeX/AntJob) | Plataforma distribuída de tarefas e agendamento de dados em tempo real, com particionamento, repetição e reprocessamento. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AntJob?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AntJob) |
| **IA e visão** | | |
| [NewLife.AI](https://github.com/NewLifeX/NewLife.AI) | Cliente unificado para 46 provedores de LLM, além do ChatAI, uma aplicação web de chat pronta para uso. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.AI?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.AI) |
| [NewLife.Imaging](https://github.com/NewLifeX/NewLife.Imaging) | Base de imagens totalmente gerenciada: modelo de pixels, contratos de codec, desenho e metadados sem dependências nativas. | — |
| [NewLife.Vision](https://github.com/NewLifeX/NewLife.Vision) | Algoritmos de visão: OCR, códigos de barras, detecção de objetos e reconhecimento facial sobre o NewLife.Imaging. | — |
| [NewLife.ML](https://github.com/NewLifeX/NewLife.ML) | Aprendizado de máquina tabular para .NET: transforme tabelas de banco de dados e planilhas Excel em modelos de previsão e classificação implantáveis. | — |
| **Industrial e IoT** | | |
| [NewLife.IoT](https://github.com/NewLifeX/NewLife.IoT) | Biblioteca padrão de IoT que define contratos de protocolo e abstrações de dispositivos. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IoT?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IoT) |
| [NewLife.Modbus](https://github.com/NewLifeX/NewLife.Modbus) | Implementação Modbus TCP/RTU/ASCII sobre NewLife.IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Modbus?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Modbus) |
| [NewLife.Siemens](https://github.com/NewLifeX/NewLife.Siemens) | Protocolo Siemens PLC sobre NewLife.IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Siemens?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Siemens) |
| [NewLife.Omron](https://github.com/NewLifeX/NewLife.Omron) | Protocolo Omron PLC sobre NewLife.IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Omron?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Omron) |
| [NewLife.Melsec](https://github.com/NewLifeX/NewLife.Melsec) | Protocolo Mitsubishi Melsec PLC sobre NewLife.IoT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Melsec?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Melsec) |
| [NewLife.Schneider](https://github.com/NewLifeX/NewLife.Schneider) | Driver de comunicação para CLPs Schneider baseado em Modbus TCP. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Schneider?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Schneider) |
| [NewLife.OPC](https://github.com/NewLifeX/NewLife.OPC) | Cliente OPC para acesso a dados industriais. | — |
| [NewLife.BACnet](https://github.com/NewLifeX/NewLife.BACnet) | Pilha do protocolo de automação predial BACnet. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.BACnet?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.BACnet) |
| [NewLife.LoRa](https://github.com/NewLifeX/NewLife.LoRa) | Protocolo LoRaWAN de baixo consumo para conectividade IoT de longo alcance. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.LoRa?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.LoRa) |
| [ZeroIoT](https://github.com/NewLifeX/ZeroIoT) | Plataforma IoT de código aberto leve, com gestão de gateways e dispositivos. | — |
| **Telemática veicular** | | |
| [NewLife.JT808](https://github.com/NewLifeX/NewLife.JT808) | Protocolo de posicionamento veicular JT/T 808: mais de 70 corpos de mensagem, 2011/2013/2019. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT808?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT808) |
| [NewLife.JT809](https://github.com/NewLifeX/NewLife.JT809) | Protocolo plataforma-a-plataforma JT/T 809 para autoridades de transporte. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT809?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT809) |
| [NewLife.JT1078](https://github.com/NewLifeX/NewLife.JT1078) | Vídeo veicular JT/T 1078: análise RTP, remux para FLV/fMP4 e transmissão ao vivo. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.JT1078?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.JT1078) |
| **Componentes de domínio** | | |
| [NewLife.Office](https://github.com/NewLifeX/NewLife.Office) | Um pacote para Excel, Word, PPT, PDF e mais de 15 formatos de documento. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Office?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Office) |
| [NewLife.Audio](https://github.com/NewLifeX/NewLife.Audio) | Áudio multiplataforma: codecs, E/S de dispositivos, DSP, contêineres e streaming. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Audio?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Audio) |
| [NewLife.Video](https://github.com/NewLifeX/NewLife.Video) | Codecs de vídeo, formatos de contêiner, processamento de frames e streaming. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Video?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Video) |
| [NewLife.Map](https://github.com/NewLifeX/NewLife.Map) | Interface unificada sobre Baidu, AMap, Tencent e Tianditu, com geocodificação e conversão de coordenadas. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Map?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Map) |
| [NewLife.IP](https://github.com/NewLifeX/NewLife.IP) | Geolocalização IPv4 com banco de dados offline mapeado em memória e API online como alternativa. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.IP?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.IP) |
| [NewLife.Holiday](https://github.com/NewLifeX/NewLife.Holiday) | Biblioteca de identificação de feriados chineses e dias de compensação, com dados anuais integrados e suporte a festivais lunares, totalmente offline. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.Holiday?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.Holiday) |
| **Ferramentas e produtos** | | |
| [CrazyCoder](https://github.com/NewLifeX/XCoder) | Caixa de ferramentas do desenvolvedor: rede, porta serial, criptografia, regex, Modbus e MQTT. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.XCoder?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.XCoder) |
| [NewLife.UnitTest](https://github.com/NewLifeX/NewLife.UnitTest) | Extensões para testes unitários: classes base, testes orientados a dados e auxiliares de injeção de dependência. | [![NuGet](https://img.shields.io/nuget/dt/NewLife.UnitTest?style=flat-square&logo=nuget&label=downloads)](https://www.nuget.org/packages/NewLife.UnitTest) |
| [GitCandy](https://github.com/NewLifeX/GitCandy) | Sistema auto-hospedado de gerenciamento de código-fonte Git. | — |
| [LuckyClover](https://github.com/NewLifeX/LuckyClover) | Instala automaticamente o runtime .NET correspondente quando iniciado em um host mais antigo. | — |

> Os badges mostram o pacote principal de cada projeto; pacotes de tema, extensão e satélites estão listados nas respectivas páginas do NuGet. Os mais de 30 pacotes não listados aqui (FTP, extensões do Office, drivers de protocolo e outros) estão disponíveis na [organização NewLifeX](https://github.com/NewLifeX) e em [newlifex.com](https://newlifex.com).

## Equipe

<img src="https://newlifex.com/logo.png" width="48" align="right" alt="NewLife" />

Fundada em 2002, a equipe NewLife dedica-se há mais de duas décadas ao ecossistema .NET e IoT, mantém cerca de 100 projetos de código aberto (44 deles centrais neste mapa) e entrega soluções integradas de software e hardware para os setores de energia, logística, saúde, controle industrial e internet. Seguimos o lema "no aprendizado não há antiguidade — o domínio conquista o respeito".

Os componentes de código aberto somam <!--nuget-total:start-->6.48M<!--nuget-total:end--> downloads no NuGet (ecossistema completo, em 2026-10).

Site: https://newlifex.com · Organização de código aberto: https://github.com/NewLifeX

<details>
<summary>Conta oficial do WeChat: 智能大石头 (escaneie para seguir)</summary>

![智能大石头](https://newlifex.com/stone.jpg)

</details>

## Licença

[MIT](LICENSE)
