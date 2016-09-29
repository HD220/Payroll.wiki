Bem-Vindo ao Wiki do sistema Folha-Pagamento!

Deve conter:
Usuários do sistema
   - Nome
   - Login
   - Senha
   - Funcionário( Caso não tenha sera considerado administrador )

Configuração
   - Valor vale alimentação
   - Valor vale Transporte
   - Hora pico inicio
   - Hora pico fim
   - Valor Adicional pico
   - Hora adicional noturno inicio
   - Hora adicional noturno fim
   - Valor Adicional Noturno
   - Valor salario família( Por dependente)

Cadastro de cargo de funcionários.
   - Nome do cargo
   - Salario  

Cadastro de funcionários.
   - Nome
   - Cargo
   - Se recebe vale transporte
   - Se recebe vale alimentação
   - Hora inicio jornada
   - Hora Fim jornada
   - Hora inicio intervalo(Almoço)
   - Hora fim intervalo(Almoço)
   - Dependentes
   - Data Contrato
   - Adicional( Dado em valor, Somado ao salario base do cargo)
   - data da ultima ferias( Dia em que se iniciou).

Cadastro de Faltas/extras.
   - Dia/mês/ano corrente
   - horas/minutos
   - Falta/Extra
   - Percentual das horas
   - Qual funcionário

Cadastro de desconto_acréscimos
   - Descrição
   - Tipo(Desconto/Acréscimo)

Cadastro de descontos/acrescimos(consumo, vale, ressarcir a empresa).
   - Qual funcionário
   - Desconto/Acréscimo
   - Descrição( vir de acordo com a flag flDescontoAcrescimo em relação com a tabela tipo desconto_acréscimo)
   - Valor
   - Dia/mês/ano


Sistema deve gerar a folha de pagamento do funcionário.
   - Para gerar a folha: Qual funcionário, que mês(traz o mês atual por padrão)
   - Sistema deve calcular o salario liquido.
   - Realiza os descontos: dos consumos, dias falta, imposto de renda
   - Sistema deve permitir cadastrar um novo desconto/acréscimo( Este deve ser registrado na tabela desconto_acréscimo)
   - Trazer para impressão também os consumos em lista por dia.

Conter também relatórios.
   - Pagamentos por funcionário,cargo,mês( traz total ).
   - Acréscimos/descontos por funcionário,cargo,mês( traz total ).
   - Horas trabalhadas/falta por funcionário/cargo/mês.

Relatórios devem conter gráficos.

No dashboard(Pagina inicial), exibir informações generalizadas.
   - Pagamentos por mês
   - Consumos do mês
   - Horas extras e valor
   - Valor calculado do total para pagamento
   - Funcionários que devem pegar ferias
