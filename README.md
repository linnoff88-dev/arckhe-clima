[![arckhe-clima — ARCKHÉ AI](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-clima/guia/index.html)

# clima

Skill de **Claude Code** que consulta clima atual e previsão do tempo de qualquer cidade do mundo — sem API key.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-clima/guia/**

A graça não é despejar a tabela do tempo: é responder a pergunta que a pessoa fez de verdade. Quem pergunta *"levo guarda-chuva?"* quer ouvir **leva** ou **não precisa**, com o motivo em seguida — não sete linhas de dados horários.

## O que tem aqui

```
SKILL.md            a skill (frontmatter + instruções de resposta)
scripts/clima.mjs   o script que fala com a Open-Meteo
evals/evals.json    casos de teste
```

## Instalação

```bash
git clone https://github.com/linnoff88-dev/arckhe-clima
cp -r clima ~/.claude/skills/clima
```

Depois é só perguntar em linguagem natural: *"vai chover amanhã?"*, *"posso gravar externa de manhã?"*, *"temperatura das capitais agora"*.

## O script, direto

```bash
node ~/.claude/skills/arckhe-clima/scripts/clima.mjs "Porto Alegre"
node ~/.claude/skills/arckhe-clima/scripts/clima.mjs "Florianópolis" --dias 7
node ~/.claude/skills/arckhe-clima/scripts/clima.mjs "São Paulo" --horas
node ~/.claude/skills/arckhe-clima/scripts/clima.mjs --lote capitais
node ~/.claude/skills/arckhe-clima/scripts/clima.mjs --lote "Recife,Natal,Salvador"
```

| Opção | O que faz |
|---|---|
| *(nada)* | agora + próximos 3 dias |
| `--dias N` | previsão de N dias (1 a 16) |
| `--horas` | hora a hora (06h–22h, de 2 em 2) |
| `--dia AAAA-MM-DD` | foca num dia específico |
| `--lote capitais` | as 27 capitais do Brasil, ordenadas por temperatura |
| `--lote "A,B,C"` | compara as cidades listadas |
| `--json` | dados crus |

## Fonte

[Open-Meteo](https://open-meteo.com) — pública, sem chave, cobertura mundial, previsão de até 16 dias. Não cobre clima histórico de anos passados nem alertas oficiais de defesa civil.

Requer Node 18+ (usa `fetch` nativo). Sem dependências.
