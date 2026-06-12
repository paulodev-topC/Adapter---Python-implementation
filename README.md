# Adapter Pattern - Python Implementation

## 📚 Descrição

Este é um repositório acadêmico que demonstra a implementação do **padrão de projeto Adapter** em Python. O padrão Adapter permite que interfaces incompatíveis trabalhem juntas, convertendo a interface de uma classe em outra interface esperada pelos clientes.

### 🎯 Objetivo

Demonstrar como usar o padrão Adapter para converter dados em formato XML para JSON, permitindo que uma biblioteca de análise (que trabalha com JSON) processe dados originalmente em XML.

### 📖 Referência

Implementação baseada na documentação do [Refactoring Guru - Adapter Pattern](https://refactoring.guru/design-patterns/adapter)

## 🏗️ Estrutura do Projeto

```
src/
├── __init__.py              # Pacote Python
├── analytics_library.py     # Biblioteca de analytics (adaptada)
├── interfaces.py            # Interface abstrata DataProcessor
├── adapters.py              # Implementação do Adapter (XmlToJsonAdapter)
└── main.py                  # Demonstração de uso
```

## 🔄 Como Funciona

1. **AdvancedAnalyticsTool**: Biblioteca que processa dados em formato JSON
2. **DataProcessor**: Interface abstrata que define o contrato
3. **XmlToJsonAdapter**: Adapter que converte XML para JSON e chama a biblioteca
4. **Client Code**: Código cliente que usa o adapter de forma transparente

## 🚀 Como Rodar

### Pré-requisitos
- Python 3.7+

### Executando o programa

```bash
# Na raiz do repositório, execute:
python -m src.main
```

### Saída esperada

```
Cliente: Tenho dados em XML e quero gerar gráficos.
Adapter: Convertendo XML para JSON...
[Gráfico Gerado] Processando dados JSON: {'symbol': 'AAPL', 'price': '150.00'}
```

## 💡 Conceitos-Chave

- **Adapter Pattern**: Converte a interface de uma classe em outra
- **Composição**: O adapter utiliza composição para integrar a biblioteca
- **Interface Abstrata**: Define o contrato que o adapter deve seguir
- **Separação de Responsabilidades**: Cada classe tem uma responsabilidade bem definida

## 📝 Autor

Implementação educacional do padrão de projeto Adapter.
