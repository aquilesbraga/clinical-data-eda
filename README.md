# 🏥 Análise Exploratória de Dados Clínicos

![Python](https://img.shields.io/badge/Python-3.8%2B-blue) ![Pandas](https://img.shields.io/badge/Pandas-2.1.0-orange) ![Seaborn](https://img.shields.io/badge/Seaborn-0.13.0-green) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-red)

## Sobre o Projeto

Projeto pessoal de análise exploratória de dados aplicada a indicadores clínicos reais simulados. O objetivo é demonstrar habilidades de análise de dados, visualização e interpretação clínica em um contexto de health analytics. Os dados representam 800 pacientes adultos de uma clínica ambulatorial com informações antropométricas, laboratoriais e risco cardiovascular derivado.

## Pergunta de Negócio

**Quais indicadores antropométricos e laboratoriais estão mais associados ao risco cardiovascular elevado nesta população?**

## Dataset

O dataset contém 800 registros e 23 colunas:

**Antropométricas:** idade, sexo, peso, altura, IMC, circunferência abdominal, classificação IMC

**Laboratoriais:** glicemia de jejum, HbA1c, colesterol total, HDL, LDL, triglicérides, pressão sistólica, pressão diastólica, hemoglobina, leucócitos, creatinina, TSH

**Derivadas:** risco cardiovascular (Baixo/Moderado/Alto), suspeita de diabetes, dislipidemia

## Tecnologias

Python · Pandas · Seaborn · Matplotlib · Scipy · Jupyter Notebook

## Estrutura do Projeto

```
clinical-data-eda/
├── data/
│   └── pacientes_clinicos.csv      # Dataset com 800 pacientes
├── notebooks/
│   └── analise_exploratoria.ipynb   # Notebook com análise completa
├── outputs/                         # Gráficos gerados (automático)
├── requirements.txt                 # Dependências
├── gerar_dados.py                   # Script de geração do dataset
├── gerar_notebook.py                # Script de geração do notebook
└── README.md
```

## Como Executar

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/clinical-data-eda.git
cd clinical-data-eda

# Crie um ambiente virtual (opcional, mas recomendado)
python -m venv venv
source venv/bin/activate  # Linux/Mac
# venv\Scripts\activate   # Windows

# Instale as dependências
pip install -r requirements.txt

# Abra o notebook
jupyter notebook notebooks/analise_exploratoria.ipynb
```

## Principais Insights

1. **Idade é o maior discriminador de risco** — Pacientes de alto risco têm idade média de ~65 anos vs ~44 anos no baixo risco. A idade isoladamente explica grande parte da segregação dos grupos.

2. **Adiposidade central eleva o risco** — O IMC médio no grupo de alto risco é 28,5 (sobrepeso), contra 24,6 (eutrófico) no baixo risco. Circunferência abdominal acompanha o mesmo gradiente.

3. **HDL baixo é o marcador lipídico mais associado ao risco** — HDL médio de 40,0 mg/dL no alto risco vs 43,9 mg/dL no baixo risco, com relação inversa consistente.

4. **Pressão arterial sobe com o risco** — PA sistólica média de 132,9 mmHg no alto risco vs 120,2 mmHg no baixo risco, uma diferença de ~12 mmHg.

5. **Obesidade impacta significativamente a pressão** — Teste de hipótese (Mann-Whitney) confirmou que obesos têm PA sistólica ~4 mmHg maior que não-obesos (p &lt; 0,001).

6. **Triglicérides e glicemia se destacam no alto risco** — Embora com variabilidade intra-grupo, as medianas são visivelmente mais altas no grupo de alto risco, refletindo resistência à insulina.

## Sobre o Autor

Nutricionista e atleta em transição de carreira para análise de dados, com foco em projetos de **health analytics**. Este projeto faz parte do portfólio para demonstrar competências em análise exploratória, visualização de dados e interpretação crítica de resultados em contexto clínico.
