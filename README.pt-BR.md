# LGPD Brazil Compliance Skill

[English](README.md) | **Português**

Uma [skill para agentes de IA](https://agentskills.io) que revisa código, fluxos de produto e documentos de privacidade com base na LGPD (Lei nº 13.709/2018) e nas normas da ANPD.

Cada achado vem com a evidência, a gravidade, uma sugestão de correção e a fonte oficial brasileira em que se baseia.

> Esta é uma revisão estruturada, não um parecer jurídico. Ela não certifica conformidade nem substitui um advogado.

## Instalação

Com a [CLI `skills`](https://github.com/vercel-labs/skills), compatível com Claude Code, Cursor, Codex e outros agentes:

```bash
npx skills add lucassena/lgpd-brazil-compliance-skill
```

O comando instala a skill no projeto atual. Use `-g` para deixá-la disponível em todos os seus projetos.

<details>
<summary>Instalação manual (Claude Code)</summary>

```bash
git clone https://github.com/lucassena/lgpd-brazil-compliance-skill.git
mkdir -p ~/.claude/skills
cp -r lgpd-brazil-compliance-skill/skills/lgpd-brazil-compliance ~/.claude/skills/
```

Em outros agentes, copie a pasta `skills/lgpd-brazil-compliance` para o diretório de onde o seu agente carrega skills.

</details>

## Como usar

Peça uma revisão ao seu agente e aponte o que ele deve verificar:

```text
Revise este código com base na LGPD.
```

```text
Verifique se o nosso banner de cookies segue as orientações da ANPD. O código está em src/components/CookieBanner.
```

```text
Revise o aviso de privacidade em docs/privacidade.md com base na LGPD.
```

No Claude Code, você também pode chamá-la diretamente com `/lgpd-brazil-compliance`.

Quanto mais contexto você der, mais precisa será a revisão: quem são os usuários, quais dados você coleta e quais fornecedores usa. Quando algo não pode ser verificado, a skill marca o item como `unclear` (inconclusivo) e lista as evidências que faltam.

## O que ela revisa

Primeiro, a skill verifica se a LGPD se aplica e se você atua como controlador ou operador. Depois, passa por 15 áreas:

| Área | O que cobre |
| --- | --- |
| Transparência | Conteúdo e acessibilidade do aviso de privacidade |
| Bases legais | Finalidade, consentimento, legítimo interesse |
| Dados sensíveis | Saúde, biometria, religião e outros dados do art. 11 |
| Cookies e rastreadores | Design do banner, rejeição fácil, cookies não essenciais desativados por padrão |
| Direitos do titular | Canais de solicitação e prazos de resposta |
| Ciclo de vida da conta | Exclusão, exportação de dados, retirada do consentimento |
| Retenção | Prazos de retenção e descarte |
| Segurança | Medidas técnicas e administrativas |
| Incidentes | Plano de resposta, comunicação à ANPD e aos titulares |
| Governança | Encarregado, contratos com operadores, regras para agentes de pequeno porte |
| Registro das operações | Mapeamento de dados exigido pelo art. 37 |
| Relatório de impacto | Se é o caso de considerar um RIPD |
| Crianças e adolescentes | Melhor interesse e salvaguardas |
| Transferência internacional | Mecanismos de transferência e transparência |
| Decisões automatizadas | Perfilamento, pontuação e direito à revisão |

## O que você recebe

Um relatório com resumo executivo, análise de aplicabilidade, achados por área, riscos priorizados, checklist de correções, perguntas em aberto e as fontes oficiais citadas.

Exemplo de achado (ilustrativo e resumido; os nomes dos campos e os status são em inglês):

```yaml
area: Account lifecycle and user controls
status: partially compliant
severity: medium
confidence: high
classification: legal requirement
evidence observed: |
  O usuário pode pedir a exclusão por e-mail. O aviso de privacidade menciona
  a exclusão, mas não diz o que é mantido nem por quanto tempo.
recommended remediation: |
  Adicionar uma opção de exclusão no próprio produto e informar o que é
  mantido, por quê e por quanto tempo.
official source reference: |
  LGPD (Lei nº 13.709/2018), art. 18, incisos IV e VI; art. 16.
```

## Fontes

A skill se baseia na LGPD, nas resoluções e nos guias da ANPD, listados em [official_sources.md](skills/lgpd-brazil-compliance/references/official_sources.md). O GDPR nunca é tratado como obrigatório no Brasil.

As regras mudam com o tempo. A versão 1.1.0 foi revisada em dezembro de 2026; veja no [changelog](CHANGELOG.md) o que mudou.

## Sugestões e críticas

Encontrou uma regra desatualizada, uma conclusão errada ou algo que faltou verificar? [Abra uma issue](https://github.com/lucassena/lgpd-brazil-compliance-skill/issues), de preferência com o link da fonte oficial.

## Licença

[CC-BY-4.0](LICENSE)
