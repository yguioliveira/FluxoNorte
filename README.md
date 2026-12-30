# FluxoNorte

Sistema de gerenciamento logístico desenvolvido em Python com foco no controle de pedidos, entregadores e acompanhamento operacional das entregas.

O projeto simula o funcionamento de uma central logística, aplicando regras de negócio para distribuição de pedidos, controle de disponibilidade dos entregadores e geração de relatórios gerenciais.

## Funcionalidades

### Gerenciamento de pedidos

- Cadastro de pedidos;
- Busca de pedidos por ID;
- Atualização de status;
- Consulta de pedidos pendentes;
- Consulta de pedidos entregues;
- Controle de pagamento dos pedidos;
- Processamento de reembolsos em casos de cancelamento.

### Gerenciamento de entregadores

- Cadastro de entregadores;
- Associação de entregadores aos pedidos;
- Remoção de associações;
- Consulta de entregadores disponíveis;
- Histórico de entregas realizadas.

### Regras de negócio implementadas

- Validação dos IDs de pedidos e entregadores;
- Limite de pedidos ativos conforme o tipo de veículo:
  - Moto: até 2 pedidos;
  - Carro: até 3 pedidos;
  - Van: até 5 pedidos;
- Impedimento de associação de pedidos cancelados ou já entregues;
- Controle automático da disponibilidade dos entregadores;
- Bloqueio da finalização de pedidos sem pagamento;
- Geração automática de reembolso para pedidos pagos e posteriormente cancelados;
- Priorização de pedidos com prioridade alta.

### Relatórios

- Quantidade total de pedidos;
- Pedidos pendentes;
- Pedidos em rota;
- Pedidos entregues;
- Pedidos cancelados;
- Pedidos de alta prioridade;
- Total de pedidos pagos;
- Reembolsos gerados;
- Identificação do entregador com maior número de entregas.

## Exemplo de relatório

Saída de uma execução com um pedido e um entregador fictícios:

```text
Total de pedidos: 1
Pedidos pendentes: 0
Pedidos em rota: 0
Pedidos entregues: 1
Pedidos cancelados: 0
Pedidos alta prioridade: 1
Pedidos pagos: 1
Reembolsos gerados: 0
Entregador com maior numero de entregas: Entregador Exemplo
Quantidade de entregas: 1
```

## Tecnologias utilizadas

- Python 3
- Biblioteca padrão do Python (`os`)

## Como executar

1. Clone este repositório:

```
git clone https://github.com/yguioliveira/FluxoNorte.git
```

2. Acesse a pasta do projeto:

```
cd FluxoNorte
```

3. Execute o arquivo principal:

```
python fluxonorte.py
```

## Contexto acadêmico

Projeto desenvolvido como atividade acadêmica do curso de Engenharia de Software da Pontifícia Universidade Católica de Campinas (PUC Campinas).

## Limitações

- Os dados ficam apenas em memória e se perdem ao encerrar o programa.
- A limpeza de tela usa `cls`, comando do Windows.
- Não há testes automatizados.

## Licença

[MIT](LICENSE)
