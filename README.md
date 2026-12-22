# OpenMeteoAgent

OpenMeteoAgent is a small LLM agent with tool calling. A local model running on Ollama reads a question in Portuguese, calls a weather forecast tool backed by the Open-Meteo API and answers with the data it got. It has a simple Gradio chat interface.

O projeto nasceu como desafio técnico: conectar um modelo local a uma ferramenta, com validação dos parâmetros e tratamento de erros.

## Como funciona

1. A pergunta vai para o modelo junto com a descrição da ferramenta `get_daily_forecast`.
2. Se houver latitude, longitude e período, o modelo pede a chamada da ferramenta.
3. O código valida os parâmetros e consulta a Open-Meteo.
4. O resultado volta para o modelo, que escreve a resposta em português.

Se faltar algum dado, o modelo é instruído a pedir o que falta. Cada pergunta é tratada sozinha: o agente não usa o histórico da conversa.

## Instalação

Você precisa do Python 3.10 ou mais novo e do [Ollama](https://ollama.com/download).

```bash
git clone https://github.com/caio-fodra/OpenMeteoAgent.git
cd OpenMeteoAgent
python -m venv .venv
```

Ative o ambiente:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Como rodar

Com o Ollama aberto, baixe um modelo com suporte a tool calling. Se ele não estiver rodando, inicie com `ollama serve` em outro terminal.

```bash
ollama pull llama3.2:1b
python app_gradio.py
```

Abra no navegador o endereço que aparece no terminal, normalmente `http://127.0.0.1:7860`.

### Configuração

Tudo é opcional. O código lê variáveis de ambiente do terminal; o `.env.example` serve de referência e não é carregado sozinho.

| Variável | Padrão | Uso |
|---|---|---|
| `OLLAMA_BASE_URL` | `http://localhost:11434/v1` | endereço do Ollama |
| `OLLAMA_API_KEY` | `ollama` | exigida pelo cliente, ignorada pelo Ollama |
| `OLLAMA_MODEL` | `llama3.2:1b` | modelo usado |
| `LOG_LEVEL` | `INFO` | nível de log |

## Exemplos

O texto exato varia conforme o modelo. Os valores abaixo são ilustrativos.

**Pedido completo**

```text
Quero a previsão do tempo para latitude -23.55 longitude -46.63 para os próximos 3 dias.
```

```text
2026-03-12
temperature_2m_max: 28 °C
temperature_2m_min: 19 °C
precipitation_sum: 4 mm
(e assim para os outros dias)
```

**Faltam as coordenadas**

```text
Me passe a previsão do tempo para os próximos 5 dias.
```

O agente deve pedir latitude e longitude.

**Coordenada inválida**

```text
Quero previsão para lat -120 lon 10 para 3 dias.
```

A ferramenta recusa com "Latitude deve estar entre -90 e 90.".

## A ferramenta

`get_daily_forecast(lat, lon, days_ahead)` devolve, para cada dia, a data, `temperature_2m_max`, `temperature_2m_min` e `precipitation_sum`, com as unidades.

| Parâmetro | Aceita |
|---|---|
| `lat` | de -90 a 90 |
| `lon` | de -180 a 180 |
| `days_ahead` | de 1 a 16 |

São tratados parâmetros inválidos, falha de rede, resposta que não é JSON e resposta sem dados.

## Estrutura

```text
main.py           agente: prompt, chamadas ao modelo e execução da ferramenta
tool.py           validação e consulta à Open-Meteo
app_gradio.py     interface web
requirements.txt  dependências
.env.example      variáveis de ambiente disponíveis
```
