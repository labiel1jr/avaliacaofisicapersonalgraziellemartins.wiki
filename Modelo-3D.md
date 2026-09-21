# Modelo 3D

A aba "Corpo em 3D" mostra uma figura proporcional construída com formas geométricas simples (cilindros, esferas e uma superfície de revolução para o tronco) — não é um modelo 3D importado, é montado em tempo real a partir das medidas.

## Como as proporções são calculadas

Para cada circunferência informada (pescoço, ombros, tórax, cintura, abdômen, quadril, braços, coxas, panturrilhas), o raio do segmento correspondente é calculado por:

```
raio = circunferência ÷ (2π)
```

A altura de cada segmento do corpo é proporcional à altura da aluna informada na aba "Aluno". Quando uma medida específica não foi preenchida, o site estima um valor plausível a partir do peso e da altura, **apenas para não deixar a figura incompleta** — essa estimativa nunca entra nos cálculos do relatório (IMC, RCQ, % de gordura etc.), que usam somente o que foi digitado.

## Cabelo

Quando o campo **Sexo** está marcado como **Feminino**, a figura recebe cabelo estilizado (uma "touca" cobrindo topo e nuca, mais duas mechas laterais). Para sexo **Masculino** ou não informado, a figura fica sem cabelo.

## Controles

| Ação | Como fazer |
|---|---|
| Girar | Clique e arraste (ou toque e arraste no celular) |
| Aproximar/afastar | Rolagem do mouse (scroll) |
| Alternar avaliação | Botões "1ª avaliação" / "Reavaliação" / "Comparar" |
| Girar automaticamente | Botão "Girar" (liga/desliga) |
| Recentralizar | Botão "Centralizar" |

No modo "Comparar", as duas figuras aparecem lado a lado: cinza-prata para a 1ª avaliação e roxo para a reavaliação.

## Requisitos técnicos

O modelo 3D usa **WebGL**, um recurso padrão de praticamente todos os navegadores modernos (Chrome, Firefox, Edge, Safari). Se o navegador ou o dispositivo não tiver WebGL habilitado, o site mostra um aviso explicando isso na própria aba — as demais funcionalidades do site continuam funcionando normalmente.

A biblioteca usada é o [three.js](https://threejs.org/) (versão r128), carregada via CDN. Se não houver conexão com a internet no momento do carregamento da página, o modelo 3D não aparece (mas o restante do site funciona, já que só essa biblioteca depende de rede).

Veja soluções para problemas comuns em [Solução de Problemas](Solucao-de-Problemas).
