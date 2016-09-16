# Engenharia de Requisitos
As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.
# Catálogo dos Atores
|Ator    |    Descrição
|---     |---
|Cliente |    Usuário da máquina de vender bilhetes.
# Diagrama de Casos de Uso
![Caso de Uso](https://github.com/LucasSamp4io/Source-Code-Inspection/blob/master/caso_1.png)
## Especificação dos Casos de Uso
#### **CSU01 – Inserir dinheiro**

| Identificador | CSU01
|---   |---
|**Nome** | Inserir Dinheiro
|**Atores** | Cliente
|**Sumario** | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.
|**Complexidade** | Médio
|**Regras de Negócio** | N/D
|**Pré-Condições** |N/D
|**Pós-Condições**|O valor inserido é adicionado ao total disponível
|**Ponto de Inclusão**|N/D
|**Ponto de Extensão**|N/D

**Fluxo Principal**

| Ações do ator | Ações do Sistema
|---    |---
| 1. O Cliente insere uma nota de papel-moeda. |	
||	2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
||	3. O Sistema valida a nota de papel-moeda inserida.
||	4. O Sistema adiciona o valor ao saldo disponível.
||	5. O Sistema informa que a nota de papel-moeda foi aceita.
||	6. O sistema informa o saldo atual. Caso de Uso é encerrado.

**Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.**

|Ações do Ator    |Ações do Sistema
|---    |---
||	1. O Sistema devolve a nota de papel-moeda.
||	2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.
|3. O Cliente retira a nota de papel-moeda.	|
||	4. Volta ao passo 6 do Fluxo Principal.

#### **CSU02 - Solicitar Bilhete**
|Identificador |CSU02
|--- |---
|**Nome**| Solicitar Bilhete
|**Atores**| Cliente
|**Sumário**| Um único bilhete de transporte é impresso
|**Complexidade**| Fácil
|**Regras de Negócio**|N/D
|**Pré-Condições**|N/D
|**Pós-Condições**| Um bilhete é emitido e o seu valor é debitado do saldo disponível
|**Ponto de Inclusão**| N/D
|**Ponte de Extensão**| N/D

**Fluxo Principal**

|Ação do Ator   |Ação do Sistema
|--- |---
|1: O Cliente Solicita Impressão do Bilhete de Transporte | 
||2. O Sistema verifica o saldo e emite o bilhete.
||3. O sistema informa o saldo atual. Caso de Uso é encerrado.

**Fluxo de Exceção - O Saldo é insuficiente para emissão do bilhete**

|Ação do Ator |Ação do Sistema
|--- |---
||1. O Sistema informa que o saldo é insuficiente.
||2. Volta ao passo 3 do Fluxo Principal.


####**CSU03 - Solicitar Troco**

|Identificador |CSU03
|--- |---
|**Nome**|Solicitar Troco
|**Atores**|Cliente
|**Sumário**|O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda.
|**Complexidade**|Fácil
|**Regras de Negócio**|N/D
|**Pré-Condições**|N/D
|**Pós-Condições**|O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.
|**Pontos de Inclusão**|N/D
|**Pontos de Exclusão**|N/D

**Fluxo Principal**

|Ações do Ator | Ações do Sistema
|--- |---
|1. O Cliente solicita devolução do saldo restante como troco. |
||2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.
||3. O Sistema zera o valor do saldo.
||4. O sistema informa o saldo atual. Caso de Uso é encerrado.

##**Protótipos**
**Tela Principal**
