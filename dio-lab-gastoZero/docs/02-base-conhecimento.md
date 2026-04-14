# 📚 Base de Conhecimento

## 📊 Dados Utilizados

Os seguintes arquivos foram utilizados como base para alimentar o agente:

| Arquivo                     | Formato | Utilização no Agente                                              |
|----------------------------|---------|-------------------------------------------------------------------|
| `historico_atendimento.csv` | CSV     | Contextualizar interações anteriores do usuário                   |
| `perfil_investidor.json`    | JSON    | Identificar o perfil financeiro (conservador, moderado, arrojado) |
| `produtos_financeiros.json` | JSON    | Sugerir investimentos adequados (ex: fundos imobiliários)         |
| `transacoes.csv`            | CSV     | Analisar padrões de gastos (fixos e variáveis)                    |

> 💡 **Dica:** Também podem ser utilizados datasets públicos do Hugging Face para enriquecer análises financeiras e comportamento de consumo.

---

## 🔧 Adaptações nos Dados

A base de dados foi atualizada com informações mais recentes, incluindo:

- Novas transações financeiras do ano atual  
- Atualização de perfis de investidores  
- Inclusão de novos produtos financeiros, com foco em fundos imobiliários  
- Ajustes nos dados para melhor classificação entre gastos fixos e variáveis  

---

## 🔗 Estratégia de Integração

### 📥 Como os dados são carregados?

Os arquivos `.csv` e `.json` são carregados no início da execução do agente utilizando Python.  
Esses dados são processados e organizados em estruturas (como dicionários e DataFrames), permitindo acesso rápido durante a interação.

---

### 🧠 Como os dados são usados no prompt?

Os dados são utilizados de forma **dinâmica**, conforme a necessidade da conversa:

- Parte dos dados (como perfil do investidor) pode ser inserida no **system prompt**  
- Informações como transações e histórico são consultadas sob demanda  
- O agente utiliza esses dados para:
  - Classificar gastos (fixos vs variáveis)  
  - Gerar insights financeiros  
  - Sugerir investimentos personalizados  
  - Educar o usuário sobre finanças  

---

## 🧾 Exemplo de Contexto Montado

Abaixo está um exemplo de como os dados são estruturados antes de serem enviados ao modelo:

```txt
Dados do Cliente:
- Nome: João Silva
- Perfil: Moderado
- Saldo disponível: R$ 5.000

Resumo Financeiro:
- Gastos Fixos: R$ 2.000
- Gastos Variáveis: R$ 1.200

Últimas Transações:
- 01/11: Supermercado - R$ 450 (Variável)
- 03/11: Streaming - R$ 55 (Fixo)
- 05/11: Restaurante - R$ 120 (Variável)
- 08/11: Aluguel - R$ 1.500 (Fixo)

Sugestões do Agente:
- Reduzir gastos variáveis em lazer
- Considerar investimento em Fundos Imobiliários (FIIs)