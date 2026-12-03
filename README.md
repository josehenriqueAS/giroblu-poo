# GiroBlu: sistema de bicicletas e patinetes compartilhados (Java + Swing)

Sistema desktop para gerenciar uma rede de veículos compartilhados: estações, bicicletas mecânicas e elétricas, patinetes elétricos, usuários com planos de cobrança, carteira de créditos, viagens, extrato e faturamento. Foi o trabalho final de Programação Orientada a Objetos (FURB, 2026/2), feito em equipe.

## Telas

**Veículos disponíveis numa estação**, com o tipo de cada um e a bateria dos elétricos:

![Aba Frota: veículos disponíveis](docs/img/frota.png)

**Extrato do usuário**, com recargas e viagens em ordem e o saldo linha a linha:

![Aba Consultas: extrato](docs/img/extrato.png)

**Faturamento do período**, separado por tipo de veículo:

![Aba Consultas: faturamento](docs/img/faturamento.png)

## Funcionalidades

- Cadastro de estações (com limite de vagas), veículos e usuários
- Recarga de créditos na carteira e extrato com saldo linha a linha
- Início e fim de viagens, com cálculo do valor conforme o plano do usuário
- Envio para manutenção e recarga de bateria dos veículos elétricos
- Consulta de veículos disponíveis por estação
- Faturamento por período, separado por tipo de veículo
- Dados salvos em arquivo (serialização), para não se perderem ao fechar o programa

## Modelagem orientada a objetos

```
                 Veiculo (abstrata)
                /                 \
BicicletaMecanica          VeiculoEletrico (abstrata)
                             /             \
                 BicicletaEletrica    PatineteEletrico
```

- **Herança e classes abstratas:** `Veiculo` reúne o que todo veículo tem, e `VeiculoEletrico` acrescenta a bateria. As classes concretas só informam o que muda (taxas, consumo de bateria, tipo).
- **Interface:** `Plano` (avulso, mensal e universitário). Os planos não guardam dados; só a regra de cálculo muda.
- **Polimorfismo sem `instanceof`:** a viagem chama `veiculo.podeSerLiberado()` e `plano.calcularValorViagem(...)` sem saber o tipo concreto. Os elétricos, por exemplo, só são liberados com bateria de pelo menos 20%.
- **Encapsulamento:** a bateria e o saldo só mudam por métodos de ação (`recarregarBateria()`, `adicionarRecarga()`), nunca por `set`.
- **Exceções próprias:** `GiroBluException` e `VeiculoIndisponivelException`, tratadas na interface gráfica com mensagem ao usuário.
- **Camadas separadas:** a tela (`view`) só conversa com o `SistemaGiroBlu`; nenhuma regra de negócio fica na interface.

O diagrama de classes está em [`docs/diagrama-classes.pdf`](docs/diagrama-classes.pdf).

## Regras de cobrança

| Veículo | Desbloqueio | Por minuto |
|---|---|---|
| Bicicleta mecânica | R$ 1,00 | R$ 0,15 |
| Bicicleta elétrica | R$ 2,00 | R$ 0,30 |
| Patinete elétrico | R$ 3,00 | R$ 0,40 |

- **Avulso:** paga o desbloqueio e os minutos.
- **Mensal:** sem desbloqueio e com 15 minutos grátis por viagem.
- **Universitário:** desconto nas bicicletas.

## Testes

São 49 casos de teste com JUnit, em 16 classes, cobrindo a camada de modelo. O plano completo está em [`docs/PLANO_DE_TESTES.md`](docs/PLANO_DE_TESTES.md).

## Baixar e rodar

Baixe o **[GiroBlu-v1.0.zip](https://github.com/josehenriqueAS/giroblu-poo/releases/latest)**, descompacte e dê dois cliques em `GiroBlu.jar`. É preciso ter o Java 17 ou mais novo instalado. O pacote já vem com dados de exemplo (estações, veículos, usuários e viagens) para testar as consultas.

## Como executar a partir do código

Requer JDK 17 ou superior. Dentro da pasta `GiroBlu`:

```bash
javac -d bin src/model/*.java src/model/exceptions/*.java src/view/*.java
java -cp bin view.TelaPrincipal
```

Pelo VS Code ou IntelliJ, basta abrir a pasta `GiroBlu` e rodar a classe `view.TelaPrincipal`.

## Estrutura

```
GiroBlu/
├── src/model/   regras de negócio, persistência e exceções
├── src/view/    interface gráfica em Swing (abas: Cadastros, Viagens, Frota, Consultas)
└── test/        testes JUnit
docs/            diagrama de classes, plano de testes e apresentação
```

## Equipe

- **José Henrique Almeida da Silva:** modelagem (diagrama de classes UML e decisões de modelagem)
- **Gabriella Maurea Bento:** desenvolvimento
- **Valentina Kricinski Kuelkamp:** desenvolvimento
