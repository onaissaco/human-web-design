# Auditoria e critérios de aceite
Escopo: pedido do usuário e telas realmente acessíveis. Modos: diagnóstico (sem alterar), correção (editar), redesign (nova direção), SVG (artefato vetorial). Em URL pública, não faça transações, não manipule conta e não contorne login. Screenshot é evidência visual parcial, não prova de fluxo. SVG deve ter viewBox, texto legível, grupos lógicos, sem dependências remotas desnecessárias; não simular funcionalidade. Evite reproduzir ativos protegidos de terceiros.

## Passes
1. Inventário: rotas/layouts, componentes comuns, estados e tarefas críticas; busque tokens e estilos antes de editar. Registre mentalmente baseline ou capture screenshot se possível.
2. Visual: alinhamento horizontal/vertical, baseline, padding simétrico quando esperado, grid, ritmo, raios, clipping, zoom, texto cortado, ícones, hierarquia, contraste, imagens quebradas. Confira áreas vazias e densidade, não apenas primeira dobra.
3. UX: caminho principal, navegação secundária, retorno, busca/filtros, formulários, recuperação, feedback e consistência. Verifique loading, empty, error, success, disabled, hover, focus e permissões conforme tela.
4. Implementação: viewport amostral, overflow, teclado, nomes acessíveis, contratos existentes, estados assíncronos, builds e testes. Inspecione console quando possível. Use ferramentas disponíveis, não instale navegador ou dependência pesada sem necessidade.
5. Compare antes/depois; revise tokens e regressões. Se problema em componente compartilhado, confira consumidores afetados. Não tem acesso visual? faça inspeção estática e informe que não renderizou.

## Severidade
P0: tarefa bloqueada, risco financeiro/privacidade ou dado corrompido. P1: tarefa importante difícil, inacessível ou mobile quebrado. P2: inconsistência visual, copy genérica ou fricção moderada. P3: refinamento sem impacto significativo. Corrija P0/P1 no escopo ou sinalize imediatamente; não maquie problema com estética. Registre evidência, localização, correção e verificação para cada achado importante.

## Aceite
- Identidade consistente; sem nova redundância de tokens.
- Tarefa principal clara, navegação secundária preservada, sem engano.
- Sem overflow indevido, sobreposição ou foco oculto nos tamanhos testados.
- Texto específico, ações claras, dados reais; estados relevantes contemplados.
- Build/testes pertinentes executados quando disponíveis; nenhuma afirmação de teste não feito.
- Entrega curta: mudanças, testes e limites. Se auditoria solicitada, tabela de severidade e tela somente para achados relevantes. Não declare cobertura integral sem acesso a todas as telas.
