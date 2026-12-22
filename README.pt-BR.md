# Auditoria da Voz da Cena · ARA 3815

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Auditoria da Voz da Cena logo">

**Avaliador de acessibilidade em audiodescrição com checklist local e relatório exportável.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Avaliador de acessibilidade em audiodescrição com checklist local e relatório exportável. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Checklist é ponto de partida, não auditoria profissional de acessibilidade: teste com pessoas reais e tecnologia assistiva.
- Corrija barreiras críticas primeiro: um bloqueio pode excluir alguém por completo.
- Registre o passo exato onde a barreira aparece para a correção poder ser conferida.
- A taxa de aprovação só melhora quando os mesmos itens são reconferidos depois da correção.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:38150> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Itens do checklist conferidos** = `26.0`
- **Itens aprovados** = `17.0`
- **Barreiras críticas encontradas** = `6.0`
- **Minutos para corrigir um item** = `18.0`

Saídas:

- **Taxa de aprovação (%)**: `65.38`
- **Itens a corrigir**: `9.0`
- **Tempo estimado de correção (min)**: `162.0`
- **Parcela crítica das falhas (%)**: `66.67`

```console
$ ./bin/ara3815 demo
Scene Voice Audit
{"agent": "ara3815", "name": "Scene Voice Audit", "inputs": [26.0, 17.0, 6.0, 18.0], "result": [65.38, 9.0, 162.0, 66.67]}
$ ./bin/ara3815 calculate 26.0 17.0 6.0 18.0 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3815","port":38150}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento e prática, não auditoria profissional de acessibilidade nem aconselhamento de saúde: cada número é digitado por você, a demo é determinística offline e nenhuma tecnologia assistiva, leitor de tela, legendagem ou serviço de Libras roda dentro deste agente. Acessibilidade real se verifica com pessoas com deficiência usando a própria tecnologia; deveres legais (por exemplo alegações de conformidade WCAG ou a lei local de acessibilidade) pedem profissionais qualificados e fontes oficiais.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, exemplo de acessibilidade - skip link, foco visível, aria-live, movimento reduzido, textos alternativos - READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
