# OpenVaults Smart Contracts

> Smart contracts Solidity para o marketplace descentralizado OpenVaults.

## 🎯 Sobre

Este repositório contém os smart contracts do marketplace OpenVaults, incluindo:

- 🛒 **Marketplace Contract** - Gerenciamento de produtos e vendas
- 🔒 **Escrow Contract** - Sistema de garantia para transações
- 📝 **Interfaces** - Contratos de interface para integração

## 🚀 Tecnologias

- **Language:** Solidity 0.8.28
- **Framework:** Hardhat
- **Testing:** Hardhat + Chai
- **Deploy:** Hardhat scripts
- **Verification:** Etherscan/Sourcify

## 📦 Instalação

```bash
# Instalar dependências
npm install

# Compilar contratos
npm run compile

# Executar testes
npm run test

# Executar node local
npm run node

# Deploy
npm run deploy
```

## 🏗️ Estrutura do Projeto

```
openvaults-smart-contracts/
├── contracts/
│   ├── Marketplace.sol
│   ├── Escrow.sol
│   └── interfaces/
├── scripts/
│   ├── deploy.ts
│   └── verify.ts
├── test/
└── hardhat.config.ts
```

## 🔧 Configuração

Configure as variáveis de ambiente em `.env`:

```env
PRIVATE_KEY=...
INFURA_API_KEY=...
ETHERSCAN_API_KEY=...
```

## 📝 Contratos

### Marketplace.sol
Contrato principal do marketplace que gerencia:
- Listagem de produtos
- Compra/venda
- Sistema de reputação

### Escrow.sol
Sistema de garantia que:
- Mantém fundos em custódia
- Libera após confirmação
- Resolve disputas

## 🧪 Testes

```bash
# Executar todos os testes
npm run test

# Testes com coverage
npx hardhat coverage
```

## 🚀 Deploy

```bash
# Deploy para rede local
npm run deploy -- --network localhost

# Deploy para testnet
npm run deploy -- --network sepolia

# Deploy para mainnet
npm run deploy -- --network mainnet
```

## 📜 Licença

Este projeto está licenciado sob a **Elastic License 2.0 (ELv2)**. Veja [LICENSE-ELv2.md](./LICENSE-ELv2.md) para mais detalhes.

## ⚠️ Aviso de Segurança

**AUDITE ANTES DE USAR EM PRODUÇÃO!**

Estes contratos ainda não foram auditados. Use por sua conta e risco.

## 🤝 Contribuindo

Contribuições são bem-vindas! Por favor, leia nosso guia de contribuição antes de enviar PRs.

## 📚 Documentação

Para mais informações sobre o projeto OpenVaults, consulte a [documentação principal](../docs/INITIAL.md).

