# Carteiras Bitcoin

O módulo de carteiras implementa validações de endereços Bitcoin e de chaves públicas estendidas, incluindo formatos xpub, ypub e zpub.

## Consulta on-chain

A integração consulta dados públicos por meio de serviços como Mempool.space e Blockstream. O fluxo é de consulta; não exige seed phrase nem chave privada para consultar endereços públicos.

## Segurança

- Nunca forneça seed phrase ou chave privada.
- Uma chave pública estendida pode revelar informações de saldo e histórico; trate-a como dado sensível.
- Compartilhar um endereço público pode permitir que terceiros acompanhem suas movimentações.
- Confirme a rede e o formato do endereço antes de adicionar uma carteira.

A consulta pública pode apresentar atraso, indisponibilidade ou divergência temporária entre indexadores.
