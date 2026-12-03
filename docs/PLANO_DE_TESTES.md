# Plano de testes – GiroBlu

Testes unitários da camada de modelo com JUnit: **49 casos de teste distribuídos em 16 classes de teste**.

| ID | Classe e método | Cenário | Entrada | Resultado esperado |
|---|---|---|---|---|
| CT01 | `ArquivoGiroBluTest.deveGravarArquivo()` | Gravação de um sistema em arquivo | Sistema vazio e arquivo temporário | Arquivo é criado |
| CT02 | `ArquivoGiroBluTest.deveLerSistemaGravado()` | Leitura de sistema previamente gravado | Sistema com estação FURB salvo em arquivo temporário | Sistema lido possui 1 estação |
| CT03 | `BicicletaEletricaTest.deveIniciarComBateriaCheia()` | Criação de bicicleta elétrica | Bicicleta elétrica disponível | Bateria 100% e veículo pode ser liberado |
| CT04 | `BicicletaEletricaTest.deveInformarTipoETaxas()` | Dados da bicicleta elétrica | Bicicleta elétrica Caloi | Tipo e taxas: R$ 2,00 e R$ 0,30/minuto |
| CT05 | `BicicletaMecanicaTest.deveInformarTipoETaxas()` | Dados da bicicleta mecânica | Bicicleta mecânica Caloi | Tipo e taxas: R$ 1,00 e R$ 0,15/minuto |
| CT06 | `BicicletaMecanicaTest.devePoderSerLiberadaQuandoDisponivel()` | Liberação de bicicleta disponível | Bicicleta mecânica com status DISPONIVEL | podeSerLiberado() retorna true |
| CT07 | `CarteiraCreditosTest.deveIniciarComSaldoZero()` | Criação de carteira | Nova carteira de créditos | Saldo inicial igual a R$ 0,00 |
| CT08 | `CarteiraCreditosTest.deveSomarValorDaRecarga()` | Adição de recarga válida | Recarga de R$ 50,00 | Saldo passa a R$ 50,00 |
| CT09 | `CarteiraCreditosTest.deveRejeitarRecargaNula()` | Adição de recarga inválida | Valor null para adicionarRecarga | GiroBluException é lançada |
| CT10 | `CarteiraCreditosTest.deveGerarExtratoDaRecarga()` | Extrato de uma recarga | Carteira com uma recarga de R$ 50,00 | Item tem descrição Recarga e valor R$ 50,00 |
| CT11 | `EstacaoTest.deveCriarEstacaoValida()` | Criação de estação válida | Nome FURB e capacidade 10 | Nome FURB e 10 vagas disponíveis |
| CT12 | `EstacaoTest.deveRejeitarNomeVazio()` | Validação do nome da estação | Nome vazio e capacidade 10 | GiroBluException é lançada |
| CT13 | `EstacaoTest.deveRejeitarCapacidadeZero()` | Validação da capacidade da estação | Nome FURB e capacidade 0 | GiroBluException é lançada |
| CT14 | `EstacaoTest.deveDiminuirVagaAoCadastrarVeiculo()` | Inclusão de veículo na estação | Estação de 10 vagas e uma bicicleta | Restam 9 vagas |
| CT15 | `EstacaoTest.deveListarSomenteVeiculosDisponiveis()` | Listagem por status | Uma bicicleta disponível e uma em manutenção | Lista contém somente 1 veículo |
| CT16 | `FaturamentoTest.deveCriarFaturamentoComPeriodoValido()` | Criação de faturamento | Período de 01/11/2026 a 30/11/2026 | Datas são mantidas e quantidade total é 0 |
| CT17 | `FaturamentoTest.deveRejeitarPeriodoInvalido()` | Validação do período | Início 30/11/2026 e fim 01/11/2026 | GiroBluException é lançada |
| CT18 | `FaturamentoTest.deveSomarViagemDoPeriodo()` | Registro de viagem dentro do período | Viagem de bicicleta de 20 minutos em 28/11/2026 | Total: 1 viagem e R$ 4,00 |
| CT19 | `PatineteEletricoTest.deveInformarTipoETaxas()` | Dados do patinete elétrico | Patinete Xiaomi disponível | Tipo e taxas: R$ 3,00 e R$ 0,40/minuto |
| CT20 | `PlanoAvulsoTest.deveCobrarTaxaDeDesbloqueioEMinutos()` | Cálculo no plano avulso | Bicicleta mecânica por 20 minutos | Valor calculado igual a R$ 4,00 |
| CT21 | `PlanoAvulsoTest.deveInformarNomeDoPlano()` | Nome do plano avulso | Novo PlanoAvulso | Nome igual a Avulso |
| CT22 | `PlanoMensalTest.naoDeveCobrarViagemDeAteQuinzeMinutos()` | Franquia do plano mensal | Bicicleta mecânica por 15 minutos | Valor calculado igual a R$ 0,00 |
| CT23 | `PlanoMensalTest.deveCobrarApenasMinutosAcimaDeQuinze()` | Cobrança após franquia | Bicicleta mecânica por 20 minutos | Valor calculado igual a R$ 0,75 |
| CT24 | `PlanoUniversitarioTest.deveAplicarDescontoNaBicicleta()` | Desconto universitário | Bicicleta mecânica por 20 minutos | Valor calculado igual a R$ 2,00 |
| CT25 | `PlanoUniversitarioTest.deveInformarNomeDoPlano()` | Nome do plano universitário | Novo PlanoUniversitario | Nome igual a Universitário |
| CT26 | `RecargaTest.deveCriarRecargaValida()` | Criação de recarga válida | Data 28/11/2026, 10:00 e R$ 50,00 | Data, hora e valor são mantidos |
| CT27 | `RecargaTest.deveRejeitarValorZero()` | Validação do valor da recarga | Recarga de R$ 0,00 | GiroBluException é lançada |
| CT28 | `RecargaTest.deveRejeitarDataOuHoraNula()` | Validação de data e hora | Data null; depois hora null | GiroBluException é lançada em ambos os casos |
| CT29 | `SistemaGiroBluTest.deveCadastrarEstacao()` | Cadastro de estação pelo sistema | Sistema já possui FURB; cadastro de Centro | Sistema passa a ter 2 estações |
| CT30 | `SistemaGiroBluTest.deveRejeitarEstacaoDuplicada()` | Cadastro duplicado de estação | Novo cadastro com nome FURB | GiroBluException é lançada |
| CT31 | `SistemaGiroBluTest.deveCadastrarBicicletaMecanica()` | Cadastro de veículo pelo sistema | Bicicleta B01 na estação FURB | Objeto é BicicletaMecanica e lista possui 1 veículo |
| CT32 | `SistemaGiroBluTest.deveRegistrarRecarga()` | Recarga por meio do sistema | R$ 50,00 para ana@email.com | Saldo da usuária igual a R$ 50,00 |
| CT33 | `SistemaGiroBluTest.deveIniciarViagem()` | Início de viagem pelo sistema | B01 disponível, saldo de R$ 50,00 e dados válidos | Usuária possui viagem em andamento |
| CT34 | `UsuarioTest.deveRejeitarNomeVazio()` | Validação do nome do usuário | Nome vazio, e-mail e plano válidos | GiroBluException é lançada |
| CT35 | `UsuarioTest.deveIniciarViagemComSaldoSuficiente()` | Início de viagem válido | Saldo R$ 50,00 e bicicleta disponível na estação | Viagem é criada e veículo fica EM_USO |
| CT36 | `UsuarioTest.deveRejeitarViagemComSaldoInsuficiente()` | Saldo abaixo do mínimo | Saldo R$ 4,99 | GiroBluException é lançada |
| CT37 | `UsuarioTest.deveEncerrarViagem()` | Encerramento de viagem | Viagem em andamento de 20 minutos para estação Centro | Viagem é concluída, valor R$ 4,00 e andamento fica null |
| CT38 | `UsuarioTest.deveRejeitarEncerramentoSemViagem()` | Encerramento sem viagem ativa | Usuária sem viagem em andamento | GiroBluException é lançada |
| CT39 | `VeiculoEletricoTest.deveConsumirBateriaAoFinalizarUso()` | Consumo de bateria | Bicicleta elétrica usada por 20 minutos | Bateria reduz para 80% |
| CT40 | `VeiculoEletricoTest.naoDeveLiberarComMenosDeVintePorCento()` | Limite mínimo de bateria | Bicicleta elétrica usada por 81 minutos | podeSerLiberado() retorna false |
| CT41 | `VeiculoEletricoTest.deveRecarregarBateriaParada()` | Recarga de veículo parado | Bicicleta com 80% de bateria e status disponível | Bateria retorna para 100% |
| CT42 | `VeiculoEletricoTest.deveRejeitarRecargaDuranteUso()` | Recarga durante viagem | Bicicleta elétrica com status EM_USO | GiroBluException é lançada |
| CT43 | `VeiculoTest.deveRejeitarCodigoVazio()` | Validação do código | Bicicleta mecânica com código vazio | GiroBluException é lançada |
| CT44 | `VeiculoTest.deveLiberarVeiculoDisponivel()` | Liberação de veículo | Bicicleta mecânica disponível | Status passa para EM_USO |
| CT45 | `VeiculoTest.deveRejeitarLiberacaoEmManutencao()` | Liberação em status inválido | Bicicleta mecânica em manutenção | VeiculoIndisponivelException é lançada |
| CT46 | `VeiculoTest.deveEnviarEDevolverDaManutencao()` | Ciclo de manutenção | Bicicleta disponível enviada e devolvida | Status muda para EM_MANUTENCAO e depois DISPONIVEL |
| CT47 | `ViagemTest.deveCalcularDuracaoEValorDaViagem()` | Encerramento válido | Bicicleta por 20 minutos entre FURB e Centro | Duração 20, valor R$ 4,00 e destino Centro |
| CT48 | `ViagemTest.deveRejeitarFimAntesDoInicio()` | Horário final inválido | Início 10:00 e fim 09:00 no mesmo dia | GiroBluException é lançada |
| CT49 | `ViagemTest.deveRejeitarUsuarioNulo()` | Criação sem usuário | Usuário null e demais dados válidos | IllegalArgumentException é lançada |
