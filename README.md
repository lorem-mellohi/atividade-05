# Atividade 5 — Potenciômetro → Arduino → dashboard virtual

**Componente:** CVMI – Comissionamento Virtual · **Turma:** STMI_6
**Nome:** ____________________ · **Nº:** ____

Movimentar um potenciômetro físico e verificar, em tempo real, a mesma posição no dashboard virtual. A atividade
valida a cadeia **sensor → conversão A/D → comunicação serial → visualização**.

O Arduino envia `POT:valor` (0 a 1023) pela USB; o navegador converte para **porcentagem** e **tensão**.

## Estrutura

```
Arduino_Aula_08/Arduino_Aula_08.ino   firmware: lê A0 (média de 8 amostras) e envia "POT:<0..1023>" a cada 50 ms
01_Pratica_Guiada/                    dashboard com barra de nível, % e tensão
02_Desafio_Aluno/                     desafio: classificação BAIXA/MÉDIA/ALTA + alarme em 80% (blocos colados)
evidencias/                           capturas de tela
```

## Montagem

| Terminal do potenciômetro (10 kΩ linear) | Conexão | Função |
|:--|:--|:--|
| Externo 1 | 5 V | Referência superior |
| Central | A0 | Sinal analógico |
| Externo 2 | GND | Referência inferior |

Se o valor diminuir ao girar no sentido desejado, troque **somente** os dois terminais externos.

## Como executar

1. Grave `Arduino_Aula_08.ino` (9600 baud). No Monitor Serial deve aparecer `PRONTO` e linhas `POT: valor`; **feche o Monitor Serial**.
2. Em `01_Pratica_Guiada` ou `02_Desafio_Aluno`: `npm install` e `npm run dev`.
3. No Chrome ou Edge, clique em **CONECTAR ARDUINO**, escolha a porta e gire o potenciômetro.

Conversões usadas pelo painel: `% = A/D ÷ 1023 × 100` e `V = A/D ÷ 1023 × 5`.

> ## ⚠️ Sobre as evidências desta pasta
> Preparado **sem Arduino nem potenciômetro**. As capturas vêm do código **real** das duas pastas rodando em um
> Chromium sem interface, ligado a uma **porta serial emulada** que reproduz o firmware (`POT:<média de 8
> leituras>` a cada 50 ms, com ruído de ±1 LSB no meio da escala, e reinício da placa ao abrir a porta). A
> posição do "potenciômetro" foi definida pelo script de teste. Cada imagem traz a tarja **"EVIDÊNCIA
> SIMULADA"**. Os valores são os que o dashboard exibiu, mas **não provam a montagem física**. Para entregar
> com hardware, repita o roteiro e substitua os prints.

## Comissionamento e registro (prática guiada)

| Posição | Leitura A/D | Porcentagem | Tensão | Aceite |
|:--|--:|--:|--:|:-:|
| Mínima | 0 | 0,0 % | 0,00 V | ☑ (simulado) |
| Central | 512 | 50,0 % | 2,50 V | ☑ (simulado) |
| Máxima | 1023 | 100,0 % | 5,00 V | ☑ (simulado) |

Em todas as posições o valor exibido coincidiu com `A/D ÷ 1023` e a largura da barra acompanhou a porcentagem
(0%, 50,05% e 100%). Capturas: [`01_guiada_minima.png`](evidencias/01_guiada_minima.png),
[`02_guiada_central.png`](evidencias/02_guiada_central.png), [`03_guiada_maxima.png`](evidencias/03_guiada_maxima.png).

![Mínima](evidencias/01_guiada_minima.png)
![Central](evidencias/02_guiada_central.png)
![Máxima](evidencias/03_guiada_maxima.png)

## Desafio — classificação em faixas e alarme em 80%

Os dois blocos do roteiro foram colados, **sem alterações**, nos pontos `DESAFIO 1` e `DESAFIO 2` de
`02_Desafio_Aluno/src/main.js`:

```js
// DESAFIO 1
const nome = pct < 33.33 ? "BAIXA" : pct < 66.67 ? "MÉDIA" : "ALTA";
faixa.textContent = `Faixa: ${nome}`;
// DESAFIO 2
const emAlarme = pct >= 80;
faixa.className = emAlarme ? "alarme" : "";
if (emAlarme) faixa.textContent += " • ALARME";
```

A ordem importa: o bloco 2 usa `+=` e depende de o bloco 1 já ter escrito o texto da faixa.

| Posição simulada | Porcentagem exibida | Faixa exibida | Alarme (vermelho) | Captura |
|--:|--:|:--|:-:|:--|
| A/D 102 | 10,0 % | BAIXA | não | [`04_desafio_faixa_baixa.png`](evidencias/04_desafio_faixa_baixa.png) |
| A/D 512 | 50,0 % | MÉDIA | não | [`05_desafio_faixa_media.png`](evidencias/05_desafio_faixa_media.png) |
| A/D 716 | 70,0 % | ALTA | não | [`06_desafio_faixa_alta.png`](evidencias/06_desafio_faixa_alta.png) |
| A/D 921 | 89,9 % | ALTA • ALARME | **sim** | [`07_desafio_alarme_80.png`](evidencias/07_desafio_alarme_80.png) |

![Alarme](evidencias/07_desafio_alarme_80.png)

### Valores de fronteira (sem ruído de ADC)

| A/D | % exibida | Faixa | Resultado esperado |
|--:|--:|:--|:--|
| 340 | 33,2 % | BAIXA | BAIXA ✅ |
| 341 | 33,3 % | MÉDIA | MÉDIA ✅ (341/1023 = 33,333 % ≥ 33,33) |
| 682 | 66,7 % | MÉDIA | MÉDIA ✅ |
| 683 | 66,8 % | ALTA | ALTA ✅ |
| 818 | 80,0 % | ALTA | sem alarme ✅ (79,96 %) |
| 819 | 80,1 % | ALTA • ALARME | alarme ✅ (80,06 %) |

O alarme dispara a partir do A/D **819**. Observe que o texto mostra uma casa decimal: 818 aparece como
"80,0 %", mas ainda **não** alarma, porque a comparação usa o valor sem arredondar (79,96 %).

Também testado: o botão alterna para **DESCONECTAR** e libera a porta ("Porta serial liberada"), voltando a
**CONECTAR ARDUINO** ([`08_desafio_porta_liberada.png`](evidencias/08_desafio_porta_liberada.png)).

## Conclusão do aluno

Pela USB atravessam **linhas de texto** no formato `POT:valor`, enviadas a cada 50 ms, em que `valor` é a
leitura do conversor A/D de 10 bits (0 a 1023, média de 8 amostras) da posição do potenciômetro; o `PRONTO`
inicial avisa que a placa está ativa. O protocolo `POT:valor` facilita a integração porque é legível por
pessoas, auto-descritivo e fácil de validar (prefixo conhecido e número inteiro dentro da faixa), então o
navegador ignora qualquer linha que não seja de potenciômetro e converte o número em porcentagem
(`÷ 1023 × 100`) e tensão (`÷ 1023 × 5`). Outras grandezas podem usar outros prefixos sem mudar a ligação.

## Observação sobre o kit

O objetivo do roteiro cita reproduzir a posição "em um potenciômetro tridimensional", mas a prática guiada
fornecida mostra **barra de nível, porcentagem e tensão**, sem modelo 3D (o `package.json` inclui o
Babylon.js, porém o `main.js` não o usa). Entreguei o kit como foi fornecido.
