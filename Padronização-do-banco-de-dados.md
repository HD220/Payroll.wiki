## Entidades
   - Prefixo com sigla do tipo do objeto:
      - Tabela: TB
      - View: WV
   - Plural
   - Quando relacional separar por _ o nome das tabelas ( Cargo_Usuarios)
      - Usar o conceito 1 para muitos, muitos para muitos para definir se sera plural ou singular

## Campos
   - Chave primaria ID
   - Chave estrangeira IDNOMETABELA no singular.
   - Chave estrangeira com ação IDNOMETABELA_ACAO
      - Exemplo: IDUSUARIO_CADASTRO.
   - Campos de data DTACAO
      - Exemplo: DTCADASTRO
   - Campos de data/hora DHACAO
      - Exemplo: DHCADASTRO
   - Campos de hora HRACAO
      - Exemplo: HRCADASTRO
   - Campos de valor VLINDICADOR
      - Exemplo: VLNOTA, VLINDICE, VLPARAMETRO
   - Campos de percentual PCTINDICADOR
      - Exemplo: PCTDESCONTO, PCTACRESCIMO, PCTJUROS
   - Campos flag(bandeira) FLINDICADOR
      - Exemplo: FLTIPO, FLAPLICA, FLATIVO

## Procedures
   - Prefixo com sigla do tipo do objeto: PR
   - Nome IDENTIFICAÇÃO
      - Exemplo: PRIMPORTA, PRCALCULAIDADE, PREXPORTA, PRULTIMACOMPRA

