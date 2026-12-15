# Instalação e execução

Esta página registra o caminho para obter o código. Os comandos exatos de instalação e build devem ser conferidos no `package.json` e nos arquivos de configuração da versão que você estiver utilizando.

## Obter o código

```bash
git clone https://github.com/Miranda3000-CPU/BitCofre.git
cd BitCofre
```

## Identificar os comandos disponíveis

Consulte os scripts declarados em `package.json`:

```bash
cat package.json
```

Use o gerenciador de pacotes e os scripts definidos pelo próprio projeto. Não presuma nomes de scripts ou versões de runtime sem conferir os arquivos de configuração.

## Implantação

Para publicar uma versão, siga o fluxo de build e deploy definido no repositório. Antes de atualizar uma instalação em uso, mantenha backup dos dados persistidos e valide a versão em ambiente separado quando possível.
