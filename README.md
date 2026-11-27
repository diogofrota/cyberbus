<div align="center">
  <h1>CyberBus</h1>
  <p><strong>Sua viagem, sempre por perto.</strong></p>
  <p>Protótipo interativo para acompanhar uma viagem rodoviária do embarque à chegada.</p>
  <p><a href="https://diogofrota.github.io/cyberbus/">Abrir demonstração</a> · <a href="https://youtu.be/ID9_RNc8Y-E">Ver vídeo pitch</a> · <a href="docs/arquitetura.md">Ler arquitetura proposta</a></p>
</div>

> [!IMPORTANT]
> Este é um **protótipo acadêmico**. A viagem, o GPS, os horários, o clima, o atendimento e os estabelecimentos são simulados. Não há backend, banco de dados nem envio real de mensagens. A [arquitetura de produção](docs/arquitetura.md) descreve a próxima implementação, ainda não presente neste repositório.

## Proposta

O passageiro usa o localizador da passagem para consultar a viagem. Antes de partir, encontra o ônibus e a plataforma. Na estrada, acompanha rota, próximas paradas e serviços. Na chegada, consulta o destino e pode avaliar a experiência. O protótipo demonstra essa jornada em 15 páginas responsivas.

```mermaid
flowchart TD
    A["Localizador BR1024"] --> B["Embarque: veículo e plataforma"]
    B --> C["Trajeto: rota, paradas e link familiar"]
    C --> D["Chegada: destino e avaliação"]
```

| Etapa | Telas e recursos |
| --- | --- |
| Antes da partida | Dados e foto do ônibus, placa, plataforma 12, mapa interno da rodoviária |
| Durante a viagem | Mapa interativo, posição **simulada**, paradas, serviços, link familiar de demonstração |
| Depois da chegada | Resumo, clima ilustrativo, roteiros em São Paulo, avaliação local |

A interface muda com a etapa: os atalhos de embarque saem da navegação quando o trajeto começa. O percurso de exemplo vai da Rodoviária Novo Rio ao Terminal Rodoviário Tietê.

## Experimente

Abra o [site publicado](https://diogofrota.github.io/cyberbus/) e informe **`BR1024`**. Para executar localmente, instale Python 3; os atalhos com npm também exigem Node.js:

```bash
git clone https://github.com/diogofrota/cyberbus.git
cd cyberbus
npm run dev
```

Acesse `http://localhost:4173`. Sem npm, use `python3 -m http.server 4173` na raiz do projeto. A simulação fica 1 minuto em preparação, avança pela viagem em 100 segundos e mostra a chegada por 1 minuto, reiniciando o ciclo automaticamente. Uma nova consulta reinicia o embarque.

## Como funciona hoje

```mermaid
flowchart TD
    A["HTML, CSS e JavaScript"] --> B["Dados locais em js/data.js"]
    B --> C["Fases e posição em js/simulation.js"]
    C --> D["Leaflet e OpenStreetMap"]
    C --> E["Sessão em localStorage"]
```

| Caminho | Responsabilidade |
| --- | --- |
| `index.html` e outras páginas `.html` | Interface multipágina |
| `css/` | Estilos, componentes e responsividade |
| `js/data.js` | Viagem, ônibus, paradas, serviços e rota de exemplo |
| `js/simulation.js` | Fases, progresso, posição e sessão local |
| `js/real-map.js` | Mapa da rota e marcadores |
| `js/app.js` | Navegação e recursos comuns |
| `assets/images/` | Imagens locais |
| `scripts/` e `dist/` | Validação e versão estática |

O mapa usa Leaflet 1.9.4 e mapas base OpenStreetMap, que precisam de internet. A geometria da rota está no projeto; o mapa interno do terminal é um SVG local.

## Evolução proposta

O [documento de arquitetura](docs/arquitetura.md) detalha o fluxo do localizador, a API, as fontes de dados, um modelo relacional em PostgreSQL, o GPS enviado por aparelho autorizado no ônibus e o link temporário de acompanhamento familiar. O diagrama abaixo resume a separação entre os canais:

```mermaid
flowchart TD
    A["Reserva e bilhete"] --> B["API CyberBus"]
    C["GPS do aparelho autorizado"] --> D["Ingestão de telemetria"]
    D --> E[(PostgreSQL)]
    B <--> E
    B --> F["Passageiro e familiar autorizado"]
```

No produto futuro, o **localizador único identifica uma reserva** e a reserva aponta para uma viagem compartilhada por vários passageiros. O navegador recebe somente o último estado validado; o servidor processa e distribui as atualizações. Um familiar acessaria apenas rota, posição, paradas e ETA mediante token aleatório com expiração e revogação.

## Validação

```bash
python3 scripts/validate_site.py
npm run build
```

O script confere as 15 páginas HTML, metadados, identificadores e referências locais. O build copia a aplicação para `dist/`.

## Limites da demonstração

- O localizador `BR1024` e o token de compartilhamento são fixos e demonstrativos.
- Sessão da simulação e avaliação são guardadas em `localStorage`.
- Os botões WhatsApp e e-mail não enviam mensagens; o site mostra somente uma confirmação simulada.
- Dados de emergência não acionam atendimento.
- Nenhuma localização real é coletada.

Os créditos e licenças das fotos turísticas aparecem nas respectivas páginas do site.

## Equipe

- Diogo da Silva Frota Soares
- Manuela de Camargo Malta
- Juan
