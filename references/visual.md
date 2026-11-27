# Direção de arte e sistema visual

Comece pela função: produto operacional precisa densidade e previsibilidade; editorial precisa ritmo e imagens; comércio precisa descoberta, confiança e preço. Identifique uma assinatura visual específica (tipografia, fotografia, composição ou materialidade), não uma coleção de efeitos. Use um ponto focal por região; varie escala e espaço segundo importância. Alinhe bordas, eixos, baselines e ícones; corrija alinhamento óptico além do geométrico. Espaço maior separa grupos, menor conecta itens. Não centralize tudo. Não transforme cada parágrafo em card: use lista, tabela, divisor ou espaço quando bastar.

## Diagnóstico de aparência genérica
| Sintoma | Correção contextual |
|---|---|
| Hero com slogan abstrato e gradiente | Proposta concreta, produto real, composição ligada à marca |
| Cards iguais em toda tela | Hierarquia pela tarefa, densidade diferenciada, agrupamentos simples |
| Eyebrows decorativos em cada bloco | Retirar; manter apenas categoria ou contexto útil |
| Bordas arredondadas em absolutamente tudo | Raio coerente por escala e componente |
| Ícones de estilos variados | Família consistente, tamanho óptico, rótulos quando ambíguos |
| Fotos genéricas | Ativos relevantes, recorte e proporção deliberados, direitos verificados |
| Fontes iguais por hábito | Escolha por leitura, personalidade, cobertura linguística e licença |
| Excesso de gradientes, blur, glow | Superfícies sólidas e contraste; efeitos só onde há propósito |
| Simetria rígida e repetição | Ritmo visual coerente com conteúdo, sem assimetria gratuita |

## Tipografia
Explore serifas editoriais para moda ou conteúdo quando apropriado; humanistas para proximidade; grotescas para clareza; monospace apenas em dados/código quando útil. Não trate Inter ou system fonts como proibidas: desempenho, marca e legibilidade prevalecem. Corpo geralmente 16px em mobile; linha ~1,4–1,65; títulos com linha mais curta, sem cortar acentos. Use clamp com limites em rem e teste zoom. Preços com números tabulares quando comparados; botões com peso legível; não dependa de maiúsculas. Controle comprimento de linha de leitura (~45–80 caracteres, contextual). Evite carregar quatro fontes só porque há quatro papéis.

## Tokens
Adapte este esquema à stack, sem introduzir arquivo duplicado. Primitivos guardam valores; semânticos apontam para papéis; componentes consomem semânticos. Exemplo ilustrativo, não paleta obrigatória:
```json
{"primitive":{"space":{"1":"4px","2":"8px","3":"12px","4":"16px","6":"24px","8":"32px"},"radius":{"small":"6px","medium":"12px"}},"semantic":{"color":{"canvas":"{palette.neutral.0}","surface":"{palette.neutral.50}","text":"{palette.neutral.900}","muted":"{palette.neutral.600}","action":"{palette.brand.600}","onAction":"{palette.neutral.0}","focus":"{palette.brand.700}","danger":"{palette.red.700}"},"font":{"heading":"{type.display}","body":"{type.reading}","price":"{type.numeric}","button":"{type.reading}"},"space":{"control":"{primitive.space.3}","section":"{primitive.space.8}"}}}
```
Referências de exemplo devem ser resolvidas pela ferramenta real e ter todos os primitivos definidos. Inclua temas claro/escuro quando requeridos, hover/focus/active/disabled, sucesso/erro/aviso, overlay, z-index, motion e breakpoints quando necessários. CSS custom properties, Tailwind theme ou tokens JSON são alternativas; preserve a fonte canônica. Verifique todos os estados e contraste, não apenas cores isoladas.
