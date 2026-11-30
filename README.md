# Enchentes em Porto Alegre: análise dos dados do INCT SiMAI

Projeto Extensionista da disciplina Coleta, Preparação e Análise de Dados, curso de Ciência de Dados e Inteligência Artificial da PUCRS.

Em maio de 2024 o Guaíba chegou a 5,37 m, 61 cm acima do recorde de 1941. O que se mediu nos dias seguintes foi a água. Este trabalho pergunta outra coisa: conforme o rio sobe, **quais serviços da cidade param de funcionar, e em que ordem**.

O ponto de partida é a simulação do INCT SiMAI, que estima os prédios e as pessoas atingidos em cada um dos 94 bairros para níveis do Guaíba de 3,0 a 10,0 m, em passos de 0,1 m. A ela somamos escolas e unidades de saúde, população e domicílios, as estações de tratamento de água do Dmae, manchas de inundação observadas e simuladas, e a série do nível do rio durante a cheia.

O resultado é um dashboard em Streamlit com cinco telas, mais os scripts e notebooks que produzem cada base.

> Os números são estimativas de uma simulação e do que aconteceu em maio de 2024. Não são previsões nem contagens oficiais.

**Dashboard no ar:** <https://projetoextensionista-cpa-hcpvgkug5vsvvfqhqursqw.streamlit.app/>

O relatório final está em [`relatorios/`](relatorios/).

## O que encontramos

**O risco é concentrado.** Dos 94 bairros, 40 não alagam em nenhum dos 71 níveis simulados, nem a 10,0 m, que está 4,63 m acima do pico de 2024. Outros 54 carregam toda a exposição da cidade. Em população, 52,8% mora em bairro que alaga em algum cenário.

**Um quarto dos bairros tem dado censurado.** 24 bairros já aparecem alagados no primeiro nível da simulação. Para eles a cota de início não é uma medida, é o piso da base: não se sabe se alagariam a 2,5 ou a 2,0 m. São 279.476 pessoas, 21% da cidade.

**A simulação é fisicamente consistente, com duas exceções.** Se o nível sobe, o percentual de prédios atingidos não pode cair. Em 6.580 passos, 9 violam essa regra, nos bairros Arquipélago e Espírito Santo. São os mesmos que a coluna de qualidade já sinalizava na preparação.

**O modelo não enxerga o sistema de proteção.** A 5,4 m ele dá 100% dos prédios atingidos em Farrapos, Humaitá e Navegantes, e cerca de 10% no Centro Histórico, que é beira d'água e foi inundado em 2024. Ele compara cota de terreno com nível d'água e não representa dique, muro nem comporta.

**O pico de 2024 circulou na régua errada.** O valor de 5,35 m é leitura de uma régua emergencial instalada depois que a régua histórica parou de transmitir. Na referência usada pela simulação, o pico é 5,37 m. A seção sobre a referência de nível, mais abaixo, detalha.

**As ETAs não param porque o prédio alaga.** Das cinco que pararam em maio de 2024, nenhuma parou por alagamento da estação de tratamento. As causas foram bombeamento inundado, painel elétrico molhado, risco de choque, corte de energia e captação arrastada.

## O dashboard

O nível escolhido no controle deslizante vale para as telas que o usam.

| Tela | O que mostra | Dados |
|---|---|---|
| 1. Simulação do INCT | Pessoas, prédios e bairros atingidos; mapa por bairro; ranking; curva da população afetada com o pico de 2024 marcado | Só o JSON do INCT, limpo |
| 2. Equipamentos e abastecimento | Escolas e unidades de saúde em bairros atingidos por nível; mapa dos pontos; linha do tempo das ETAs em 2024 | OSM, ETAs, Censo 2022, malha de bairros |
| 3. Abastecimento de água | ETAs que estariam paradas no nível escolhido e bairros sem abastecimento ou com abastecimento parcial | ETAs, nível do Guaíba, Censo 2022 |
| 4. Educação | Mapa das escolas por faixa de exposição; ranking de bairros; escolas por 10 mil habitantes; exportação em CSV | OSM, INCT, Censo 2022, malha de bairros |
| 5. Vulnerabilidade por bairro | Em que cota cada bairro começa a alagar; os bairros com cota censurada; o que a cota não diz; teste de consistência física | INCT, Censo 2022, malha de bairros |

## Como rodar

Requisitos: Python 3.13 e `git`.

```bash
python -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/streamlit run app/app.py
```

O navegador abre em <http://localhost:8501>. No Windows, troque `.venv/bin/` por `.venv\Scripts\`.

O comando precisa rodar na raiz do repositório, não dentro de `app/`. Os dados já estão versionados, então o dashboard funciona sem refazer a coleta.

> No Debian ou Ubuntu, o `python3` do sistema pode criar o `.venv` sem o `pip`. Nesse caso use o Python do miniconda (`~/miniconda3/bin/python -m venv .venv`) ou instale o pacote `python3-venv`.

O `requirements.txt` inclui o que os notebooks precisam. Para só abrir o dashboard, este conjunto menor basta:

```bash
.venv/bin/pip install streamlit plotly pandas numpy geopandas pyogrio shapely pyproj
```

### Refazer o processamento

Cada etapa lê o resultado da anterior. Rode na ordem, sempre a partir da raiz:

```bash
# 1. Coleta do OpenStreetMap (usa o cache em dados/originais/; --force coleta de novo)
.venv/bin/python scripts/coleta_overpass.py

# 2. Limpeza do OSM (os notebooks rodam de dentro da pasta notebooks/)
cd notebooks
../.venv/bin/jupyter execute --inplace limpeza_overpass.ipynb

# 3. Integração das bases por bairro
../.venv/bin/jupyter execute --inplace integracao_bairros.ipynb
cd ..

# 4. Série do nível do Guaíba
.venv/bin/python scripts/serie_nivel_guaiba.py
```

Duas conferências que os scripts fazem sozinhos e que falham se não baterem: a limpeza do OSM deixa 581 registros (433 escolas e 148 unidades de saúde), e a série do nível marca 5,09 m às 12h de 04/05/2024, com máximo de 5,35 m na régua do Gasômetro.

As outras frentes têm scripts e notebooks próprios, em `scripts/coleta/` e nas subpastas de `notebooks/`, cada um com a sua ordem documentada.

## As bases

| Base | Fonte | Quem preparou | Coleta |
|---|---|---|---|
| Simulação de enchente por bairro | INCT SiMAI, arquivo `data.json` fornecido à disciplina | Gabriel | 10/11/2026 |
| Limites dos bairros | Prefeitura de Porto Alegre, [malha oficial de 2016](https://gis-smamus.portoalegre.rs.gov.br/server/rest/services/01_PUBLICACOES/bairros_2016/MapServer/0) | Gabriel e Luiza | 09/11/2026 |
| POAGEODATA | Zenodo, DOI [10.5281/zenodo.14807279](https://doi.org/10.5281/zenodo.14807279) | Gabriel | 09/11/2026 |
| Escolas e unidades de saúde | [OpenStreetMap](https://www.openstreetmap.org/copyright) via [Overpass API](https://overpass-api.de/api/interpreter), licença ODbL | Luiggi | 08/11/2026 |
| ETAs em maio de 2024 | 15 notas do Dmae, da Prefeitura e reportagens (lista em `dados/originais/etas_poa_enchente_2024_fontes.md`) | Luiggi | 13/11/2026 |
| Nível do Guaíba, maio de 2024 | ANA: estação 87444000 pelo [HidroWeb](https://www.snirh.gov.br/hidroweb/serieshistoricas), estação 87450004 pelo [Hidro-Telemetria](https://www.snirh.gov.br/hidrotelemetria/) | Luiggi | 17/11/2026 |
| População e domicílios | IBGE, [Censo 2022 por bairro](https://ftp.ibge.gov.br/Censos/Censo_Demografico_2022/Agregados_por_Setores_Censitarios/Agregados_por_Bairro_csv/) e CNEFE | Luiza | 09/11/2026 |
| Registros de desastres | S2iD, Ministério da Integração e do Desenvolvimento Regional | Luiza | ver `notebooks/analise_exploratoria.ipynb` |
| Manchas de inundação de 2024 | Banco das cheias do Lago Guaíba, IPH/UFRGS, [Zenodo](https://zenodo.org/records/11359951) | Lucas | ver `notebooks/cheias_guaiba/` |
| Atlas de Risco de Inundações 2025 | Tabelas municipais das páginas 43 a 45 | Lucas | ver `notebooks/atlas/` |
| Vulnerabilidade por trecho de rio | ANA/SGB, shapefile nacional filtrado para o RS (1.377 trechos em 297 municípios) | João | ver `notebooks/eda_projeto_extensionista_enchentes_rs_v2_tratado.ipynb` |
| Séries meteorológicas | [Open-Meteo](https://open-meteo.com/) | João | ver `notebooks/dados_openmeteo.ipynb` |

Todas são ligadas por uma chave de bairro: o nome sem acento, em maiúsculas e só com letras. A equivalência entre as grafias de cada fonte está em `dados/externos/de_para_bairros.csv` e cobre os 94 bairros oficiais. Os cruzamentos do notebook de integração são validados um para um, então o script falha se alguma chave duplicar ou sumir.

## A referência de nível do Guaíba

Os níveis que aparecem no dashboard dependem de qual régua os mediu, e em maio de 2024 foram duas.

A régua histórica de Porto Alegre é a do Cais Mauá (estação 87450004), operada pelo DRHS/SEMA-RS. É nela que estão a cota de inundação de 3,00 m, o recorde de 1941 (4,76 m) e a série histórica da cidade. Ela foi danificada pela cheia e parou de transmitir em 02/05/2024.

O pico foi medido numa régua emergencial instalada pelo SGB na Usina do Gasômetro em 03/05, cuja série está preservada na estação 87444000. As duas não estão no mesmo nível: o governo do RS confirmou o desnível e definiu cotas próprias para o Gasômetro, de 3,60 m para inundação e 3,15 m para alerta, contra 3,00 e 2,50 no Cais Mauá. A [nota institucional conjunta da ANA e do SGB](https://www.gov.br/ana/pt-br/assuntos/noticias-e-eventos/noticias/ana-e-servico-geologico-do-brasil-fazem-readequacoes-em-estacao-de-monitoramento-do-rio-guaiba-em-porto-alegre-rs) registra que o zero da régua emergencial equivale a 1,18 m abaixo do nível médio do mar.

O SGB depois reconstruiu o pico na referência do Cais Mauá: 5,37 m. Como a simulação do INCT e as manchas do IPH usam essa régua, é esse o valor que o dashboard marca como pico de 2024. A série horária compilada pela equipe continua em uso para a cronologia das paradas das ETAs, onde o 5,35 m é o da régua do Gasômetro.

## Limitações

**Simulação.** Depende dos prédios mapeados no OpenStreetMap, e a população atingida é estimada, não contada. O piso de 3,0 m e o teto de 10,0 m são limites da simulação, não do fenômeno.

**ETAs, telas 2 e 3.** As fontes informam o dia e o período de cada parada, nunca a hora, então o nível em que cada uma parou é uma faixa estimada. Entre 02/05 às 23h15 e 03/05 às 15h não há leituras, e a estimativa de Moinhos de Vento tem confiança baixa. Os limiares vêm da régua do Gasômetro, enquanto o nível do controle deslizante é o da simulação, referenciado ao Cais Mauá: a equivalência entre as duas não está estabelecida, então a situação das ETAs é indicativa.

**OpenStreetMap.** A cobertura é colaborativa e pode estar incompleta. Os registros de educação não trazem classificação confiável por rede ou etapa de ensino.

**Bairros.** 19 nomes das listas do Dmae são vilas ou loteamentos que não correspondem a bairros oficiais e ficam de fora do cruzamento.

**Base ANA/SGB.** Tem granularidade municipal. Porto Alegre aparece nela com cinco registros idênticos, o que a torna inadequada para análise dentro da cidade, embora sirva para comparar municípios.

O método está detalhado nos relatórios em `relatorios/` e nos expanders de fontes e limitações de cada tela.

## Estrutura do repositório

```
app/                      dashboard (Streamlit)
  app.py                  ponto de entrada: navegação entre as telas
  tela1_simulacao.py      a tela 1, e assim por diante até a tela5
  etas_limiar.py          lógica da tela 3: em que nível cada ETA parou
  dados.py                leitura dos arquivos, com cache
  comum.py                cores, formatação pt-BR, slider e mapa compartilhados
scripts/
  coleta_overpass.py      coleta do OpenStreetMap pela Overpass API
  coleta_bairros.py       malha oficial de bairros e POAGEODATA
  serie_nivel_guaiba.py   série do nível a partir dos arquivos da ANA
  limpeza_data_json.py    limpeza do JSON do INCT
  limpeza_censo_cnefe.py  Censo 2022 e CNEFE por bairro
  limpeza_s2id.py         registros de desastres do S2iD
  coleta/                 download do Atlas de Risco e do banco de cheias
notebooks/
  limpeza_overpass.ipynb     limpeza do OSM, com log de decisões
  integracao_bairros.ipynb   integração das bases pela chave de bairro
  analise_exploratoria.ipynb Censo, CNEFE e S2iD
  exploracao_bairros.ipynb   malha de bairros e POAGEODATA
  dados_openmeteo.ipynb      série meteorológica
  eda_...v2_tratado.ipynb    tratamento da base ANA/SGB
  atlas/                     tabelas municipais do Atlas de Risco
  cheias_guaiba/             manchas de inundação do banco do IPH
dados/
  originais/   dados como foram obtidos
  brutos/      downloads do IBGE e do S2iD
  externos/    bases de outras frentes (origem em dados/externos/README.md)
  referencia/  malha de bairros, JSON do INCT e de-para de nomes
  extraidos/   tabelas extraídas do Atlas de Risco
  tratados/    saídas das etapas de tratamento
  processados/ resultados da limpeza e da integração
relatorios/    relatório final, relatórios de andamento e documentação das bases
.streamlit/config.toml   tema do dashboard
```

## Equipe

| Pessoa | Frente |
|---|---|
| Gabriel Erich Franco | Simulação do INCT, malha de bairros, POAGEODATA e tela 5 |
| João Antônio Silva | Base ANA/SGB de vulnerabilidade a inundações e Open-Meteo |
| Lucas Freitas | Banco de cheias do IPH/UFRGS e Atlas de Risco 2025 |
| Luiggi Nóbrega | OpenStreetMap, nível do Guaíba, ETAs, integração e dashboard |
| Luiza Maciel | Censo 2022, CNEFE, S2iD e tela 4 |

## Uso de IA

A IA foi utilizada para escrever e revisar código (coleta, notebooks e dashboard), conferir fontes, e apoiar o time na documentação. Todos os números foram gerados ou conferidos por scripts sobre os dados. Todas as decisões de análise foram da equipe.