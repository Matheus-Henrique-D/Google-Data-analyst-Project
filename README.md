# Google Data Analytics Project — Cyclistic Bike-Share

Projeto desenvolvido como estudo de caso final do curso **Google Data Analytics**, com o objetivo de analisar dados históricos de viagens de bicicletas compartilhadas (**Cyclistic**) e entender as diferenças de comportamento entre usuários **casuais** (`casual`) e **membros anuais** (`member`).

## Objetivo
Responder à pergunta principal de negócio:
> **Como membros anuais e ciclistas casuais usam as bicicletas da Cyclistic de forma diferente?**

Essas informações servem de base para direcionar estratégias de marketing focadas em converter usuários casuais em assinantes anuais.

## Ferramentas Utilizadas
- **Python (`pandas` e `numpy`)** — unificação, limpeza, tratamento de datas e cálculo de duração das viagens no notebook `main.ipynb`.
- **Power BI** — modelagem, ajuste de localidade e criação do dashboard interativo em `analise de dados das bikes.pbix`.

## O que foi feito nos dados
1. **Unificação:** combinação dos arquivos `.csv` compatíveis (dados de viagens de 2020 e 2026) em um único conjunto de dados.
2. **Limpeza e diagnóstico:** remoção de duplicatas exatas e análise de valores nulos por coluna. Como os nulos estavam concentrados nas colunas de estação/coordenadas, foram selecionadas as **6 colunas principais** sem valores ausentes (`ride_id`, `rideable_type`, `started_at`, `ended_at`, `member_casual` e `tempo_duração_minutos`), preservando **1.723.529 corridas**.
3. **Transformação:** conversão de `started_at` e `ended_at` para formato de data/hora e cálculo do tempo de duração de cada viagem em minutos.
4. **Visualização (Power BI):** criação de painel interativo com filtros por tipo de bicicleta e assinatura, exibindo:
   - Total de viagens (`1,72M`)
   - Média de duração em minutos (`casual` vs. `member`)
   - Contagem de viagens por tipo de bicicleta e perfil de assinatura
   - Soma de minutos de uso por tipo de bicicleta

## Dashboard

![Dashboard Power BI - Cyclistic Bike-Share](images/dashboard.jpg)

## Principais resultados e recomendações
- **Volume vs. duração:** membros anuais (`member`) concentram a maior parte das viagens em todos os tipos de bicicleta, enquanto usuários casuais (`casual`) realizam trajetos com duração média maior (acima de 20 minutos, contra cerca de 12–13 minutos dos membros).
- **Preferência de bicicleta:** as bicicletas elétricas (`electric_bike`) lideram o uso geral, seguidas pelas clássicas (`classic_bike`).
- **Recomendações:**
  1. Priorizar investimentos e disponibilidade em bicicletas elétricas.
  2. Direcionar campanhas para usuários casuais de trajetos mais longos, mostrando a economia da assinatura anual.
  3. Oferecer condições promocionais de adesão para estimular a conversão de casuais em membros.

## Documentação Completa
O relatório completo com a explicação do processo, imagens e recomendações está disponível em PDF:
- [Documentação trabalho análise de dados das bikes (PDF)](./Documenta%C3%A7%C3%A3o%20trabalho%20analise%20de%20dados%20das%20bikes.pdf)

## Próximos passos (evolução do projeto)
- Adicionar análises por **dia da semana** e **horário de uso** para identificar padrões de lazer vs. deslocamento diário.
- Filtrar durações extremas/negativas e aprimorar o layout visual do painel.
