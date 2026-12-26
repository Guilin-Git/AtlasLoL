# Modelo inicial da camada Silver

## Objetivo

Silver converte os JSONs imutáveis do Bronze em registros tipados, tabulares e
reprocessáveis. Ela não contém percentis, recomendações, médias de coorte ou
qualquer conclusão de produto; essas são responsabilidades da Gold.

O primeiro recorte atende as comparações do MVP: partidas, vitórias, KDA,
CS/min e ouro/min, sempre com patch e tamanho de amostra explícitos.

## Local e formato

```text
/mnt/dados/parquet/silver/
```

Cada dataset é Parquet e usa partição Hive por `patch`:

```text
silver/<dataset>/patch=16.21/part-<lote>.parquet
```

O lote é por patch, nunca um arquivo por partida. Isso reduz arquivos pequenos,
permite predicate pushdown e cabe no servidor de pouca memória. Bronze não é
alterado nem apagado por essa transformação.

## Datasets iniciais

### `matches`

Uma linha por `match_id`. É o contexto compartilhado pelos dez participantes.

| Coluna | Tipo lógico | Origem |
|---|---|---|
| `match_id` | string, chave | Match-V5 metadata |
| `patch` | string | `info.gameVersion` |
| `platform_id` | string | `info.platformId` |
| `queue_id` | inteiro | `info.queueId` |
| `game_mode` | string | `info.gameMode` |
| `game_type` | string | `info.gameType` |
| `game_start_at` | timestamp UTC | `info.gameStartTimestamp` |
| `game_duration_seconds` | inteiro | `info.gameDuration` |
| `game_end_timestamp_ms` | inteiro | `info.gameEndTimestamp` |

Chave: `match_id`.

### `participants`

Uma linha por participante de uma partida. É a tabela Silver principal para o
MVP; suas medidas são totais brutos, não taxas ou comparações.

| Coluna | Tipo lógico | Origem |
|---|---|---|
| `match_id` | string, chave parcial | Match-V5 metadata |
| `puuid` | string, chave parcial | `info.participants[].puuid` |
| `patch` | string | derivado da partida |
| `participant_id` | inteiro | participante, de 1 a 10 na partida |
| `team_id` | inteiro | participante |
| `win` | booleano | participante |
| `champion_id` / `champion_name` | inteiro / string | participante |
| `team_position` / `individual_position` | string | participante |
| `kills` / `deaths` / `assists` | inteiro | participante |
| `gold_earned` | inteiro | participante |
| `total_minions_killed` | inteiro | participante |
| `neutral_minions_killed` | inteiro | participante |
| `vision_score` | inteiro | participante |
| `wards_placed` / `wards_killed` | inteiro | participante |
| `total_damage_to_champions` | inteiro | participante |
| `time_ccing_others` | inteiro | participante |
| `summoner1_id` / `summoner2_id` | inteiro | participante |

Chave principal: `(match_id, puuid)`. Chave alternativa única:
`(match_id, participant_id)`. Para partidas antigas que eventualmente não
tragam PUUID, a transformação deve falhar o lote explicitamente em vez de
inventar uma identidade por nome.

### `timeline_frames`

Uma linha por participante e frame da timeline. É mais volumosa e será usada
para métricas temporais posteriores, como CS@10, ouro@10 e mortes antes de
10 minutos.

| Coluna | Tipo lógico | Origem |
|---|---|---|
| `match_id` / `puuid` / `patch` | chaves de contexto | timeline + match |
| `timestamp_ms` | inteiro | frame |
| `minute` | inteiro | `timestamp_ms // 60000` |
| `participant_id` | inteiro | frame |
| `total_gold` / `current_gold` | inteiro | participantFrame |
| `xp` / `level` | inteiro | participantFrame |
| `minions_killed` / `jungle_minions_killed` | inteiro | participantFrame |
| `position_x` / `position_y` | inteiro anulável | participantFrame.position |

Chave: `(match_id, participant_id, timestamp_ms)`. A associação
`(match_id, participant_id) → participants` vem do detalhe da mesma partida,
não de nome de jogo.

### `cohort_members`

Uma linha por semente aprovada. Mantém a proveniência da comparação sem
duplicar esse metadado em todas as métricas.

| Coluna | Tipo lógico | Origem |
|---|---|---|
| `cohort_id` / `puuid` | chave | manifesto aprovado |
| `platform` / `queue` | string | manifesto aprovado |
| `tier` / `division` / `league_points` | string / string anulável / inteiro | descoberta League-V4 |
| `approved_at` | timestamp UTC anulável | metadado do manifesto, quando disponível |

Chave: `(cohort_id, puuid)`.

## Relações lógicas

Parquet é um formato de arquivo, não um banco relacional: ele não aplica
`FOREIGN KEY`. As relações abaixo são contratos validados pelo job de
transformação e pelos testes de qualidade.

```text
matches (match_id)
  ├── participants (match_id, puuid)
  │     └── timeline_frames (match_id, participant_id, timestamp_ms)
  └── [todos os participantes da partida]

cohort_members (cohort_id, puuid)
  └── participants, por puuid e cohort_id escolhido na consulta Gold
```

- `participants.match_id` deve existir em `matches.match_id`.
- `timeline_frames.(match_id, participant_id)` deve existir na chave
  alternativa de `participants`.
- `cohort_members` **não** possui FK direta para `matches`: uma semente pode
  ainda não ter partidas coletadas e uma partida pode conter jogadores que não
  pertencem à coorte. A ligação é pelo PUUID quando a Gold seleciona um
  `cohort_id` específico.

## Regras de transformação

1. O transformador lê o detalhe Match-V5 e a timeline pelo mesmo `match_id`.
   Se faltar um dos dois, ele registra o caso para reprocessamento e não produz
   uma linha parcialmente válida de timeline.
2. `patch` vem exclusivamente do detalhe da partida; nunca da data da coleta.
3. Dados Data Dragon são ligados por versão de patch, não pela versão mais
   recente disponível.
4. Métricas normalizadas, como `cs_per_min` e `gold_per_min`, pertencem à
   Gold. Silver mantém numeradores e duração para permitir mudanças de fórmula.
5. A escrita é atômica por arquivo e incremental por patch. Antes de escrever,
   o job verifica quais `match_id` já estão presentes naquele dataset.
6. Antes de publicar um lote, o job valida as relações lógicas acima e falha
   explicitamente se encontrar participante ou frame órfão.

## Primeira Gold planejada

`cohort_participant_metrics` agregará `participants` por `cohort_id`, patch,
posição e campeão. Dela sairão contagem de partidas, taxa de vitória, KDA,
CS/min e ouro/min para a API. Essa tabela ainda não será criada nesta etapa.
