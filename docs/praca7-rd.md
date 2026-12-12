# Praça Sete (BH) — pesquisa e desenvolvimento

Registro de pesquisa e das decisões de P&D para transformar este projeto no
jogo de corrida urbano: **apenas o mapa da Praça Sete, em Belo Horizonte**,
reaproveitando deste simulador a **física e a direção dos veículos**; todo o
resto (integração com o [VehicleCraft](https://github.com/raillen/vehicle-craft),
conteúdo, apresentação) será implementado pelo mantenedor a partir deste
documento. Este PR é **somente documentação** — o código correspondente entra
em PR próprio depois.

## 1. O lugar

- A **Praça Sete de Setembro** fica no Centro de BH, no cruzamento da
  **Av. Afonso Pena com a Av. Amazonas** (com as ruas Rio de Janeiro e
  Carijós no entorno) — nó de intersecção no OSM `32448893`
  (−19.9191622, −43.9386815).
- No centro da praça está o **Obelisco** ("Pirulito"), presente de Betim a BH
  pelo Centenário da Independência (1922): nó OSM `316999351`
  (−19.9191023, −43.9385851), Wikidata Q30939509.
- É a praça mais movimentada do hipercentro e tratada como seu "marco zero"
  (a Câmara Municipal observa que não há marco zero oficial; o geográfico
  seria a Praça da Estação — registrado para não reproduzir a lenda como fato).
- Referências consultadas: Wikipedia ("Praça Sete de Setembro"), UFMG
  (marcos da arquitetura de BH), guias do centro (QuintoAndar/Buser),
  Wikimedia Commons (categoria do obelisco).

## 2. Desenho do circuito (sobre ruas reais)

O loop foi montado sobre o grafo real do OpenStreetMap, exigindo **nós de
intersecção compartilhados** entre as ruas (nada desenhado à mão):

| Trecho | De → Até | Comprimento |
| --- | --- | --- |
| Av. Afonso Pena | Praça Sete → cruzamento com a Rua da Bahia (`8875756076`) | ~380 m |
| Rua da Bahia | → cruzamento com a Av. Amazonas (`2827402529`), com ponte final curta pela Rua dos Caetés | ~535 m |
| Av. Amazonas | → de volta à Praça Sete | ~400 m |
| **Total** | loop fechado, reamostrado a cada 5 m | **1.314 m** |

Vizinhos dessa escolha: a Rua Espírito Santo e a Rua dos Tupinambás também
cruzam as duas avenidas a menos de um quarteirão (expansão natural do
traçado). A oeste ficam a Praça Raul Soares, a Rua dos Goitacazes e a
Avenida Augusto de Lima, para um segundo ciclo se o mapa crescer.

## 3. Fontes de dados e pipeline

- **OpenStreetMap** (API 0.6 `/map`, bbox −19.9320…−19.9135 /
  −43.9490…−43.9285; 5,2 MB): ruas, 1.029 prédios (ways `building`), árvores
  (`natural=tree`) e o obelisco. Licença **ODbL** — atribuição obrigatória
  nas telas/creditos do jogo.
- **Open-Elevation** (`api.open-elevation.com`): elevação ao longo do loop.
  Base ≈ 881,6 m na Praça Sete. O serviço tem rate-limit (HTTP 429 em rajada);
  o gerador tem retry com espera e um modo offline que reaproveita o perfil
  já gerado.
- Geração (a vir no PR de código): `scripts/build_praca7.py` encadeia os
  trechos por Dijkstra com custo por nome de rua (rua-alvo ×1, conector sem
  nome ×5, outra rua ×50 — necessário porque o fim da Rua da Bahia só liga
  pela Rua dos Caetés), suaviza com Chaikin, condiciona a elevação (abaixo)
  e emite a pista no formato `{name, step, points, segments, origin}` mais
  um arquivo de cidade (prédios/árvores/obelisco).

### Condicionamento da elevação (bug encontrado e corrigido)

Amostrar o DEM de perto produziu **degraus entre células SRTM de ~30 m**:
grades de −120%/+84% e 16,8 m de variação em janelas de 25 m — o carro
"pulava como borracha" nessas cristas. A correção amostra a elevação a cada
25 m, interpola, suaviza (6 passes) e **limita a grade a ~12%** por projeção
simetrica iterada (o clamp sequencial oscila no fechamento do loop).
Resultado medido: grades entre −12% e +12,6%, ondulação máxima em 25 m de
3,1 m — perfil de rua real.

### Aterrissagem ("efeito bola de borracha")

Na física, ao sair do voo o `prevComp` guardava o clamp aéreo (−0,12); no
primeiro frame de contato a taxa de compressão estourava o limite de
4 m/s × amortecedor de compressão ≈ 20,8 kN de pico, catapultando o carro.
Correção: no primeiro frame de contato após o voo, reiniciar o estado do
amortecedor pela compressão medida naquele frame. Verificação por telemetria
(auto-drive): travessia da antiga crista a 117–153 km/h **colada no chão**,
zero erros de console.

## 4. O carro: VehicleCraft → GLB → física deste projeto

O veículo dirigível passa a ser o gerado no **VehicleCraft** e exportado em
GLB, entrando pelo kit de modelo externo que este simulador já tinha
(`spec.visual.model`):

- Exportação headless a partir do checkout do VehicleCraft (preset
  `car.compacto-moderno`, LOD1): 147 peças, 17.609 triângulos, ~5 MB.
  Nós `wheel.front.left.tire/rim/disc/caliper` casam por `wheelTag`;
  materiais `lamp-emitter-low-beam_*` / `lamp-emitter-brake_*` ligam farol
  baixo e luz de freio. Limitação conhecida: a pinça gira junto com a roda.
- Alinhamento: o GLB do VehicleCraft aponta +Z para a frente; o kit rotaciona
  π. Eixos do modelo em z = ±1,315 m; `dz = 0,263` alinha o miolo dos eixos do
  modelo ao miolo dos eixos da física (CG a 60% no dianteiro, hatch FWD).
- Spec de física derivada do modelo exportado (`vehiclecraft-spec.json`):
  massa estimada 1.326 kg e inércia pitch/yaw/roll [2244, 2359, 593] por
  fórmula documentada sobre as dimensões — **estimativa v1**. A massa
  derivada de verdade é item de roadmap no VehicleCraft ("Direção — massa,
  tração e definições físicas", com Ackermann, caster/KPI, tração e modelo
  de pneu); quando existir lá, a spec passa a consumi-la.

## 5. Modelos pelo navegador: PolyCraft e FloraGen

Os modelos de cenário foram gerados **pelas interfaces web dos studios**
(raillen.com/polycraft e raillen.com/flora-gen), não por arquivos de repo:

- **PolyCraft — preset "Prédio Urbano"**: GLB de 10,8 MB exportado; texturas
  reduzidas para 256 px (5,7 MB). No jogo, o modelo é mesclado por material
  (1378 meshes → poucos draws; geometrias precisam ser convertidas para
  non-indexed antes do merge) e colocado sobre os 3 maiores prédios OSM num
  raio de 320 m da praça, escalado ao footprint e à altura do OSM.
- **FloraGen — preset "Ipê"**: exportação com "Resolução da malha" no mínimo
  (48), "Densidade de folhas" 0,55 e "Densidade floral" 0,6 (356 mil →
  191 mil triângulos; 18,5 MB → 9,2 MB após otimizar texturas). Plantado nas
  5 árvores OSM mais próximas do obelisco.
- **Lições de operação**: o download direto dos studios falhou (0 bytes) tanto
  no navegador embutido quanto em Chrome headless; o caminho que funcionou
  foi capturar o `Blob` do GLB na página (interceptar `createObjectURL`) e
  transferir em chunks de 32 KiB **com um `btoa` por chunk** — btoa por
  subchunk injeta padding no meio da string e trunca a decodificação.
  Assets grandes + download programático pedem esse cuidado.

## 6. Referências de física avaliadas

Triagem sobre clones rasos (2026-12-11); detalhes e vereditos completos no
roadmap do VehicleCraft ("Referências de física avaliadas"). Resumo:

| Projeto | Licença | Uso previsto |
| --- | --- | --- |
| TarboCharger | MIT | Candidato nº 1 a porte seletivo p/ TS (Pacejka, Ackermann, 6-DOF determinístico) |
| Open-Car-Dynamics (TUM) | Apache-2.0 | Referência de arquitetura/validação; Python como oráculo offline |
| FSAE Vehicle Dynamics Simulator | MIT | Fórmulas em TS já (cinemática de suspensão, massa) |
| car-physics-pacejka | BSD-2 | Equações do similarity method; sem toolchain acados |
| KinetiForge | MIT | Conceitual (tabelas de suspensão, momento angular roda↔chassi) |
| racecar-physics-sim | ISC (só package.json) | Só referência de comportamento (cannon-es já rejeitado aqui) |

Regra para qualquer porte: atribuição em `THIRD_PARTY_NOTICES.md`, reconciliar
com a licença do projeto (MIT), ADR se entrar dependência nova, e manter o
determinismo headless (sem DOM, relógio ou `Math.random` no núcleo).

## 7. Estado e próximos passos

- [x] Loop Praça Sete sobre ruas reais + elevação condicionada.
- [x] Correção do quique (perfil + aterrissagem), verificada por telemetria.
- [x] Carro do VehicleCraft dirigível (spec v1), modelos PolyCraft/FloraGen em cena.
- [ ] Volta completa pilotada pelo mantenedor (sensação/suspensão) e conferência dos ipês em cena.
- [ ] Massa/inércia derivadas substituindo a estimativa v1 (roadmap do VehicleCraft).
- [ ] Tráfego, pedestres e semáforos; expansão para quarteirões vizinhos (Raul Soares, Augusto de Lima).
- [ ] Build Android (Capacitor) com os modelos novos e revisão de desempenho/disco (~26 MB em `public/models/`).

> Nota de escopo: este documento registra a pesquisa e o desenho. Os arquivos
> de código, dados gerados e modelos desta branch entram em PR separado.
