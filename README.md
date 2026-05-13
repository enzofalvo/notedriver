# NoteDriver 🚗📄

> SaaS para motoristas de aplicativo organizarem notas fiscais e gerarem relatório anual para Imposto de Renda.

**🔗 Live:** [notedriver.app](https://notedriver.app)
**💼 Modelo:** Assinatura — R$ 6,90/mês ou R$ 39,90/ano (trial 7 dias)
**👥 Público-alvo:** Motoristas Uber, 99 e similares

---

## 🎯 O problema

Motoristas de aplicativo podem deduzir despesas com veículo (combustível, manutenção, peças) no Imposto de Renda — mas precisam guardar e organizar centenas de notas fiscais ao longo do ano. Na prática, ninguém faz isso direito, e milhares de reais em dedução fiscal ficam na mesa.

## 💡 A solução

Em 3 passos:
1. **Escaneia** o QR Code da nota fiscal direto pelo celular
2. **A NF-e é classificada e armazenada automaticamente** (categoria, valor, data, estabelecimento)
3. **Relatório anual consolidado** é gerado pronto para a declaração

## 🏗️ Stack & arquitetura

- **Frontend/Web:** Next.js (React + TypeScript)
- **Backend:** API REST integrada com endpoints públicos da SEFAZ para consulta e parsing de NF-e
- **Storage:** Banco relacional para persistência das notas + categorização
- **Autenticação:** Fluxo próprio com período de trial
- **Pagamentos:** Gateway brasileiro (assinatura recorrente)

### Desafios técnicos resolvidos
- Parsing de NF-e a partir do QR Code (formato CFe/NFC-e varia por estado)
- Classificação automática de despesa por tipo (combustível, manutenção, peça, etc.)
- Consolidação anual em formato pronto para declaração no IR

## 📊 Status
Produto em produção, disponível para assinatura.

<img width="1366" height="604" alt="image" src="https://github.com/user-attachments/assets/1d19f0a8-7195-4ae4-8286-469ee6ad2c53" />


---

**Built by [@Enzo-Falvo](https://github.com/Enzo-Falvo)** · [LinkedIn](https://www.linkedin.com/in/enzofalvo)
