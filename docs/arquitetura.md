# CyberBus — arquitetura proposta

> **Status:** este documento descreve a evolução proposta. O projeto publicado é um protótipo estático com dados simulados. Não existem API, PostgreSQL, GPS real ou disparo de mensagens no código atual.

## Visão geral

O CyberBus organiza a jornada rodoviária em três momentos: embarque, trajeto e chegada. A consulta começa pelo **localizador único da reserva**. A API valida o acesso ao bilhete, associa a reserva a uma `viagem_id` interna e devolve apenas os dados permitidos àquele passageiro. Muitas reservas podem apontar para a mesma viagem.

```mermaid
flowchart TD
    A["Passageiro informa localizador"] --> B["API valida reserva e acesso"]
    B --> C["Viagem e dados operacionais"]
    C --> D["Painel do passageiro"]
    D --> E["Link familiar temporário"]
    E --> F["Acompanhamento somente leitura"]
```

## O que existe hoje

| Componente | Implementação atual |
| --- | --- |
| Consulta | Localizador de exemplo `BR1024` em `js/data.js` |
| Viagem e veículo | Objetos locais em `js/data.js` |
| Fases, progresso e posição | Cálculo no navegador em `js/simulation.js`, com sessão em `localStorage` |
| Mapa | Leaflet e OpenStreetMap; geometria local e posição simulada |
| Compartilhamento | URL de demonstração com token fixo `demo7K2`; WhatsApp e e-mail só simulam o envio |
| Avaliação | Guardada no navegador |

O protótipo permite explorar a experiência sem acesso a sistemas reais. Nenhuma localização real é coletada.

## Arquitetura de produção

```mermaid
flowchart TD
    subgraph Clientes
      P["Passageiro"]
      F["Familiar"]
      M["Aparelho autorizado no ônibus"]
    end
    subgraph Plataforma CyberBus
      API["API e autorização"]
      GPS["Ingestão e validação GPS"]
      RT["Atualizações SSE ou WebSocket"]
      DB[(PostgreSQL)]
    end
    R["Reservas da ClickBus ou viação"] --> API
    T["Terminal e paradas"] --> API
    P --> API
    F --> API
    M --> GPS
    GPS --> DB
    API <--> DB
    DB --> RT
    RT --> P
    RT --> F
```

**Origem dos dados:** reserva e bilhete na API da plataforma ou viação; horários, plataforma e veículo no sistema operacional; GPS em aparelho autenticado do motorista ou operador; clima em API meteorológica com cache; estabelecimentos e roteiros em catálogo editorial ou parceiro; mapa base no OpenStreetMap. A viabilidade de cada integração depende de contrato e disponibilidade dos provedores.

O aparelho no ônibus coleta latitude, longitude, precisão e instante, e envia eventos autenticados por HTTPS. O servidor verifica viagem ativa, precisão, idade e deslocamentos implausíveis antes de registrar o ponto. Passageiro e familiar consomem o **último estado validado**, sem processar telemetria bruta. Ainda há processamento no servidor para validação, histórico, ETA e distribuição. Se o dado ficar antigo, a interface deve exibir a hora da última atualização.

## Modelo de dados proposto

```mermaid
erDiagram
    PASSAGEIRO ||--o{ RESERVA : possui
    VIAGEM ||--o{ RESERVA : atende
    LINHA ||--o{ VIAGEM : define
    VEICULO ||--o{ VIAGEM : realiza
    VIAGEM ||--o{ VIAGEM_PARADA : inclui
    TERMINAL ||--o{ VIAGEM_PARADA : hospeda
    VIAGEM ||--o{ PONTO_GPS : registra
    VIAGEM ||--o{ LINK_COMPARTILHADO : permite
    RESERVA ||--o| AVALIACAO : recebe
    VIAGEM_PARADA ||--o{ SERVICO : oferece

    PASSAGEIRO {
      uuid id PK
      string nome
      string contato
    }
    RESERVA {
      uuid id PK
      string localizador UK
      uuid passageiro_id FK
      uuid viagem_id FK
      string status
    }
    VIAGEM {
      uuid id PK
      uuid linha_id FK
      uuid veiculo_id FK
      datetime partida_prevista
      datetime chegada_prevista
      string status
    }
    LINHA {
      uuid id PK
      uuid origem_terminal_id FK
      uuid destino_terminal_id FK
      string geometria
    }
    VEICULO {
      uuid id PK
      string placa
      string numero
      string foto_url
    }
    TERMINAL {
      uuid id PK
      string nome
      string mapa_url
    }
    VIAGEM_PARADA {
      uuid id PK
      uuid viagem_id FK
      uuid terminal_id FK
      int ordem
      datetime chegada_prevista
      datetime chegada_real
      string plataforma
    }
    SERVICO {
      uuid id PK
      uuid viagem_parada_id FK
      string nome
      string categoria
    }
    PONTO_GPS {
      uuid id PK
      uuid viagem_id FK
      decimal latitude
      decimal longitude
      decimal precisao_m
      datetime registrado_em
    }
    LINK_COMPARTILHADO {
      uuid id PK
      uuid viagem_id FK
      string token_hash
      datetime expira_em
      datetime revogado_em
    }
    AVALIACAO {
      uuid id PK
      uuid reserva_id FK
      int nota
      string comentario
    }
```

`RESERVA.localizador` recebe restrição `UNIQUE`. A tabela de pontos GPS precisa de índice `(viagem_id, registrado_em DESC)`; uma projeção ou cache guarda a última posição para leitura rápida. O desenho final deve detalhar retenção, migrações, dados pessoais, identificação do motorista e fontes de ETA.

## Tela e fonte de dados

| Tela | Dados necessários | Fonte proposta |
| --- | --- | --- |
| Consulta | Localizador, reserva e autorização | Sistema de reservas/bilhetes |
| Minha viagem | Origem, destino, horários, status, ETA | Reserva, viagem e operação |
| Ônibus | Número, placa, modelo, foto, comodidades | Cadastro da viação |
| Rodoviária | Terminal, setor, plataforma, mapa interno | Operação do terminal |
| Rota | Geometria, paradas, última posição validada | Linha e telemetria GPS |
| Paradas e serviços | Ordem, horários, permanência, estabelecimentos | Operação e catálogo de parceiros |
| Clima e roteiros | Previsão e conteúdo turístico | API meteorológica/cache e CMS |
| Acompanhamento familiar | Rota, ETA, paradas e posição | Viagem filtrada pelo token |
| Avaliação | Nota e comentário | Reserva e banco CyberBus |

## Contratos de API propostos

| Rota | Objetivo |
| --- | --- |
| `POST /v1/reservas/consultar` | Validar localizador e fator de acesso; retornar IDs e dados mínimos |
| `GET /v1/viagens/{id}` | Resumo da viagem autorizado ao passageiro |
| `GET /v1/viagens/{id}/posicao` | Último ponto validado, precisão e instante |
| `GET /v1/viagens/{id}/eventos` | Atualizações por SSE ou canal equivalente |
| `POST /v1/telemetria` | Receber GPS de aparelho autenticado |
| `POST /v1/viagens/{id}/compartilhamentos` | Criar token aleatório, limitado e revogável |
| `DELETE /v1/compartilhamentos/{id}` | Revogar acesso familiar |
| `GET /v1/acompanhamento/{token}` | Exibir projeção pública mínima da viagem |
| `POST /v1/reservas/{id}/avaliacao` | Registrar avaliação do passageiro |

Os caminhos e payloads são contratos ilustrativos, sujeitos à integração escolhida. Um localizador sozinho pode ser adivinhado; consulta de dados pessoais requer verificação adicional, limitação de tentativas e resposta uniforme para falhas.

## Compartilhamento familiar

```mermaid
sequenceDiagram
    participant P as Passageiro
    participant A as API CyberBus
    participant F as Familiar
    P->>A: Solicita link para sua viagem
    A-->>P: URL com token temporário
    P->>F: Envia por canal escolhido
    F->>A: Abre URL
    A-->>F: Rota, posição, paradas e ETA
    P->>A: Revoga link ou viagem termina
    A-->>F: Acesso encerrado
```

O servidor armazena somente o **hash** de um token aleatório. O token expira e pode ser revogado. A resposta familiar não inclui nome, documento, contato, assento ou localizador do passageiro. Envio por mensageria, se implementado, precisa de consentimento, integração e registro de entrega; copiar o link pode ser a primeira versão.

## Segurança e implantação

- TLS e autenticação distinta para passageiro, operação e aparelho GPS.
- Autorização vinculada à reserva, proteção contra enumeração de localizadores e auditoria.
- Minimização, retenção e exclusão de dados pessoais e localização conforme a LGPD.
- Indicador de precisão e idade do GPS; não apresentar dado antigo como posição ao vivo.
- Primeiro piloto com uma viação e uma rota, medindo latência, cobertura e qualidade das integrações.

## Referências do projeto

- [Protótipo publicado](https://diogofrota.github.io/cyberbus/)
- [Vídeo pitch](https://youtu.be/ID9_RNc8Y-E)
- [Código-fonte](https://github.com/diogofrota/cyberbus)
