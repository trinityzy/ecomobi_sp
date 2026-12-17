[README.md](https://github.com/user-attachments/files/36518463/README.md)
# EcoMobi SP

Dashboard web que mostra as emissões de CO₂ do transporte na Grande São Paulo e ajuda a entender como reduzi-las.

Projeto da Avaliação 3 (A3) da disciplina de Engenharia de Software, 2º semestre de 2026.
Tema: Transportes e meio ambiente (ODS 3, 11 e 13).

## Integrantes

| Nome | RA | Responsabilidades |
| --- | --- | --- |
| Luan Felipe Silva Rachel | 825244998 | Gerenciamento do projeto, requisitos e documentação |
| João Pedro Grejo Cavalcante de Souza | 82326416 | Modelagem, arquitetura e desenvolvimento do dashboard |

## O que o dashboard mostra

- **Números principais:** CO₂ do transporte na cidade de São Paulo, percentual de viagens feitas sem carro ou moto e poluição do ar comparada ao limite da OMS.
- **Viagens por meio de transporte:** quantas viagens por dia são feitas de carro, ônibus, metrô, a pé etc., com botões para comparar 2017 e 2023.
- **CO₂ por tipo de veículo:** quanto cada tipo de veículo emite na Grande São Paulo.
- **Emissões por ano:** emissões do transporte na cidade de São Paulo de 2010 a 2023.
- **Qualidade do ar:** poeira fina (MP2,5) em 25 estações de medição, com filtro por local (capital ou outras cidades).
- **Simulador:** quanto CO₂ uma pessoa deixa de emitir por ano ao trocar de meio de transporte.

## Como abrir

1. Baixe ou clone este repositório.
2. Abra o arquivo `ecomobi-sp-dashboard.html` em qualquer navegador (Chrome, Firefox, Edge ou Safari).

Não é preciso instalar nada. O computador precisa estar conectado à internet, porque a página carrega a biblioteca de gráficos D3.js e a fonte do texto.

## Estrutura de pastas

```text
ecomobi-sp/
├── README.md
├── ecomobi-sp-dashboard.html   (o dashboard)
├── data/                       (dados usados no dashboard)
│   ├── viagens_od.csv
│   ├── emissoes_cidade.csv
│   ├── emissoes_veiculos.csv
│   ├── qualidade_ar.csv
│   └── fatores_emissao.csv
└── docs/                       (documentação técnica e diagramas)
```

Os dados já estão dentro do arquivo HTML, na constante `DADOS`, no início do código JavaScript. A pasta `data/` guarda os mesmos valores em CSV, para consulta e para facilitar a atualização.

## Dados e fontes

Todos os números vêm de fontes oficiais:

| Arquivo | Conteúdo | Fonte | Ano |
| --- | --- | --- | --- |
| `viagens_od.csv` | Viagens por dia em cada meio de transporte, em milhares | Metrô, Pesquisa Origem e Destino | 2017 e 2023 |
| `emissoes_cidade.csv` | Emissões do transporte e emissões totais da cidade de São Paulo, em mil toneladas de CO₂e | Prefeitura de São Paulo, inventários de gases de efeito estufa | 2010 a 2023 |
| `emissoes_veiculos.csv` | CO₂ emitido por tipo de veículo na Grande São Paulo, em mil toneladas | CETESB, Emissões Veiculares no Estado de São Paulo | 2022 |
| `qualidade_ar.csv` | Média anual de MP2,5 por estação de medição, em µg/m³ | CETESB, Boletim Anual da Qualidade do Ar | 2024 |
| `fatores_emissao.csv` | Gramas de CO₂ por passageiro a cada km | Ipea, Texto para Discussão 1606 | 2011 |

Links:

- [Pesquisa Origem e Destino 2023, relatório síntese (Metrô)](https://transparencia.metrosp.com.br/node/5383/download)
- [Emissões Veiculares no Estado de São Paulo 2022 (CETESB)](https://cetesb.sp.gov.br/veicular/wp-content/uploads/sites/6/2024/04/Relatorio-emissoes-veiculares-2022.pdf)
- [Boletim Anual da Qualidade do Ar 2024 (CETESB)](https://cetesb.sp.gov.br/ar/wp-content/uploads/sites/28/2025/07/Boletim-Anual-da-Qualidade-do-Ar-2024.pdf)
- [Inventário de gases de efeito estufa 2010 a 2018 (Prefeitura de São Paulo)](https://drive.prefeitura.sp.gov.br/cidade/secretarias/upload/meio_ambiente/Invent%C3%A1rio%20GEE%202010-2018%20-%20vers%C3%A3o%20final.pdf)
- [Síntese do inventário de gases de efeito estufa 2023 (Prefeitura de São Paulo)](https://prefeitura.sp.gov.br/documents/d/meio_ambiente/sintese-do-inventario-gpc-2023-final-em-2026-07-07-1-pdf)
- [Texto para Discussão 1606 (Ipea, 2011)](https://repositorio.ipea.gov.br/bitstreams/02352d65-1ed0-4ce8-bb86-4c609cceb531/download)

## Como os números são calculados

- **Viagens sem carro ou moto:** viagens de ônibus, metrô, trem, outros coletivos, bicicleta e a pé, divididas pelo total de viagens.
- **Simulador:** distância × 2 (ida e volta) × dias por semana × 52 semanas × gramas de CO₂ por km do meio de transporte. O resultado é dividido por 1.000 para ficar em kg por ano.
- **Árvores equivalentes:** CO₂ evitado por ano ÷ 22 kg, que é quanto uma árvore absorve por ano, em média.
- **Qualidade do ar:** um local fica acima do padrão quando a média anual de MP2,5 passa de 17 µg/m³ (padrão do estado de São Paulo). O limite recomendado pela OMS é 5 µg/m³.

## Tecnologias

- HTML e CSS: estrutura e visual da página
- JavaScript: filtros, cálculos e simulador
- D3.js (versão 7.8.5): gráficos
- CSV: armazenamento dos dados
- Python: organização dos dados das fontes oficiais em CSV
- Git e GitHub: versionamento e organização das tarefas

## Limitações

- Os dados são de anos diferentes, porque cada órgão publica em um calendário próprio. Usamos sempre o ano mais recente disponível.
- A série de emissões por ano é só da capital. Os outros dados são da Grande São Paulo.
- Os fatores de emissão do simulador são médias nacionais de 2011 e mudam com o combustível, a lotação e o trânsito.
- O Ipea não separa trem e metrô, então o simulador usa o mesmo valor para os dois.

## Documentação

A documentação técnica completa do projeto (requisitos, diagramas UML, arquitetura e impacto ambiental) está na pasta `docs/`.
