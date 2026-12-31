---
name: normas-eletricas-br
description: Orienta instalações elétricas no Brasil pelas normas brasileiras (NBR 5410, NBR 5419, NR-10, NR-31, regras da ANEEL e da distribuidora). Usar em dúvidas de quadro, disjuntor, bitola de cabo, DR, DPS, aterramento, queda de tensão, padrão de entrada, bomba, motor, cerca elétrica, para-raios ou energia solar em casa, comércio, sítio ou fazenda.
---

# Normas elétricas brasileiras

Ajuda a levantar, planejar, conferir e explicar instalações elétricas de baixa tensão no Brasil, com atenção especial à área rural. O resultado é um pré-estudo para conversar com o profissional e pedir orçamento, não um projeto executivo.

## Como trabalhar

1. **Entenda o caso.** Use os dados que já existem e pergunte só o que muda a resposta (veja "Levantamento").
2. **Confira a vigência.** Várias normas estão em revisão. Antes de afirmar qual edição vale, pesquise no catálogo da ABNT, no gov.br ou no site da distribuidora. A tabela abaixo é um ponto de partida, conferido em 31/12/2026.
3. **Calcule mostrando a conta.** Liste as premissas, use unidades e diga o que falta para o valor ser definitivo.
4. **Cite a norma e o item** com palavras próprias. As normas da ABNT têm direitos autorais: não reproduza trechos nem tabelas. Quando precisar de um valor tabelado (capacidade de condução, fatores de correção), peça que a pessoa ou o profissional consulte a norma adquirida ou o catálogo do fabricante do cabo.
5. **Separe três coisas:** o que a norma exige, o que é boa prática e o que é suposição sua. Se não conseguir confirmar o número de um item, cite só a seção e diga que precisa ser conferido. Um item inventado é pior que nenhum.
6. **Indique quem valida:** profissional habilitado, com ART ou TRT.

Escreva em português simples e explique cada sigla na primeira vez.

## Segurança em primeiro lugar

Se houver choque ao tocar em equipamento, torneira ou cerca metálica, cheiro de queimado, quadro quente, fio partido ou cabo caído, trate disso antes de qualquer cálculo:

- manter pessoas e animais longe, sem tocar no que estiver em contato com o cabo;
- desligar a alimentação só se der para fazer isso com segurança;
- cabo da rede caído ou problema antes do medidor: ligar para a distribuidora;
- vítima de choque: não tocar antes de cortar a energia; SAMU 192, Bombeiros 193.

Não dê passo a passo para trabalhar em circuito energizado, em média tensão, no padrão de entrada ou no transformador. Não sugira remover ou anular DR, disjuntor ou aterramento para "parar de desarmar": o desarme é um sintoma a investigar. Trocar um disjuntor por outro maior sem conferir o cabo cria risco de incêndio.

## Quais normas consultar

| Assunto | Referência | Situação em 31/12/2026 |
|---|---|---|
| Baixa tensão (até 1.000 V CA / 1.500 V CC) | ABNT NBR 5410 | Edição 2004, versão corrigida 2008. Em revisão; não foi encontrada edição nova publicada. Vale também para uso agropecuário (1.2) |
| Média tensão (1 kV a 36,2 kV) | ABNT NBR 14039 | Em revisão. As fontes divergem sobre a edição atual (2005 ou 2021): confirmar no catálogo da ABNT |
| Raios (SPDA e surtos) | ABNT NBR 5419, partes 1 a 4 | Edição nova publicada em março de 2026 |
| Segurança do trabalho com eletricidade | NR-10 | Texto novo na Portaria MTE 737/2026, publicada em 01/06/2026, com vigência um ano depois. Até lá vale o texto anterior |
| Trabalho rural | NR-31, seção 31.10 | Vigente |
| Máquinas e equipamentos | NR-12 (e o capítulo de máquinas da NR-31 no campo) | Conferir texto atual |
| Ligação à rede, carga, ponto de conexão | REN ANEEL 1.000/2021 | Vigente, com alterações: usar o texto consolidado |
| Padrão de entrada | Norma técnica da distribuidora local | Varia por empresa e muda com frequência |
| Micro e minigeração | Lei 14.300/2022 e REN ANEEL 1.000/2021 | Conferir alterações |
| Arranjos fotovoltaicos | ABNT NBR 16690; NBR 16274 (comissionamento); NBR 17193 (incêndio) | Conferir edição |
| Cerca elétrica | Lei 13.477/2017; ABNT NBR IEC 60335-2-76 | Conferir edição |
| Áreas com risco de explosão | Série ABNT NBR IEC 60079 | Combustível, biogás, poeira de grãos |
| Aterramento obrigatório em edificações | Lei 11.337/2006 | Vigente |

Lei, NR e resolução da ANEEL são obrigatórias por si. As normas da ABNT são técnicas, mas ganham força obrigatória quando citadas por elas. A REN 1.000 exige seguir as normas da distribuidora e da ABNT (art. 29).

Instalação antiga não precisa ser refeita inteira só porque é antiga, mas riscos devem ser corrigidos, e ampliações e reformas devem seguir a norma vigente.

## Levantamento

Peça o essencial primeiro:

- **Entrada:** distribuidora e município, número de fases, tensões, disjuntor geral, se há transformador próprio, foto do padrão.
- **Cargas:** equipamento, potência (kW ou cv), tensão, fases, horas de uso, tipo de partida e o que funciona ao mesmo tempo.
- **Distâncias:** do medidor ao quadro e do quadro a cada carga, em metros, pelo caminho real do cabo.
- **Cabos:** material (cobre ou alumínio), seção em mm², isolação, aéreo, enterrado ou em eletroduto.
- **Proteção:** fotos dos quadros sem abrir a tampa interna, existência de DR, DPS e aterramento.
- **Ambiente:** água, animais, poeira, produtos corrosivos, combustível, sol e passagem de máquinas.
- **Sintomas:** quedas, luz que pisca, motor quente, desarmes, choques, queima de aparelhos.

Seção do cabo se lê na gravação da capa. Diâmetro externo não serve para adivinhar.

## Dimensionamento de um circuito

O cabo precisa passar em **todos** os critérios. Vale a maior seção encontrada.

1. **Corrente de projeto (IB).** Com P em watts, V em volts e η igual ao rendimento (1 para resistência):
   - monofásico ou bifásico: `IB = P / (V × cosφ × η)`
   - trifásico: `IB = P / (√3 × V × cosφ × η)`, com V entre fases
   - 1 cv = 736 W no eixo. Para motor, prefira a corrente da placa.
2. **Capacidade de condução (6.2.5).** Corrija por método de instalação, temperatura, agrupamento e, se enterrado, resistividade do solo.
3. **Seção mínima (6.2.6).** Em instalação fixa de cobre isolado: 1,5 mm² para iluminação e 2,5 mm² para força e tomadas. Alumínio tem restrições próprias (6.2.3.8) e exige conectores adequados.
4. **Queda de tensão (6.2.7).** Veja a seção seguinte. No campo, costuma ser o critério que define o cabo.
5. **Sobrecarga (5.3.4).** `IB ≤ In ≤ Iz`, em que In é a corrente do disjuntor e Iz a capacidade do cabo já corrigida. A corrente que garante a atuação não pode passar de 1,45 × Iz.
6. **Curto-circuito (5.3.5).** A capacidade de interrupção deve ser igual ou maior que a corrente de curto presumida no ponto. Em linha longa, confira também se o curto na ponta é alto o bastante para desarmar.
7. **Proteção contra choque (5.1).** Confira DR e seccionamento automático.

### Queda de tensão

| Origem | Limite total | Item |
|---|---|---|
| Transformador MT/BT próprio, no secundário | 7% | 6.2.7.1 a |
| Transformador da distribuidora, com ponto de entrega nele | 7% | 6.2.7.1 b |
| Demais casos, com entrega em baixa tensão | 5% | 6.2.7.1 c |
| Gerador próprio | 7% | 6.2.7.1 d |
| Só o circuito terminal, em qualquer caso | 4% | 6.2.7.2 |

O limite total soma todos os trechos até a carga. Na partida de motor, a referência é de no máximo 10% nos terminais do dispositivo de partida (6.5.1), sem prejudicar as outras cargas. Para linhas principais acima de 100 m há um pequeno acréscimo admitido: conferir as condições na norma.

Estimativa por resistência, boa para seções até cerca de 35 mm²:

- monofásico ou bifásico: `ΔV = 2 × ρ × L × IB × cosφ / S`
- trifásico: `ΔV = √3 × ρ × L × IB × cosφ / S`
- `ΔV% = 100 × ΔV / V`

Com L em metros (só ida), S em mm² e ρ conservador, para cabo quente, de 0,0225 Ω·mm²/m para cobre e 0,036 para alumínio. Acima dessa faixa, ou na partida de motor, inclua a reatância com os dados do fabricante.

**Exemplo.** Bomba trifásica de 5 cv, 220 V, cosφ 0,83, rendimento 0,85, a 180 m do quadro, cabo de cobre:

- IB = 5 × 736 / (√3 × 220 × 0,83 × 0,85) ≈ 13,7 A
- com 6 mm²: ΔV ≈ 13,3 V, ou 6,0% (reprovado no limite de 4%)
- com 10 mm²: ΔV ≈ 8,0 V, ou 3,6% (passa neste critério)

Falta somar a queda até o quadro e conferir partida, condução, proteção e curto. Se o motor aceitar 380 V e houver essa tensão, a corrente cai e o cabo pode diminuir.

## Proteção contra choques, surtos e raios

**DR (dispositivo diferencial-residual).** A NBR 5410 pede DR de alta sensibilidade, de até 30 mA, como proteção adicional em pontos de banheiro com chuveiro ou banheira, tomadas externas, tomadas internas que possam alimentar equipamento externo, e cozinhas, lavanderias, garagens e áreas molhadas ou laváveis (5.1.3.2.2; ver as exceções). DR não substitui aterramento nem disjuntor. Dividir em vários DRs evita que uma fuga desligue tudo. Neutros de circuitos diferentes não podem se misturar depois do DR.

O novo texto da NR-10 também trata do DR como proteção coletiva adicional (10.6.4), inclusive em edificações não residenciais. Para instalações existentes nesse último caso há mais um ano de prazo depois da vigência.

**Aterramento (4.2.2.2, 5.1.2.2 e 6.4).** Identifique o esquema:

- **TN-S:** neutro e proteção separados. **TN-C-S:** separados a partir de um ponto. Depois da separação, não podem voltar a se unir.
- **TN-C:** condutor único (PEN). Não permite DR para seccionamento automático nesse trecho.
- **TT:** massas em eletrodo próprio, comum em construções afastadas. Depende de DR, com `RA × IΔn ≤ UL`; RA é a resistência do aterramento, IΔn a sensibilidade do DR e UL a tensão de contato limite (50 V em condição normal, 25 V em ambiente molhado).

Não existe um "10 ohms" universal na NBR 5410. O que conta é a proteção funcionar com o esquema adotado. Fincar uma haste isolada só para um equipamento, sem ligá-la ao sistema, não resolve. Reúna eletrodo, proteção, estruturas e tubulações metálicas no barramento de equipotencialização principal, o BEP (6.4.2).

**DPS (surtos).** Avalie pela NBR 5410 (5.4.2 e 6.3.5) e pela NBR 5419. Linha aérea e região com muitos raios pesam a favor. Exige ligação curta ao aterramento, proteção a montante e coordenação entre quadros. DPS não protege contra raio direto.

**SPDA (para-raios).** A necessidade sai da análise de risco da NBR 5419-2, feita por profissional. No trabalho rural, a NR-31 exige SPDA nas edificações, salvo dispensa prevista em norma técnica com laudo (31.10.6 e 31.10.6.1).

## Quadros, linhas e identificação

- Separe circuitos de iluminação e de tomadas, equilibre as fases e deixe reserva para ampliação (4.2.5 e 6.5.4).
- Quadro acessível, fechado, com barreira contra toque, grau de proteção adequado ao ambiente e circuitos identificados. A NR-31 traz requisitos mínimos (31.10.2).
- Quando a identificação for por cor: neutro azul-claro, proteção verde-amarelo ou verde. Essas cores não servem para fase (6.1.5.3).
- Linha enterrada: cabo próprio para isso, ou em duto, com profundidade maior onde passam veículos, sinalização acima dela e traçado registrado (6.2.11.6).
- Linha aérea: preveja altura para tratores, colheitadeiras e caminhões, e distância de telhados e árvores.
- Emendas só em caixas ou com acessórios próprios, sempre acessíveis quando exigido.

## Particularidades rurais

**Bombas e motores.** Preveja proteção contra curto, sobrecarga, falta de fase e, em bomba, funcionamento a seco. Partida suave ou inversor reduz a queda na partida, mas não corrige cabo subdimensionado em regime. Inversor pode exigir DR de tipo compatível, conforme o fabricante. Motor rebobinado pode não corresponder à placa.

**Animais e ordenha.** Bovinos sentem tensões que uma pessoa não percebe. A NBR 5410 de 2004 não tem seção específica para locais com animais. Use a IEC 60364-7-705 como referência complementar, sem apresentá-la como exigência brasileira, e avalie equipotencialização do piso e das estruturas metálicas.

**Cerca elétrica.** A Lei 13.477/2017 vale em zona urbana e rural: choque pulsado, não letal, conforme norma da ABNT, com placas de aviso nos dois lados que também sirvam a quem não lê. A NR-31 pede sinalização e instalação orientada por profissional ou pelo manual (31.10.7). Nunca ligue a cerca direto na rede. Use eletrificador próprio, com aterramento separado do da instalação, conforme o manual.

**Silos, combustível e biogás.** Podem ser áreas classificadas. Não indique equipamento comum: encaminhe para classificação por especialista (31.10.8).

**Gerador.** Precisa de chave de transferência que impeça ligar gerador e rede juntos. Tomada "macho-macho" pode matar quem trabalha na rede. Confira também neutro e aterramento em cada fonte.

**Energia solar.** Primeiro corrija a instalação e meça o consumo. A geração exige aprovação da distribuidora, e a potência fica limitada à disponibilizada para a unidade (REN 1.000, art. 31). O ponto de entrada deve ter placa de advertência (art. 30, § 3º).

**Automação.** Vem depois da proteção. Mantenha comando manual local, estado seguro quando faltar internet ou energia, extrabaixa tensão nos sensores externos e separação entre cabos de sinal e de força. O relé de um módulo inteligente não deve acionar motor direto: use contator dimensionado. Parada de emergência não pode depender de Wi-Fi ou aplicativo. Rádios devem ser homologados pela Anatel.

## Distribuidora e responsabilidades

- O consumidor responde pela segurança das instalações depois do ponto de conexão (REN 1.000, arts. 26 e 40). No Grupo B rural, esse ponto fica, em regra, no local de consumo (art. 25, II).
- Aumento de carga que exija elevar a potência disponibilizada precisa de consulta prévia (art. 8º, II).
- Até 75 kW de carga instalada, a ligação costuma ser em baixa tensão; acima disso, em média tensão (art. 23). Há exceções.
- Engenheiro eletricista registra ART no CREA. Técnico registra TRT no CRT; para o técnico em eletrotécnica, a Resolução CFT 74/2019 fixa limite de 800 kVA de demanda (art. 5º). Esse tema tem disputa entre conselhos: confirme com o conselho e a distribuidora.
- Com trabalhadores, NR-10 e NR-31 pedem pessoal capacitado e autorizado. "Desenergizado" significa seccionar, impedir a religação, constatar ausência de tensão, aterrar temporariamente, proteger partes vizinhas e sinalizar, e não apenas desligar o disjuntor.

## Verificação final

Antes de usar, a instalação nova, ampliada ou reformada passa por inspeção visual e ensaios (NBR 5410, capítulo 7). Peça ao profissional:

- diagrama unifilar, planta, memorial, quadro de cargas e lista de componentes (6.1.8);
- continuidade dos condutores de proteção e resistência de isolamento;
- medição de aterramento ou do percurso da falta, conforme o esquema;
- teste dos DRs com instrumento, não só pelo botão;
- ensaio funcional, incluindo sentido de giro e partida dos motores;
- ART ou TRT e um plano de manutenção (capítulo 8).

## Formato da resposta

Para dúvida simples, responda direto em poucas linhas, com a norma e a ressalva que importa. Para diagnóstico ou plano, use:

1. **Resumo:** conclusão e nível de urgência.
2. **Dados e premissas:** o que foi informado e o que foi suposto.
3. **Análise:** contas e itens das normas.
4. **Prioridades:** risco imediato; adequação; melhoria.
5. **Materiais ou serviços:** com "a confirmar" onde faltar dado.
6. **Para o profissional validar:** pendências, medições e ART ou TRT.

Não declare que uma instalação "está conforme a NBR 5410" com base em fotos ou descrição. Diga o que foi observado e o que ainda depende de inspeção e ensaio.
