# Funcionalidades

## Tela de boas-vindas

Primeira coisa que o usuário vê: logo do studio, mensagem de boas-vindas e um botão para entrar na ferramenta. Serve como "capa" do site antes de mostrar o formulário.

## Aba Aluno

- Nome, sexo, idade, altura, profissional responsável;
- **Objetivos em checkbox**, com 15 opções fixas (múltipla escolha):
  Emagrecer, Perder gordura abdominal, Reduzir o percentual de gordura, Definir o corpo, Ganhar massa muscular, Diminuir medidas, Tonificar os músculos, Melhorar o condicionamento físico, Aumentar a força, Melhorar a resistência, Melhorar a aparência física, Melhorar a autoestima, Ter mais disposição e energia, Melhorar a saúde e qualidade de vida, Manter o peso depois de emagrecer.

## Abas 1ª Avaliação / Reavaliação

Formulário com data + 15 medidas corporais (peso, pescoço, ombros, tórax, busto, braços, antebraço, abdômen, cintura, quadril, coxas, panturrilhas), organizadas por região do corpo. Nenhum campo é obrigatório — o relatório se adapta ao que for preenchido.

## Aba Relatório

Gerado automaticamente e atualizado a cada tecla digitada. Seções:

1. **Situação atual** — cards de IMC, RCQ, % de gordura, massa gorda e massa magra, cada um com sua classificação;
2. **Comparativo** — tabela com todas as medidas e indicadores calculados, mostrando a variação entre as duas avaliações com ▲/▼ e cor (verde = melhora, vermelho = piora, azul = neutro);
3. **Interpretação técnica** — texto em linguagem profissional, gerado por regras (não por IA em tempo real), cobrindo cenários como recomposição corporal, perda de massa magra, possível retenção hídrica, inconsistência entre medidas, etc.;
4. **Pontos positivos** e **pontos de atenção** — listas automáticas;
5. **Estimativa de evolução** — ritmo mensal de perda de gordura/peso e projeção de prazo para metas, sempre com o aviso de que é uma estimativa;
6. **Evolução geral** — nota de 0 a 10 e quatro barras de progresso (perda de gordura, massa muscular, risco cardiometabólico, consistência das medidas);
7. **Recomendações** — lista de sugestões práticas, adaptada aos resultados;
8. **Observações importantes** — alertas específicos (ex.: intervalo curto entre avaliações, possível erro de medição);
9. **Rodapé** com o aviso de caráter informativo.

Veja as fórmulas exatas em [Cálculos e Metodologia](Calculos-e-Metodologia).

## Aba Corpo em 3D

Modelo proporcional feito com primitivas 3D (cilindros, esferas), sem depender de nenhum modelo externo. Veja detalhes em [Modelo 3D](Modelo-3D).

## Aba Dados (JSON)

Mostra todos os dados preenchidos em formato JSON, editável diretamente ali. Útil para quem quiser conferir ou ajustar algo rapidamente sem navegar pelas abas.

## Exportação e persistência

- PDF (multi-página, formato A4);
- JPG de alta resolução;
- Salvar/carregar em `.txt`;
- Autossalvamento no navegador (localStorage) — ver [Dados e Privacidade](Dados-e-Privacidade).

## Identidade visual

Paleta preta/prata/roxo, com a logo do studio embutida no arquivo e tipografia elegante (Cormorant Garamond) nos títulos de destaque.
