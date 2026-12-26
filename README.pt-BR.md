# Organizador de Feiras Maker · ARA 4691

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4691/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4691/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Feiras Maker logo">

**Organizador de feiras maker com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de feiras maker com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo na sua caixa: etiquete caixinhas de peças e cabos uma vez e a montagem para de comer a primeira meia hora de bancada.
- Exposição de feira precisa sobreviver a cem mãos curiosas: botão grande, placa clara, baterias reserva e demo que se reinicia sozinha.
- Progresso é informação, não pressão: uma semana mais lenta é dado para o plano, e a checagem de segurança vem antes da pressa na bancada.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus projetos ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:46910> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (exposições de feira)** = `32.0`
- **Já organizados** = `8.0`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `9.0`

Saídas:

- **Falta organizar**: `24.0`
- **Necessário por semana**: `2.67`
- **Projeção de organizados**: `26.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4691 demo
Maker Fairs Organizer
{"agent": "ara4691", "name": "Maker Fairs Organizer", "inputs": [32.0, 8.0, 2.0, 9.0], "result": [24.0, 2.67, 26.0, 25.0]}
$ ./bin/ara4691 calculate 32.0 8.0 2.0 9.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4691","port":46910}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus dados maker nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: eletrônica só em baixa tensão (bateria e USB), sem contas e sem rastreamento. Nunca mexa na rede elétrica da casa: isso é trabalho de profissional habilitado, e voo de drone segue as regras locais. Exposição de feira precisa sobreviver a cem mãos curiosas: botão grande, placa clara, baterias reserva e demo que se reinicia sozinha.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (46xx · Robótica, Eletrônica & Cultura Maker).
