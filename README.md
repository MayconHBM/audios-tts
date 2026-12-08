# audios-tts

Áudios gerados pelo servidor Gemini TTS no Termux. Baterias de calibragem
de voz em português e inglês, mais as vozes jovens dos personagens. Todos
os arquivos são WAV, gerados por TTS, sem edição.

## Bateria em português (voz Algenib)

Calibragem de palavras para 65 segundos, medida em 2026-12-06:

| Arquivo | Tamanho | O que documenta |
|---|---|---|
| `t1-base.wav` | 428.730 bytes | base, cerca de 160 palavras para 65 s |
| `t2-pausas.wav` | 597.690 bytes | pausas com reticências, cerca de 115 palavras para 65 s |
| `t3-direcao.wav` | 760.890 bytes | direção no texto, cerca de 90 palavras para 65 s |
| `t4-tags.wav` | 426.810 bytes | tags de direção, provou que as tags são ignoradas |
| `t5-dialogo.wav` | 392.250 bytes | diálogo, campo estilo usado no diálogo |
| `t6-numeros.wav` | 232.890 bytes | números por extenso, só o ano foi testado |

## Bateria em inglês

Contraparte em inglês da mesma calibragem, 2026-12-07:

| Arquivo | Tamanho | O que documenta |
|---|---|---|
| `en-t1-base.wav` | 401.850 bytes | base em inglês |
| `en-t2-pausas.wav` | 522.810 bytes | pausas em inglês |
| `en-t3-direcao.wav` | 549.690 bytes | direção no texto em inglês |
| `en-t4-iapetus-base.wav` | 373.050 bytes | base em inglês na voz Iapetus, a voz do robô |

## Vozes jovens

Vozes jovens dos três personagens, 2026-12-06:

| Arquivo | Tamanho | Voz |
|---|---|---|
| `jovem-charon.wav` | 305.850 bytes | Charon jovem |
| `jovem-fenrir.wav` | 315.450 bytes | Fenrir jovem |
| `jovem-puck.wav` | 323.130 bytes | Puck jovem |

## Notas

- A bateria T1 a T6 foi rodada só em Algenib. Iapetus (robô) e Fenrir
  (protagonista) não passaram pela mesma bateria; cada voz tem seu ritmo.
- Números: só o ano por extenso foi testado, não horas, datas completas
  nem siglas.
- Lote D-M-3 (2026-12-07, commit d658db1): os 4 WAVs em inglês.
  Lote A-1: os 6 WAVs em português e os 3 jovens.
