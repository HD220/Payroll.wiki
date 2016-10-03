Bem-Vindo ao Wiki do sistema Folha-Pagamento!

<object data="https://raw.githubusercontent.com/HD220/Folha-Pagamento/942fd76c743eac71bcd234847d51147dd06cd890/Payroll.pdf" type="application/pdf">
  Mockup: <a href="https://github.com/HD220/Folha-Pagamento/blob/master/Payroll.pdf">Aqui</a>
</object>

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

Cargo de funcionários.
   - Nome do cargo
   - Salario  

Funcionários.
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

Banco de horas.
   - Dia/mês/ano corrente
   - horas/minutos
   - Falta/Extra
   - Percentual das horas
   - Qual funcionário

Tipo lançamento
   - Descrição
   - Tipo(Desconto/Acréscimo).
   - Valor

Lançamento(consumo, vale, ressarcir a empresa).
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
