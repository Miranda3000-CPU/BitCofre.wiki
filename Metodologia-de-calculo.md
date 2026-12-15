# Metodologia de cálculo

## Unidades Bitcoin

A implementação utiliza a relação:

- 1 BTC = 100.000.000 satoshis.

## Conversão de moeda

Quando um valor em BTC precisa ser apresentado em reais, o cálculo depende da cotação BTC e da taxa USD/BRL utilizadas naquele contexto. Verifique a data e a fonte de ambas as taxas.

## Indicadores e histórico

As séries históricas podem ter granularidade distinta entre provedores. O histórico do Bitcoin pode utilizar CoinGecko e, como alternativa, pontos mensais de Mempool.space. Isso significa que a série de fallback pode não ter a mesma resolução da fonte principal.

## Precisão

- Valores de API são sujeitos a arredondamento e atualização.
- Cotações de referência não equivalem ao preço de execução em uma exchange.
- Fallbacks podem gerar diferenças entre consultas.
- Para auditoria, registre fonte, data/hora, moeda e unidade.

Para detalhes técnicos, consulte `src/utils/bitcoinPriceService.ts` e `src/constants/bitcofreDefaults.ts`.
