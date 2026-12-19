# MVP — Análise de Dados e Boas Práticas

### Análise referencial do investimento de publicidade do Governo Federal frente à média do mercado, para guiar o planejamento de verba 2027 de um anunciante público no estado da Bahia

**Aluna:** Rosana Ramos de Sousa  
**Curso:** Pós-Graduação em Ciência de Dados e Analytics – PUC-Rio  
**Sprint:** Análise de Dados e Boas Práticas (40530010055_20260_02)

---

## Sobre o projeto

Análise exploratória e pré-processamento da base de **veiculação de publicidade do Sicom** (Sistema de Comunicação de Governo do Poder Executivo Federal), publicada pela Secretaria de Comunicação Social da Presidência da República. Cada linha da base é uma veiculação autorizada: um veículo (emissora, site, exibidor de cinema, empresa de mídia exterior, jornal ou revista), um período e um valor.

O trabalho examina a distribuição das veiculações e dos valores entre meios, UFs sede dos veículos e meses, compara a composição do investimento federal com a do mercado publicitário brasileiro (Painel Cenp-Meios 2025), verifica a qualidade dos dados e documenta as decisões de pré-processamento. O notebook é o relatório completo: problema, hipóteses, dicionário de dados, diagnóstico, figuras com interpretação, decisões D1 a D4, conclusão e checklist.

## Como executar

1. Abra o notebook no Google Colab: [MVP_Sicom_2025.ipynb](https://colab.research.google.com/github/rosanarsousa/mvp-analise-dados-sicom-2025/blob/main/MVP_Sicom_2025.ipynb)
2. No menu, escolha **Ambiente de execução → Executar tudo**.

Não é preciso fazer upload de arquivos nem ter conta em nenhum serviço: o notebook lê os dados da pasta `dados/` deste repositório pela URL *raw* do GitHub.

## Estrutura do repositório

```
├── MVP_Sicom_2025.ipynb      # notebook do MVP (relatório completo)
├── README.md                 # este arquivo
└── dados/                    # 8 arquivos exportados da Secom, sem alterações
    ├── sicom_2025_cinema.csv
    ├── sicom_2025_internet.csv
    ├── sicom_2025_jornal.csv
    ├── sicom_2025_midia_exterior.csv
    ├── sicom_2025_midia_exterior_digital.csv
    ├── sicom_2025_radio.csv
    ├── sicom_2025_revista.csv
    └── sicom_2025_televisao.csv
```

## Dados

| Item | Descrição |
|---|---|
| Fonte | Secom/PR – ferramenta "Planejamento de mídia do SICOM", dados abertos *Veiculação de publicidade do Sicom* |
| Link | https://gestaosecom.presidencia.gov.br/gestaosecom/seguranca/dados-abertos/veiculacoes-autorizadas |
| Data da exportação | 14/12/2026 (a base é atualizada continuamente; esta é a versão analisada) |
| Recorte | Ações com Ano da ação = 2025, todos os meios (69.729 veiculações) |
| Formato | 8 CSV, um por meio, separador `;`, codificação ISO-8859-1 (latin-1), 28 colunas |
| Licença | Dados abertos do Poder Executivo federal (Decreto nº 8.777/2016): livre utilização, com citação da fonte |
| Referência de mercado | Painel Cenp-Meios, janeiro a dezembro de 2025 (divulgado em 05/03/2026): valores agregados por meio e por abrangência, digitados no notebook para a comparação da Figura 7 |

**Como reproduzir a exportação:** no link acima, selecione "Ano da ação" = 2025, escolha um meio em "Meio" e clique em "Exportar". Repita para os 8 meios e salve cada arquivo como `sicom_2025_<meio>.csv`, sem acentos.

## Dependências

O notebook usa só bibliotecas já instaladas no Google Colab:

| Biblioteca | Versões testadas |
|---|---|
| Python | 3.13 |
| pandas | 2.2.3 e 3.1.2 |
| NumPy | 2.1.3 e 2.5.5 |
| Matplotlib | 3.10.0 e 3.11.2 |

A primeira célula de código do notebook registra as versões usadas na execução.

## Organização do notebook

1. Problema e perguntas
2. Fonte e significado dos dados
3. Ambiente e carregamento
4. Análise exploratória (qualidade, estatísticas descritivas e 7 figuras, incluindo a comparação com o Cenp-Meios 2025)
5. Pré-processamento e decisões (D1 a D4)
6. Respostas e conclusão (com referências e declaração de uso de IA)
7. Checklist de entrega
