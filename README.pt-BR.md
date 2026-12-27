# Organizador de Jogos de Fazenda Digital · ARA 5191

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5191/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5191/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Jogos de Fazenda Digital logo">

**Organizador de jogos de fazenda digital com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de jogos de fazenda digital com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo na sua pasta: nomeie saves, prints e referências uma vez e a preparação para de comer a primeira meia hora de jogo.
- Fazenda digital é aritmética gentil: sementes antes dos irrigadores, estações planejadas no papel e um festival da colheita que vale desacelerar.
- Progresso é informação, não pressão: uma semana de jogo mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus saves, notas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:51910> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (estações da fazenda digital)** = `32.0`
- **Já organizados** = `8.0`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `9.0`

Saídas:

- **Falta organizar**: `24.0`
- **Necessário por semana**: `2.67`
- **Projeção de organizados**: `26.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5191 demo
Digital Farming Games Organizer
{"agent": "ara5191", "name": "Digital Farming Games Organizer", "inputs": [32.0, 8.0, 2.0, 9.0], "result": [24.0, 2.67, 26.0, 25.0]}
$ ./bin/ara5191 calculate 32.0 8.0 2.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5191","port":51910}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Sem apostas e sem dinheiro real: registros, rankings e recordes pessoais são só notas de jogo. Conteúdo de jogos protegidos só como referência breve; jogue e compartilhe só o que é seu ou licenciado para você. Fazenda digital é aritmética gentil: sementes antes dos irrigadores, estações planejadas no papel e um festival da colheita que vale desacelerar.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (51xx · Videogames, Mundos Digitais & Play).
