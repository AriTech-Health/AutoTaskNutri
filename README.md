# NutriCalc — Calculadora de Dietas TACO

Sistema web completo para cálculo de planos alimentares baseado na Tabela TACO (Tabela Brasileira de Composição de Alimentos).

## Funcionalidades

- **Tabela TACO completa** — 614 alimentos com busca por nome e categoria
- **Dados do Paciente** — EER (equação DRI), IMC, peso ideal, fator de atividade
- **Montagem do Cardápio** — 6 refeições (Desjejum, Colação, Almoço, Lanche, Jantar, Ceia)
- **Resumo Nutricional** — macros e micronutrientes totais
- **Necessidades Nutricionais** — adequação com DRIs (RDA/AI e UL)
- **Interpretações** — Proteína/kg, NDPCal%, biodisponibilidade de ferro, Kcal NP/N
- **Impresso para entregar** — cardápio formatado para impressão/PDF


## Estrutura dos arquivos
```
nutricale/
├── index.html      # Aplicação principal
└── taco_data.js    # Base de dados TACO (614 alimentos)
```

## Fonte dos dados
Tabela TACO — Tabela Brasileira de Composição de Alimentos  
NEPA/UNICAMP — 4ª edição revisada e ampliada

## Créditos
Desenvolvido por Ariesley Oliveira
Discente da Unipar Camnpus Toledo-Pr
