# ADR-026: Silver em Parquet, normalizada por partida e participante

- **Status:** Aceito
- **Data:** 2026-10-24

## Contexto

O Bronze do AtlasLoL preserva Match-V5, timelines, manifestos de coorte e
catálogos Data Dragon como arquivos JSON comprimidos. Consultar esses JSONs
repetidamente no HDD externo é caro e mistura parsing, limpeza e métricas de
produto na mesma etapa.

## Decisão

1. Armazenar Silver em Parquet sob `/mnt/dados/parquet/silver/`.
2. Criar inicialmente os datasets `matches`, `participants`,
   `timeline_frames` e `cohort_members`.
3. Particionar arquivos por patch em formato Hive (`patch=16.21`) e escrever
   lotes por patch, não arquivos por partida.
4. Usar `match_id` e PUUID como identidades estáveis; nunca Riot ID ou nome de
   invocador como chave analítica.
5. Manter totais e dimensões na Silver; cálculos comparativos e taxas ficam na
   Gold.
6. Tratar relações entre datasets como contratos validados na transformação:
   Parquet não oferece `FOREIGN KEY`. `timeline_frames` referencia
   `(match_id, participant_id)` de `participants`; `cohort_members` se liga a
   participantes por PUUID, sem dependência direta de uma partida.

## Consequências

- Reprocessar métricas não exige chamar a Riot API novamente.
- Uma alteração de fórmula em CS/min ou KDA não corrompe a camada limpa.
- Timelines podem crescer mais rápido que detalhes de partida; por isso têm
  dataset separado e só serão lidas por consultas temporais.
- A primeira implementação deve processar o recorte já coletado e ser
  idempotente antes de receber agendamento incremental.
