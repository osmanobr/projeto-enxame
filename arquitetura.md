# Arquitetura conceitual

## Objetivo

A arquitetura do Projeto Enxame foi planejada para separar coordenação, execução distribuída, armazenamento de artefatos e registro de evidências.

## Visão em camadas

```text
Painel e clientes
       |
Coordenador de projetos e jobs
       |
Agentes dos nós participantes
       |
Execução distribuída e armazenamento local
```

## Coordenador

O coordenador deve centralizar apenas informações necessárias à operação:

- identidade e autenticação;
- projetos e jobs;
- nós disponíveis;
- atribuição de trabalho;
- estado de execução;
- catálogo de artefatos;
- métricas e eventos;
- links para fontes de dados autorizadas.

Pesos, datasets completos, checkpoints grandes e outros artefatos não devem ser executados ou armazenados diretamente na blockchain.

## Nós

Cada nó participante pode fornecer:

- CPU;
- GPU;
- memória;
- armazenamento;
- rede;
- capacidade de execução.

O nó se registra no coordenador, envia disponibilidade e pode receber tarefas compatíveis com seus recursos.

## Execução distribuída

A execução deve suportar formas de sincronização adequadas ao hardware disponível, incluindo:

- processos distribuídos;
- DDP/Gloo em ambientes CPU ou piloto;
- NCCL em ambientes GPU compatíveis;
- FSDP e estratégias de shard em modelos maiores;
- checkpoint e retomada.

## Artefatos

Modelos, datasets e checkpoints devem possuir:

- origem conhecida;
- licença quando aplicável;
- versão;
- hash de integridade;
- localização;
- política de acesso;
- instruções de distribuição.

## P2P e coordenação

A primeira fase pode usar coordenação HTTP central leve e transferência controlada de arquivos. Uma malha P2P completa, descoberta global e armazenamento descentralizado podem ser introduzidos em etapas posteriores.

## Blockchain

A blockchain possui uma função auxiliar: registrar identidade e evidências como hashes, metadados, conclusões e referências de artefatos.

Ela não será responsável pelo processamento pesado nem pelo transporte de pesos, gradientes ou datasets.

## Segurança e substituibilidade

Os componentes devem ser projetados por interfaces substituíveis para permitir evolução sem reconstruir o núcleo. Isso inclui identidade, armazenamento, coordenador, transporte de artefatos e registro blockchain.
