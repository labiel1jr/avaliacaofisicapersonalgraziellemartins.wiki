# Funcionalidades

## Tela de boas-vindas

Primeira coisa que o usuário vê: logo do studio, mensagem de boas-vindas e um botão para entrar na ferramenta. Serve como "capa" do site antes de mostrar o formulário.

## Aba Aluno

- Nome, sexo, idade, altura, profissional responsável;
- **Objetivos em checkbox**, com 15 opções fixas (múltipla escolha):
  Emagrecer, Perder gordura abdominal, Reduzir o percentual de gordura, Definir o corpo, Ganhar massa muscular, Diminuir medidas, Tonificar os músculos, Melhorar o condicionamento físico, Aumentar a força, Melhorar a resistência, Melhorar a aparência física, Melhorar a autoestima, Ter mais disposição e energia, Melhorar a saúde e qualidade de vida, Manter o peso depois de emagrecer.

## Abas de avaliação (1ª, 2ª, 3ª e 4ª)

Até **6 avaliações por aluna**, cada uma com seu próprio formulário: data + 15 medidas corporais (peso, pescoço, ombros, tórax, busto, braços, antebraço, abdômen, cintura, quadril, coxas, panturrilhas), organizadas por região do corpo. Nenhum campo é obrigatório — o relatório se adapta ao que for preenchido, mesmo que alguma avaliação intermediária fique em branco (ex.: só 1ª e 3ª preenchidas).

**Botão "Puxar dados da próxima avaliação"**, presente em cada uma das 4 abas, copia as medidas (não a data) de uma avaliação vizinha, em um ciclo: 1ª ← 2ª ← 3ª ← 4ª ← 5ª ← 6ª ← 1ª (a 4ª puxa da 1ª, fechando o ciclo). Útil para agilizar o preenchimento quando os valores mudaram pouco de uma avaliação para outra.

## Aba Relatório

Gerado automaticamente e atualizado a cada tecla digitada. Seções:

1. **Situação atual** — cards de IMC, RCQ, % de gordura, massa gorda e massa magra, sempre com base na avaliação mais recente preenchida, cada um com sua classificação;
2. **Comparativo** — tabela com uma coluna por avaliação preenchida (2 a 6) e uma coluna de variação total (da primeira à última avaliação preenchida), com ▲/▼ e cor (verde = melhora, vermelho = piora, azul = neutro);
3. **Histórico** — dois gráficos de linha (peso e percentual de gordura), com um ponto por avaliação preenchida, mostrando a curva de evolução ao longo do tempo;
4. **Interpretação técnica** — texto em linguagem profissional, gerado por regras (não por IA em tempo real), cobrindo cenários como recomposição corporal, perda de massa magra, possível retenção hídrica, inconsistência entre medidas, etc.;
5. **Pontos positivos** e **pontos de atenção** — listas automáticas;
6. **Estimativa de evolução** — ritmo mensal de perda de gordura/peso e projeção de prazo para metas, sempre com o aviso de que é uma estimativa;
7. **Evolução geral** — nota de 0 a 10 e quatro barras de progresso (perda de gordura, massa muscular, risco cardiometabólico, consistência das medidas);
8. **Recomendações** — lista de sugestões práticas, adaptada aos resultados;
9. **Observações importantes** — alertas específicos (ex.: intervalo curto entre avaliações, possível erro de medição);
10. **Rodapé** com o aviso de caráter informativo.

Com **apenas 1 avaliação preenchida**, o relatório mostra só a Situação Atual e pede para completar mais uma avaliação antes de gerar o comparativo, os gráficos e a interpretação.

Veja as fórmulas exatas em [Cálculos e Metodologia](Calculos-e-Metodologia).

## Aba Corpo em 3D

Modelo proporcional feito com primitivas 3D (cilindros, esferas), sem depender de nenhum modelo externo — um botão por avaliação (1ª a 6ª) mais um modo "Comparar" que mostra lado a lado todas as avaliações preenchidas (de 1 a 6 figuras), em um gradiente de cor prata → roxo da mais antiga à mais recente. Veja detalhes em [Modelo 3D](Modelo-3D).

## Aba Dados (JSON)

Mostra todos os dados preenchidos em formato JSON, editável diretamente ali. Útil para quem quiser conferir ou ajustar algo rapidamente sem navegar pelas abas.

## Exportação e persistência

- PDF (multi-página, formato A4), incluindo os gráficos de histórico;
- JPG de alta resolução;
- Salvar/carregar em `.txt`;
- Autossalvamento no navegador (localStorage) — ver [Dados e Privacidade](Dados-e-Privacidade).

## Identidade visual

Paleta preta/prata/roxo, com a logo do studio embutida no arquivo e tipografia elegante (Cormorant Garamond) nos títulos de destaque.
