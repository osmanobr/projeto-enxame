# Projeto Enxame

## Plataforma distribuída de computação e inteligência artificial

O Projeto Enxame é uma iniciativa da **Os Mano Sistemas** para investigar e construir uma infraestrutura distribuída que permita reunir recursos de diferentes computadores e utilizá-los em cargas de trabalho de IA.

> **Estado atual:** projeto em pesquisa e desenvolvimento. Esta publicação apresenta a visão, o escopo e as funcionalidades planejadas. Não representa uma versão comercial ou uma promessa de disponibilidade.

## Visão

A proposta é permitir que computadores participantes contribuam com capacidade de CPU, GPU, memória e armazenamento para:

- treinamento distribuído de modelos;
- ajuste fino e adaptação de modelos;
- inferência;
- execução de agentes com ferramentas;
- armazenamento distribuído de modelos, datasets e checkpoints;
- recuperação e retomada de trabalhos;
- coordenação de projetos e recursos.

## Principais áreas

- [Funcionalidades](funcionalidades.md)
- [Arquitetura conceitual](arquitetura.md)
- [Roadmap](roadmap.md)
- [Estado atual](estado-atual.md)
- [Sobre a Os Mano Sistemas](sobre.md)
- [Perguntas frequentes](faq.md)
- [Status público](status.md)

## Como a plataforma deve funcionar

```text
Projeto
  -> seleção de modelo autorizado
  -> seleção de dataset
  -> criação de job
  -> descoberta de nós elegíveis
  -> distribuição de trabalho
  -> execução distribuída
  -> checkpoints e métricas
  -> recuperação e retomada
  -> resultados no painel
```

## Princípios

- recursos distribuídos são agregados, não centralizados;
- dados e artefatos grandes não são armazenados na blockchain;
- coordenação deve permanecer leve;
- componentes devem possuir interfaces substituíveis;
- modelos e datasets devem ter origem, licença e integridade verificáveis;
- cada avanço precisa ser validado por testes reproduzíveis;
- Docker não será uma exigência obrigatória.

## Uso responsável

O Projeto Enxame está sendo concebido para ambientes autorizados e cargas de trabalho legítimas. Modelos, datasets, participação de nós e resultados devem respeitar licenças, contratos, privacidade e legislação aplicável.

## Empresa

**Nome fantasia:** Os Mano Sistemas  
**Razão social:** O T DE BRITO CONSULTORIA E SERVIÇOS  
**CNPJ:** 66.179.269/0001-95  

Projeto Enxame — plataforma distribuída de computação e inteligência artificial.

## Licenciamento

Esta documentação ainda não define uma licença pública. O código-fonte e os detalhes operacionais não estão incluídos nesta publicação. Nenhuma licença ou direito de uso deve ser presumido até que uma decisão formal seja registrada.
