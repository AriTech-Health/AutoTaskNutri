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

## Como subir no GitHub Pages

### Passo 1 — Criar repositório
1. Acesse [github.com](https://github.com) e faça login
2. Clique em **New repository**
3. Nome: `nutricale` (ou o que preferir)
4. Marque **Public**
5. Clique em **Create repository**

### Passo 2 — Fazer upload dos arquivos
Você tem **dois arquivos** para subir:
- `index.html`
- `taco_data.js`

No repositório criado:
1. Clique em **uploading an existing file**
2. Arraste os dois arquivos para a área de upload
3. Clique em **Commit changes**

### Passo 3 — Ativar o GitHub Pages
1. Vá em **Settings** → **Pages**
2. Em "Source", selecione **Deploy from a branch**
3. Branch: **main** / pasta: **/ (root)**
4. Clique em **Save**

### Passo 4 — Acessar
Após ~1 minuto, a URL estará disponível em:
```
https://SEU-USUARIO.github.io/nutricale/
```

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
Desenvolvido para o Projeto Caminhando com Saúde  
Sob orientação da Profª Vanessa Barbosa Facina — CRN-5: 3897
