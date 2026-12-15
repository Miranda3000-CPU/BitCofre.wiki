# Desenvolvimento e testes

## Preparação

Clone o repositório e consulte `package.json`, arquivos de lock e configurações para identificar versões e scripts compatíveis.

```bash
git clone https://github.com/Miranda3000-CPU/BitCofre.git
cd BitCofre
```

## Verificações recomendadas

Antes de enviar alterações:

- Execute os scripts de lint, teste e build que estiverem definidos no `package.json`.
- Teste cálculos com valores pequenos, grandes, zero e entradas inválidas.
- Teste indisponibilidade e respostas inválidas das APIs externas.
- Confira conversões entre BTC, satoshis, USD e BRL.
- Verifique estados de carregamento, erro e ausência de dados.
- Não inclua chaves, tokens ou dados pessoais em commits.

Não presuma que um script existe: confirme os nomes no `package.json` da branch em que estiver trabalhando.
