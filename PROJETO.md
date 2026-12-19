# Projeto Cockpit PVC 32 mm — Logitech G29 (Volante, Câmbio e Pedais)

Projeto dimensional completo baseado nas imagens de referência do repositório (`1.webp` a `5.webp`), calculado pelas cotas oficiais **ABNT NBR 5648 (PVC Soldável 32 mm)** com fechamento geométrico 3D (erro `0,0 mm` em todas as malhas) e calibrado para **montagem a seco (sem cola)**.

---

## 1. Dimensões Finais Aproximadas

* **Altura total (topo do suporte do volante):** `81 cm`
* **Largura principal (estrutura):** `68 cm`
* **Largura total (com suporte lateral do câmbio):** `85 cm` *(extensão de ~17 cm à direita)*
* **Comprimento (profundidade da base):** `54 cm`
* **Altura aproximada do câmbio:** `52 cm` do chão *(ajustável)*

---

## 2. Lista de Compras (Checklist)

> **Importante:** compre o tubo e todas as conexões da **mesma marca** (ex.: Tigre ou Amanco, linha **PVC Soldável 32 mm / 1" marrom — água fria**) para garantir encaixe firme e uniforme sem cola. Evite tubo branco de esgoto (parede fina).

### Tubos e Conexões (32 mm Soldável)
- [ ] **Tubo PVC Soldável 32 mm:** `12 metros` *(2 barras de 6 m ou 4 barras de 3 m — o projeto consome ~9,5 m)*
- [ ] **Joelho 90° (32 mm):** `11 unidades` *(4 na base, 3 no meio/câmbio, 4 no topo)*
- [ ] **Tê 90° (32 mm):** `21 unidades` *(11 na base, 6 no meio/câmbio, 4 no topo — ou 20 se não usar o Tê central no cano do câmbio)*

### Ferramentas e Acessórios Recomendados
- [ ] Arco de serra (lâmina para metal/PVC) + trena + caneta permanente
- [ ] **Martelo de borracha** *(essencial para assentar os encaixes sem cola)*
- [ ] **Fita veda-rosca ou fita isolante** *(para aumentar o atrito em conexões eventualmente mais folgadas)*
- [ ] **Pés antiderrapantes ou tiras de EVA/borracha** *(para a base não escorregar no piso)*
- [ ] **Abraçadeiras de nylon (enforca-gato) grossas** *(para fixar os pedais G29 na base)*
- [ ] *(Opcional)* **Chapa de MDF/madeira `30 × 20 × 1,5 cm`** para o volante e **`15 × 15 cm`** para o câmbio, ou tira de câmara de ar/borracha nos canos para evitar giro sob Force Feedback
- [ ] *(Opcional)* **4 parafusos pequenos com porca** *(trava mecânica desmontável nos pontos de maior torque, caso necessário)*

---

## 3. Calibração do Encaixe a Seco (Faça Antes de Cortar!)

A bolsa do PVC soldável 32 mm tem `22 mm` de profundidade total, mas por ser levemente cônica, **sem cola** o tubo costuma travar entre `17 mm` e `20 mm`:

1. Corte **1 pedaço de teste de `100 mm` (10,0 cm)**.
2. Encaixe-o firme em um Tê 32 mm batendo com o martelo de borracha (exatamente como pretende montar o cockpit).
3. Meça quanto sobrou para fora e subtraia de `100 mm` → esse é o seu **encaixe real ($P$)**.
   * **$P \approx 18\text{ mm}$** → siga a coluna **Encaixe 18 mm**.
   * **$P \approx 20\text{ mm}$** → siga a coluna **Encaixe 20 mm**.
   * **Outro valor:** para cada `+1 mm` que entrar a mais na bolsa, adicione **`+2 mm`** no corte (1 mm em cada ponta).

---

## 4. Plano de Corte de Precisão (PVC 32 mm)

### Fase 1 — Estrutura Principal (cortar primeiro e montar a seco)

| Status | Grupo | Peça | Qtd | Encaixe 18 mm | Encaixe 20 mm | Observação |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| [ ] | **Base (Y)** | Niples das laterais da base | 10 | **53 mm** | **57 mm** | 5 em cada lateral (vão visível ~17 mm) |
| [ ] | **Base (X)** | Barra traseira + 2 barras dos pedais | 3 | **599 mm** | **603 mm** | Mesma medida exata nas 3 |
| [ ] | **Base (X)** | Niples da barra frontal (pontas) | 2 | **55 mm** | **55 mm** | Entre o joelho frontal e o Tê da diagonal |
| [ ] | **Base (X)** | Centro da barra frontal | 1 | **391 mm** | **403 mm** | Entre os 2 Tês das diagonais |
| [ ] | **Colunas (Z)** | Coluna traseira esquerda | 1 | **600 mm** | **608 mm** | — |
| [ ] | **Colunas (Z)** | Colunas frontais (Esq. e Dir.) | 2 | **604 mm** | **612 mm** | `+3,5 mm` p/ compensar cota Tê vs Joelho |
| [ ] | **Colunas (Z)** | Coluna traseira direita (inferior) | 1 | **455 mm** | **459 mm** | Define a altura do câmbio (~52 cm do chão) |
| [ ] | **Colunas (Z)** | Coluna traseira direita (superior) | 1 | **97 mm** | **105 mm** | Entre o Tê do câmbio e o Tê lateral superior |
| [ ] | **Braços (Y)** | Braço lateral superior (traseiro) | 2 | **65 mm** | **69 mm** | Entre coluna traseira e Tê da barra frontal |
| [ ] | **Braços (Y)** | Braço lateral superior (frontal) | 2 | **149 mm** | **153 mm** | Até o joelho da coluna frontal |
| [ ] | **Topo (Z)** | Prolongadores verticais traseiros | 2 | **80 mm** | **80 mm** | Ligam colunas traseiras ao topo traseiro |
| [ ] | **Topo (Z)** | Prolongadores verticais frontais | 2 | **84 mm** | **84 mm** | `+3,5 mm` p/ nivelar com a barra traseira |
| [ ] | **Topo (X)** | Barra superior traseira (2 metades) | 2 | **275 mm** | **279 mm** | Ligam joelhos das pontas ao Tê central |
| [ ] | **Topo (X)** | Niples da barra superior frontal | 2 | **55 mm** | **55 mm** | **Igual aos da base** (diagonais sem torção) |
| [ ] | **Topo (X)** | Meio da barra superior frontal | 2 | **171 mm** | **179 mm** | Entre Tê da diagonal e Tê central |
| [ ] | **Topo (Y)** | Ponte central do topo | 1 | **68 mm** | **72 mm** | `+3,5 mm` maior que o braço lateral traseiro |
| [ ] | **Câmbio** | Barra inferior do câmbio | 1 | **125 mm** | **129 mm** | Do Tê traseiro direito ao joelho inferior |
| [ ] | **Câmbio** | Perna vertical do câmbio | 1 | **458 mm** | **462 mm** | De joelho a joelho |

### Fase 2 — Peças de Fechamento (conferir no local antes de cortar!)

Monte a Fase 1 a seco e confirme as medidas direto na estrutura com a trena antes de cortar estas peças:

| Status | Grupo | Peça | Qtd | Encaixe 18 mm | Encaixe 20 mm | Conferência no local |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| [ ] | **Diagonais** | Barras diagonais frontais | 2 | **783 mm** | **787 mm** | Meça face-a-face entre os Tês alinhados e some `2 × P` |
| [ ] | **Câmbio** | Barra superior *(sem Tê central)* | 1 | **154 mm** | **158 mm** | Gire o Tê da coluna ~30° p/ trás até apontar p/ o joelho, meça face-a-face e some `2 × P` |
| [ ] | **Câmbio** | *(Alternativa: com 1 Tê central, igual à foto)* | 2 | **53 mm** | **57 mm** | Mesma conferência descontando o Tê central (`85 mm`) |

---

## 5. Passo a Passo de Montagem

1. **Base no chão:** monte primeiro as duas laterais (4 Tês + 5 niples de `53/57 mm` + cantos). Depois encaixe as 4 barras transversais (traseira, 2 dos pedais e frontal com os Tês das diagonais). Bata com o martelo de borracha sobre um piso plano para ficar no esquadro.
2. **Colunas e braços laterais:** encaixe as 4 colunas verticais na base e feche a parte de cima com os braços laterais superiores (`65/69 mm` + Tê + `149/153 mm` + Joelho).
3. **Quadro do topo (suporte do volante):** monte o retângulo do topo separado (barra traseira + ponte central + barra frontal com Tês das diagonais) e encaixe por cima dos 4 prolongadores verticais (`80 mm` atrás e `84 mm` na frente).
4. **Barras diagonais (Fase 2):** alinhe os Tês da barra superior frontal com os Tês da barra inferior frontal (basta girá-los no eixo), confira a medida real, corte e encaixe.
5. **Suporte lateral do câmbio:** encaixe a barra inferior (`125/129 mm`), a perna vertical (`458/462 mm`), gire o Tê da coluna traseira direita em ~30° para trás e encaixe a barra superior do câmbio.
6. **Teste ergonômico com sua cadeira:**
   * **Altura do volante:** ajuste igualmente as 3 colunas principais (`600/604 mm`) e a parte inferior da coluna direita (`455 mm`) se quiser mais baixo ou mais alto.
   * **Altura do câmbio:** para subir `+5 cm`, some `+50 mm` na coluna direita inferior (`455 → 505 mm`), subtraia `-50 mm` da superior (`97 → 47 mm`) e some `+50 mm` na perna vertical do câmbio (`458 → 508 mm`).

---

## 6. Dicas para Logitech G29 + Cadeira Própria (Sem Cola)

* **Firmeza sem cola:** assente todas as juntas com martelo de borracha. Em qualquer conexão que ficar levemente folgada, passe **1 volta de fita veda-rosca ou fita isolante** na ponta do tubo antes de encaixar.
* **Evitar giro do volante e do câmbio:** o Force Feedback do G29 gera torque de rotação no tubo redondo.
  * **Melhor opção:** prenda uma tábua de MDF (`30 × 20 cm`) sobre as duas barras do topo com abraçadeiras de nylon grossas e fixe o G29 nela (ou revista o tubo com tira de câmara de ar/borracha).
  * **Trava desmontável (se girar):** faça um furo passante fino (`3 mm`) atravessando conexão + tubo apenas nos 2 joelhos do topo e no encaixe do câmbio e coloque um parafuso pequeno com porca.
* **Pedais G29 (`42,9 × 31,1 cm`):** como o pedal de freio do G29 é rígido, prenda a base dos pedais às barras inferiores com abraçadeiras de nylon grossas.
* **Cadeira com rodinhas:** use travas de rodinha, tapete emborrachado ou uma cinta curta ligando a base da cadeira à barra traseira inferior do cockpit para a cadeira não recuar nas frenagens fortes.
