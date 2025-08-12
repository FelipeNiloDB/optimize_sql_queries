# Otimização de Consultas SQL

Projeto para analisar e otimizar queries SQL complexas, melhorando performance e diminuindo tempo de resposta.

## Estrutura do projeto

- `queries/` - Contém queries originais e otimizadas
- `scripts/` - Scripts Python para executar e comparar queries
- `config.py` - Configurações de conexão com banco de dados
- `.env.example` - Modelo para variáveis de ambiente
- `requirements.txt` - Dependências Python

## Como usar

1. Configure seu arquivo `.env` baseado no `.env.example`.
2. Instale dependências:
   ```
   pip install -r requirements.txt
   ```
3. Execute o script:
   ```
   python scripts/analyze_queries.py
   ```
4. Veja a diferença de resultados e desempenho entre as queries.

## Licença

MIT License
