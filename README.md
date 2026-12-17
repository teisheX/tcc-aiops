<div align="center">

# Defesa do TCC · Plataforma de Observabilidade com IA

**Apresentação web do meu TCC sobre AIOps em VPS Debian**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

---

## Sobre

Em vez de PowerPoint, fiz os slides da defesa como uma aplicação web. O código da plataforma apresentada está em **[mcp-sre](https://github.com/teisheX/mcp-sre)**.

## A ideia do TCC

Quem mantém uma VPS geralmente descobre o problema quando o sistema já caiu. O trabalho propõe uma plataforma que acompanha o servidor, organiza o que deu errado em incidentes e usa um LLM para explicar a causa provável, com uma pessoa aprovando o que será feito.

Três conceitos sustentam a proposta:

- **SRE**: tratar operação e confiabilidade como problema de engenharia
- **AIOps**: usar IA para analisar o que o monitoramento coleta
- **LLM como agente**: o modelo interpreta o contexto e sugere o próximo passo

## Roteiro

| # | Tema |
|:-:|:--|
| 01 | Contexto: a evolução das operações de TI |
| 02 | Conceitos: MCP, SRE e LLM como base do agente |
| 03 | Problema: VPS sem monitoramento inteligente 24/7 |
| 04 | Proposta: plataforma web com agente e apoio de IA |
| 05 | Objetivo geral e específicos |
| 06 | Entregas |
| 07 | Metodologia |
| 08 | Arquitetura |
| 09 | Demonstração do fluxo de uso |
| 10 | Limitações |
| 11 | Trabalhos futuros e conclusão |

## Como rodar

```bash
npm install
npm run dev      # desenvolvimento
npm run build    # build estático
```

---

<div align="center">Feito por <a href="https://github.com/teisheX">Victor Lino</a> · Sistemas de Informação, UEG</div>
