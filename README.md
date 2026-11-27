<p align="center"><img src="assets/banner.svg" alt="Human Web Design" width="100%"></p>

<p align="center"><img alt="Version" src="https://img.shields.io/badge/version-1.1-182722"><img alt="Agent Skills" src="https://img.shields.io/badge/format-Agent%20Skills-182722"><img alt="Idioma" src="https://img.shields.io/badge/idioma-PT--BR-e8a26f"></p>

# Human Web Design

Uma skill para agentes de IA que criam e aprimoram interfaces digitais com identidade visual, facilidade de uso e consistência. Menos aparência de template, mais atenção ao produto e às pessoas que o utilizam.

[Instalação](#instalação) · [Como usar](#como-usar) · [Arquitetura](#arquitetura) · [Referências](#referências)

## O que faz

| Área | Aplicação |
| --- | --- |
| Direção de arte | Tipografia, composição, cores e design tokens centralizados |
| UI/UX | Fluxos intuitivos, hierarquia e redução de atrito |
| Mobile | Interface com sensação de aplicativo, responsividade e PWA |
| Psicologia | Vieses cognitivos éticos e cores contextualizadas |
| Escrita | Microcopy natural, específica e sem clichês |
| Auditoria | Correção de desalinhamentos, overflow, contraste e estados |
| Engenharia | Preservação de funcionalidades, acessibilidade e desempenho |

## Instalação

### Claude (web e desktop)

Baixe o arquivo `human-web-design.zip` disponibilizado pelo mantenedor ou compacte a pasta do repositório com o nome `human-web-design`. O ZIP deve conter `human-web-design/SKILL.md` e a pasta `references/` dentro dela.

Ative execução de código e criação de arquivos nas configurações. Em **Personalizar → Habilidades → + → Criar habilidade → Fazer upload**, selecione o ZIP e ative a skill.

### Claude Code e Codex

Copie a pasta inteira, incluindo `SKILL.md` e `references/`, para um dos diretórios abaixo. Use a pasta do projeto ou a pasta pessoal, conforme desejado.

| Agente | Projeto | Pessoal |
| --- | --- | --- |
| Claude Code | `.claude/skills/human-web-design/` | `~/.claude/skills/human-web-design/` |
| Codex | `.agents/skills/human-web-design/` | `~/.agents/skills/human-web-design/` |

No Windows, `~` representa sua pasta de usuário. Em outros agentes, consulte o diretório de skills suportado. Sem suporte nativo, forneça o conteúdo de `SKILL.md` e acesso às referências.

## Como usar

```text
Use a skill human-web-design para redesenhar todas as interfaces do projeto,
priorizando mobile com aparência de aplicativo, sem alterar funcionalidades.
```

```text
Use human-web-design para auditar e corrigir a interface do checkout.
```

No Claude Code, também é possível invocar `/human-web-design`. O agente precisa ter acesso ao código ou aos recursos necessários para executar alterações e testes.

## Arquitetura

```text
human-web-design/
├── SKILL.md
├── README.md
├── assets/           # Identidade visual do repositório
└── references/
    ├── visual.md
    ├── copy.md
    ├── behavior.md
    ├── engineering.md
    ├── audit.md
    └── segments.md
```

O núcleo define as regras permanentes. Os seis módulos são consultados sob demanda, de acordo com a tarefa. A skill evita releituras, narração desnecessária e mudanças fora do escopo. Não requer scripts ou dependências adicionais. A economia de tokens varia conforme o agente e a tarefa.

## Referências

- [Agent Skills](https://agentskills.io/)
- [Anthropic — criação de skills](https://support.claude.com/pt/articles/12512198-como-criar-habilidades-personalizadas)
- [Wikipedia — Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing): referência estilística, não detector de autoria.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Nielsen Norman Group — heurísticas](https://www.nngroup.com/articles/ten-usability-heuristics/)

## Estado do projeto

Versão 1.1: identidade visual, documentação e ajuste dos metadados. A estrutura foi verificada localmente; a instalação e a execução nos agentes ainda precisam de teste real. A licença de redistribuição deve ser definida pelo mantenedor antes da publicação.

---

<p align="center"><img src="assets/avatar.svg" width="48" alt="Símbolo Human Web Design"><br><strong>Human Web Design</strong><br>Design centrado em pessoas.</p>
