# Fine-tuning para atendimento ao cliente

Solução do desafio da Rocketseat para classificar solicitações em português como **venda** ou **suporte**. O notebook ajusta as duas últimas camadas do encoder BERT multilíngue e uma cabeça de classificação de duas classes. Os hiperparâmetros, a revisão do modelo e a semente estão no notebook.

[Enunciado](https://docs-rocketseat.notion.site/Desafio-Fine-tuning-195395da57708031ab48d3acb0cd1c89) · [Dados oficiais](https://github.com/rocketseat-education/ia-para-devs/tree/master/Desafio%20fine-tuning/content) · [Modelo-base](https://huggingface.co/intfloat/multilingual-e5-small)

## Como executar

1. Baixe o [notebook](desafio_fine_tuning.ipynb).
2. Abra o [Google Colab](https://colab.research.google.com/) e envie o arquivo em **Arquivo → Fazer upload de notebook**.
3. Escolha **Ambiente de execução → Executar tudo**. Uma GPU é opcional. Os dados oficiais e o modelo são baixados automaticamente quando necessário. Nenhuma chave de API é necessária.

O notebook gera os arquivos de métricas e previsões e inclui dois exemplos de classificação de mensagens. Para exportar os pesos ajustados, altere `SALVAR_MODELO` para `True` na última célula.

## Resultados da execução em CPU

| Avaliação | Acertos | Acurácia | F1 macro |
|---|---:|---:|---:|
| Validação cruzada em mensagens distintas | 17/20 | 85.0% | 0.850 |
| Teste oficial com mensagens repetidas | 100/100 | 100.0% | 1.000 |

Os 500 registros de treino e os 100 de teste contêm as mesmas 20 mensagens após normalização. O teste oficial mede o desempenho sobre mensagens que o modelo final já viu. Na validação cruzada estratificada, cada texto foi previsto por um modelo treinado nos outros folds. O resultado fora do treino ainda se limita a 20 exemplos sintéticos e não estima o desempenho em atendimento real.

O relatório por classe e as matrizes de confusão estão em [metricas.json](metricas.json). As previsões de cada avaliação estão em [previsoes.csv](previsoes.csv). Os arquivos JSONL em [dados/](dados/) são os originais da Rocketseat.
