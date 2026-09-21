# Solução de Problemas

## O modelo 3D não aparece

Possíveis causas, em ordem de probabilidade:
1. **Sem conexão com a internet no momento do carregamento** — o modelo 3D depende de uma biblioteca (three.js) carregada via CDN. Se a internet cair bem nesse instante, a aba mostra um aviso explicando isso. Recarregue a página com internet estável.
2. **Navegador sem WebGL habilitado** — raro, mas pode acontecer em navegadores muito antigos ou com configurações específicas de segurança. A aba mostra uma mensagem explicando quando isso acontece.
3. **Nenhuma medida preenchida ainda** — sem dados de peso/altura/medidas, não há o que desenhar. Preencha ao menos peso e altura.

Nos três casos, o restante do site (formulário, relatório, exportação) continua funcionando normalmente — o problema fica isolado só na aba 3D.

## O botão "Gerar PDF" não faz nada / trava

- Verifique se há pelo menos uma medida preenchida (o botão exige dados mínimos para exportar).
- Verifique a conexão com a internet — as bibliotecas de geração de PDF (`html2canvas`, `jsPDF`) também são carregadas via CDN.
- Se mesmo assim não funcionar, o site tenta usar a impressão nativa do navegador (Ctrl+P) como alternativa — use a opção "Salvar como PDF" na janela de impressão.

## O download não inicia / nada acontece ao clicar em "Salvar"

- No navegador padrão (fora do ambiente do Claude), o download deveria iniciar imediatamente, sem pedir confirmação. Verifique se o navegador não bloqueou um pop-up ou download automático (ícone de bloqueio na barra de endereço).
- Alguns navegadores no celular salvam o arquivo direto na pasta de Downloads, sem aviso visual — confira essa pasta.

## Os dados salvos ontem sumiram

- O autossalvamento (localStorage) é por navegador e por dispositivo. Se você limpou o cache/histórico do navegador, ou está usando outro navegador/computador, os dados automáticos não estarão lá.
- Sempre que possível, use o botão "Salvar dados (.txt)" para ter uma cópia permanente, fora do navegador.

## O arquivo `.txt` não carrega ("Arquivo inválido")

- Confirme que o arquivo foi realmente gerado por este site (pelo botão "Salvar dados") e não foi editado de forma que quebrou a estrutura do JSON dentro dele.
- Se você editou manualmente o `.txt`, cuidado com vírgulas, aspas e chaves — um JSON malformado impede o carregamento. Nesse caso, use a aba "Dados (JSON)" para colar e corrigir o conteúdo diretamente.

## O relatório mostra "—" em algum indicador

Significa que faltam os dados necessários para aquele cálculo específico (por exemplo, % de gordura precisa de pescoço, cintura, altura e sexo — em mulheres, também quadril). Não é um erro: o site prefere mostrar que falta informação a inventar um número.

## As cores/fontes não aparecem como esperado

Se a página estiver sendo aberta sem internet, as fontes do Google (Archivo, Inter, Cormorant Garamond) não carregam, e o navegador usa uma fonte substituta parecida. O site continua funcional, só a aparência muda levemente.

## Ainda com problemas?

Veja [Estrutura do Código](Estrutura-do-Codigo) para localizar a parte relevante do `index.html`, ou abra uma issue no repositório descrevendo o que aconteceu (navegador usado, o que foi clicado, o que era esperado).
