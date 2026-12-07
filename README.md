# NASA Battery: degradação de baterias de íon-lítio

Queria entender como a capacidade das baterias cai ao longo dos ciclos e testar se um modelo conseguiria prevê-la para uma bateria que nunca viu. Usei dados públicos da NASA e trabalhei com duas variáveis: número do ciclo de descarga e temperatura ambiente.

[Veja o notebook com os gráficos e resultados](sklearn_battery.ipynb)

## O que fiz

- Converti a coluna `start_time` para data e hora. Parte dos registros vinha em notação científica, então tratei os componentes da data antes de converter.
- Separei as descargas, numerei os ciclos de cada bateria e plotei a curva de capacidade da B0005 como exemplo.
- Usei `GroupShuffleSplit` para separar 27 baterias no treino e 7 no teste. Depois usei `GroupKFold` no conjunto de treino para avaliar os modelos de árvore sem misturar ciclos da mesma bateria entre as dobras.

## O que encontrei

| Modelo | RMSE no teste (Ah) | MAE no teste (Ah) | R² no teste |
| --- | ---: | ---: | ---: |
| Regressão linear | 0,5390 | 0,4301 | 0,2977 |
| Árvore de decisão | 0,4431 | 0,3209 | 0,5253 |
| Random Forest | 0,4460 | 0,3264 | 0,5191 |

A árvore e o Random Forest ficaram bem próximos. A árvore teve o menor RMSE no teste, mas na validação cruzada do treino a ordem se inverteu: 0,3262 Ah para a árvore e 0,3234 Ah para o Random Forest. Por isso, não dá para cravar um vencedor só com esses testes.

**Reexecução:** testei as 40 células com a base publicada, em Python 3.12 e scikit-learn 1.8. Os três resultados da tabela de teste se repetiram. Na validação cruzada dessa execução, o RMSE médio foi de 0,3188 Ah para a árvore e 0,3155 Ah para o Random Forest; o notebook ainda mostra os valores da saída original.

## Para abrir ou rodar

- [Notebook](sklearn_battery.ipynb): tratamento, gráfico de degradação e modelos.
- [Metadados da NASA](battery_dataset/metadata.csv): base lida pelo notebook.
- [CSV tratado](nasa_battery_arrumado.csv): exportação para explorar no Power BI.

Com Python instalado, abra o notebook na pasta do projeto:

```bash
python -m pip install pandas numpy matplotlib scikit-learn notebook
jupyter notebook sklearn_battery.ipynb
```

Se rodar a célula de exportação, ela atualiza o arquivo `nasa_battery_arrumado.csv` na pasta do notebook. Se quiser só reproduzir a análise, pode pular essa célula.

Ainda quero aprofundar a comparação entre baterias, testar XGBoost e explorar a visualização interativa. O repositório já traz o CSV tratado, mas não inclui um dashboard publicado.

**Fonte:** [NASA Prognostics Center of Excellence](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/).

Enuk Nogueira · [LinkedIn](https://www.linkedin.com/in/enuknogueira/)
