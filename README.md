# Ice: o que faz um videogame vender bem?

Análise de vendas de jogos para a loja online Ice, com o objetivo de planejar a campanha publicitária de 2017 (cenário: dezembro de 2016). Projeto integrado do bootcamp de Análise de Dados da TripleTen.

## Principais resultados

- **PS4 e Xbox One** são as apostas para 2017: lideraram as vendas em 2016.
- **Ação e Tiro** são os gêneros que mais vendem; Tiro se destaca com bem menos lançamentos que Ação.
- **O Japão é um mercado à parte:** lideram o portátil 3DS e o gênero Role-Playing.

## Dados

`games.csv`: 16.715 registros com nome, plataforma, ano, gênero, vendas por região, notas de críticos e usuários e classificação ESRB. Os dados de 2016 podem estar incompletos.

## Metodologia

1. **Preparação:** nomes de colunas padronizados, ajuste de tipos, `tbd` tratado como ausente e criação das vendas totais.
2. **Análise exploratória:** lançamentos por ano, ciclo de vida das plataformas, gêneros e avaliações.
3. **Recorte:** 2012 a 2016 para as análises voltadas a 2017.
4. **Perfil regional:** plataformas, gêneros e classificação ESRB na América do Norte, Europa e Japão.
5. **Testes de hipóteses:** teste t de Welch (α = 0,05).

## Resultados

### Perfil por região (2012–2016)

| Região | Plataforma líder | Gêneros líderes |
|---|---|---|
| América do Norte | X360 | Ação, Tiro, Esportes |
| Europa | PS4 | Ação, Tiro, Esportes |
| Japão | 3DS | Role-Playing, Ação |

![Top 5 plataformas por região](images/plataformas_por_regiao.png)

### Avaliações e vendas no PS4

| Avaliação | Correlação com vendas |
|---|---|
| Críticos | 0,41 (moderada) |
| Usuários | -0,03 (praticamente nula) |

### Testes de hipóteses (notas médias dos usuários)

| Comparação | Médias | Valor p | Conclusão |
|---|---|---|---|
| Xbox One x PC | 6,52 x 6,43 | 0,55 | Sem evidência de diferença |
| Ação x Esportes | 6,83 x 5,46 | < 0,001 | Médias diferentes |

## Conclusão

Para 2017, a campanha deve priorizar PS4 e Xbox One e os gêneros Ação e Tiro, com franquias consolidadas (como GTA e Call of Duty). No Japão, a estratégia deve ser própria, com foco em 3DS e Role-Playing.

## Limitações

- Muitos valores ausentes nas notas e na classificação ESRB, especialmente nos jogos vendidos no Japão (o país usa outro sistema de classificação).
- Dados de 2016 possivelmente incompletos.
- Correlação não indica causa: marketing e franquia também influenciam as vendas.

## Próximos passos

Atualizar a base com o ano de 2016 completo e controlar franquia e plataforma na relação entre notas e vendas.

## Tecnologias

Python · Pandas · NumPy · SciPy · Matplotlib · Seaborn · Jupyter Notebook

## Como executar

```bash
pip install -r requirements.txt
jupyter notebook analise_videogames.ipynb
```

Execute os comandos na pasta raiz do repositório, onde também deve ficar `games.csv`.

## Autor

**Alexandre de Carvalho Silva** · [GitHub](https://github.com/AleCS2002)
