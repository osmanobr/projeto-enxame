# Funcionalidades

## Visão geral

Esta página apresenta a direção funcional do Projeto Enxame, uma iniciativa da **Os Mano Sistemas**.

## Recursos planejados

### Projetos

- criação e organização de projetos;
- associação de modelo, dataset e parâmetros;
- acompanhamento de jobs e resultados;
- separação entre projetos privados e administrativos.

### Rede de nós

- participação voluntária de computadores;
- inventário de CPU, GPU, memória e armazenamento;
- registro e disponibilidade dos nós;
- seleção de nós conforme capacidade;
- entrada e saída controlada da rede.

### Execução distribuída

- treinamento distribuído síncrono;
- ajuste fino e LoRA/adaptadores;
- inferência distribuída;
- distribuição hierárquica por proximidade e capacidade;
- execução em CPU ou aceleradores compatíveis.

### Dados e artefatos

- cadastro de datasets;
- verificação de integridade por hashes;
- distribuição de modelos e arquivos necessários;
- cache local em cada nó;
- replicação de artefatos elegíveis.

### Checkpoints

- geração de checkpoints por etapa ou rank;
- catálogo de versões;
- localização das réplicas;
- seleção do último ponto válido;
- retomada após falha ou interrupção.

### Monitoramento

- progresso de jobs;
- uso de recursos;
- eventos e logs estruturados;
- métricas de execução;
- histórico de checkpoints e resultados.

### Painel operacional

- visão dos projetos;
- estado dos nós;
- acompanhamento de treinamento;
- consulta de artefatos;
- atividades e próximos passos.

### Agentes e ferramentas

A evolução inclui agentes instruídos que possam:

- consultar datasets e nós;
- observar estado de jobs e checkpoints;
- usar ferramentas autorizadas;
- preservar memória persistente;
- explicar resultados;
- iniciar ações apenas dentro das permissões concedidas.

## Limites atuais

As funcionalidades acima representam objetivos do projeto. Itens como modelos comerciais, replicação P2P completa, multi-máquina em produção, auditoria avançada e suporte comercial ainda dependem de implementação, licenciamento e validação.
