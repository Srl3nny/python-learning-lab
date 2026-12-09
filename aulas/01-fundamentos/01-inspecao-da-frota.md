# Aula 01 — Consultando e manipulando dados

**Estado:** em andamento

## Objetivos

- Entender funções, módulos, variáveis de ambiente e dotenv.
- Consultar dados via REST API e interpretar listas e dicionários.
- Percorrer uma lista com for, acessar estruturas aninhadas e realizar cálculos.

## Preparação

No projeto SpaceTraders, use um ambiente virtual com requests e python-dotenv. Mantenha o token do agente no arquivo .env local, fora do Git. O módulo api.py fornece get(endpoint) e post(endpoint, data=None). A função get retorna a chave data da resposta JSON e gera exceção em erros HTTP.

No IPython, explore:

```python
from api import get
agente = get('/my/agent')
naves = get('/my/ships')
type(agente)
agente.keys()
len(naves)
```

## Missão 001 — Inspeção da frota

Crie inspecao.py no repositório do jogo. Use Python puro e api.py, sem Rich nesta etapa.

### Critérios de aceitação

- Exibir nome do agente, créditos e quantidade de naves retornadas.
- Para cada nave: nome, status, localização, combustível atual e capacidade máxima.
- Calcular a porcentagem de combustível com uma casa decimal.
- Tratar capacidade zero sem dividir por zero (ex.: exibir N/A).
- Não imprimir tokens ou credenciais.

A API pode paginar a frota. Nesta primeira missão, trabalhe com os dados retornados; paginação será estudada posteriormente.

## Pistas progressivas (consulte apenas se necessário)

1. Examine as chaves disponíveis com keys().
2. Use len() para contar os elementos retornados e for para percorrê-los.
3. Os campos nav e fuel são dicionários aninhados.
4. Verifique a capacidade antes de calcular a porcentagem.

## Transferência profissional

Após revisar a solução, experimente percorrer uma lista fictícia de equipamentos de rede ou de nós HPC, calculando a utilização de um recurso. Não execute coleta real sem autorização.

## Minha solução e revisão

Pendentes. Registre o link do commit do projeto do jogo após a tentativa.
