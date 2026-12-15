# Arquitetura

A aplicação é organizada em componentes de interface, utilitários de domínio e constantes de configuração.

## Arquivos de referência identificados

- `src/App.tsx`: ponto de entrada da interface principal.
- `src/utils/bitcoinPriceService.ts`: consulta de preços, câmbio e indicadores econômicos.
- `src/utils/bitcoinWallet.ts`: validação e consulta de carteiras Bitcoin.
- `src/constants/bitcofreDefaults.ts`: valores e parâmetros padrão.
- `src/components/FiscalBrazilView.tsx`: interface do módulo fiscal brasileiro.

## Integrações externas

O serviço de preços consulta provedores de mercado e indicadores econômicos. A consulta on-chain utiliza APIs públicas. A disponibilidade e os limites dessas APIs são fatores externos à aplicação.

Esta página é um mapa inicial dos principais pontos do código, não um diagrama exaustivo de todos os módulos.
