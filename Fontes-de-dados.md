# Fontes de dados

As integrações identificadas no serviço de preços e indicadores incluem as fontes abaixo.

| Dado | Fonte principal identificada | Alternativas / fallback |
|---|---|---|
| USD/BRL atual | Banco Central do Brasil, SGS série 1 (PTAX) | Open ER API; Frankfurter |
| USD/BRL histórico | BCB SGS série 1 | Frankfurter; taxa de referência |
| CDI atual | BCB SGS série 4389 | BrasilAPI |
| Selic atual | BCB SGS série 432 | BrasilAPI |
| IPCA | BrasilAPI | Verificar comportamento de fallback na versão em uso |
| CDI histórico diário | BCB SGS série 12 | — |
| Preço atual do BTC | CoinGecko | Coinbase; Mempool.space |
| Histórico de preço do BTC | CoinGecko | Mempool.space em pontos de referência mensais |
| BTC em data histórica | Mempool.space com conversão cambial histórica | CoinGecko |

## Endpoints identificados

- Open ER API: `https://open.er-api.com`
- Frankfurter: `https://api.frankfurter.app`
- BrasilAPI: `https://brasilapi.com.br/api/taxas/v1`
- CoinGecko: API pública de preços de criptoativos.
- Mempool.space: API pública de dados da rede Bitcoin.
- Blockstream: API pública de consulta da blockchain Bitcoin.
- BCB SGS: `https://api.bcb.gov.br/dados/serie/bcdata.sgs`

## Observações

A ordem de fallback e os parâmetros de consulta podem mudar conforme o código. Consulte `src/utils/bitcoinPriceService.ts` para a implementação vigente. Uma fonte alternativa pode usar metodologia, horário de referência ou granularidade diferente; não misture séries sem considerar essas diferenças.
