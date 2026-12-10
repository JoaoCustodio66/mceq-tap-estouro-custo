# Formalização pela alta gestão e estouro de esforço

Projeto final de Métodos de Computação Experimental e Quantitativa — PUC-Campinas.

Integrantes: Guilherme Braz Lourenço e João Custódio.

O estudo compara o estouro de esforço de 120 projetos de software, divididos em três grupos conforme o número de aprovações formais da alta gestão.

## Base de dados

- SEERA Software Cost Estimation Dataset, versão 1.
- Fonte: https://doi.org/10.5281/zenodo.3987969
- Licença: CC-BY 4.0. Acesso informado no artigo: 25/11/2026.

## Execução

1. Instale as dependências com `pip install -r requirements.txt`.
2. Extraia `dados/brutos/The_SEERA_Dataset.zip`.
3. Na raiz do repositório, execute o comando abaixo, ajustando o caminho do Excel caso tenha extraído a base em outro local.

```bash
python analise_esforco.py "dados/brutos/The SEERA Dataset/Dataset Files/SEERA dataset original raw data.xlsx"
```

## Arquivos

- `protocolo_v2.md`: planejamento da segunda versão do estudo, preservado sem alterações.
- `analise_esforco.py`: leitura dos dados, estatística descritiva, testes e gráficos.
- `resultados_v2/`: tabelas, gráficos e saída dos testes da segunda versão.
- `dados/limpos/seera_limpo.csv`: dados tratados da primeira versão, mantidos como registro anterior; não são a entrada da análise v2.

O teste principal é Kruskal-Wallis, com nível de significância de 5%. A ANOVA é usada como análise de sensibilidade. O estudo é observacional e não permite conclusões causais.

A declaração de uso de IA consta no artigo entregue à disciplina.
