# Grupo 1 — ETP UEMA 2026.2

**Projeto:** Redutor Parafuso Sem-Fim e Coroa com Carcaça Funcional Aletada IP66 — Acionamento da Comporta **ETA Italuís** (`T₂ = 3000 N·m`)  
**Dados principais:** `m = 8,0 mm` · `Z₁ = 1 (RH)` · `Z₂ = 39 (39:1)` · `q = 17,5` · `γ = 3,27°` · `d₁ = Ø 140 mm` · `d₂ = Ø 312 mm` · `a = 226,00 ± 0,05 mm` · `b₁ = 120 mm` · `b₂ = 90 mm` · Sem-fim embaixo em banho de óleo `ISO VG 680` · Carcaça em ferro fundido `EN-GJL-250` com **14 aletas funcionais de resfriamento** (`7` circunferenciais no tambor + `7` verticais no cárter, área dissipativa `≈ 1,62 m²`) · Massa total `225,5 kg`.

---

## Pré-visualização da Montagem 3D

| Isométrico — Carcaça Transparente + Internas Sólidas | Isométrico — Montagem Final 100% Sólida |
| :---: | :---: |
| ![Carcaça Transparente](02_Renders_3D/ETA_Italuis_Isometrico_Carcaca_Transparente.png) | ![Montagem Sólida](02_Renders_3D/ETA_Italuis_Isometrico_Montagem_Solida.png) |

## Desenho Técnico ABNT A3 (1º Diedro · Vista Principal, Corte A–A, Meio-Corte, Planta e Detalhes Cotados B e C)

![Desenho Técnico ABNT A3](01_Desenhos_Tecnicos_ABNT/ETA_Italuis_Desenho_Tecnico_ABNT_A3_Carcaca_Memorial_16MnCr5.png)

---

## Estrutura de Arquivos (prontos para download direto)

### `01_Desenhos_Tecnicos_ABNT/`
- `ETA_Italuis_Desenho_Tecnico_ABNT_A3_Carcaca_Memorial_16MnCr5.pdf` / `.png` — Prancha A3 vetorial e PNG no padrão do memorial (`16MnCr5` + `CuSn12` + `SAE 1045` + `EN-GJL-250` + `100Cr6` + `Inox A2-70`).
- `ETA_Italuis_Desenho_Tecnico_ABNT_A3_Carcaca_Apostila_ABNT1020_DINBZ12.pdf` / `.png` — Prancha A3 alternativa com a nomenclatura das tabelas da apostila (`ABNT 1020 Cementado` + `Bronze Centrifugado DIN BZ 12` + `ABNT 1045` + `GG-25`).

### `02_Renders_3D/`
- `ETA_Italuis_Isometrico_Carcaca_Transparente.png` — Isométrico com a carcaça aletada translúcida expondo todas as peças internas em cores sólidas.
- `ETA_Italuis_Isometrico_Montagem_Solida.png` — Isométrico da montagem final totalmente sólida (acabamento epóxi azul industrial).
- `ETA_Italuis_Vistas_Ortograficas_Carcaca_Solida.png` — Prancha consolidada com as 4 vistas ortográficas (Frontal, Lateral, Superior e Corte A–A).
- `ETA_Italuis_01_Vista_Frontal_Carcaca.png` · `02_Vista_Lateral_Carcaca.png` · `03_Vista_Superior_Carcaca.png` · `04_Corte_AA_Carcaca.png` — Vistas individuais em cores sólidas.
- `ETA_Italuis_SemCarcaca_Isometrico_Interno.png` · `ETA_Italuis_SemCarcaca_Vistas_Internas.png` — Vistas internas sem a carcaça destacando o engrenamento e os 4 rolamentos.

### `03_Modelos_3D_3MF/`
- `Italuis_01_WormShaft_16MnCr5.3mf` — Parafuso sem-fim (`Z₁ = 1`, `Ø 140`)
- `Italuis_02_BronzeRim_CuSn12.3mf` — Aro dentado da coroa em bronze centrifugado (`Z₂ = 39`, raiz `16 mm`)
- `Italuis_03_SteelHub_SAE1045.3mf` — Cubo central em aço `SAE 1045` (`8× M12`)
- `Italuis_04_OutputShaft_D85.3mf` — Eixo de saída `Ø 85 / Ø 80 mm` com chaveta `22 mm`
- `Italuis_05_FinnedHousing_ENGJL250.3mf` — Carcaça funcional aletada IP66 em ferro fundido `EN-GJL-250`
- `Italuis_06_BearingRaces_100Cr6.3mf` — Anéis dos 4 rolamentos (`2× 32212` + `2× 22216`)
- `Italuis_07_BearingRollers_100Cr6.3mf` — Rolos cônicos/cilíndricos e gaiolas de latão
- `Italuis_08_HardwareTrim_InoxA270.3mf` — Respiro com secante, visor de nível, bujão de dreno e fixações Inox `A2-70`
