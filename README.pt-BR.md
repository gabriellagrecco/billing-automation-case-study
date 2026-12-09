# Régua de cobrança automatizada no WhatsApp

[🇺🇸 English](README.md) · 🇧🇷 Português

**Como transformei a cobrança de uma mentoria de alto ticket, que era manual e reativa, em um processo automático que entrega o código de pagamento no toque de um botão.**

Uma rotina diária lê a base de parcelas, decide quem precisa ser avisado, dispara a mensagem
certa pelo WhatsApp oficial e devolve o código daquele boleto específico quando o aluno toca
no botão.

> **Sobre este repositório:** o sistema roda numa operação real e o conteúdo da base é
> confidencial. Este espaço documenta o problema, as decisões e o que a operação ensinou.
> Números do cliente omitidos.

`n8n` · `WhatsApp Business API` · `Google Sheets` · `Python` · `CNAB 400`

**Em operação desde setembro de 2026.**

---

## O contexto

A mentoria era vendida em carnês longos, com parcelas mensais de valor alto e boletos já
emitidos pelo banco até 2027. O banco envia um único aviso de vencimento. Depois disso, todo o
acompanhamento era manual: conferir quem pagou, identificar quem atrasou, procurar o boleto da
pessoa certa e cobrar uma a uma pelo WhatsApp.

| | |
|---|---|
| **105** | PDFs de carnê transformados em dado |
| **54** | parcelas acompanhadas até 2027 |
| **8** | toques possíveis por parcela: 3 antes do vencimento, 5 depois |
| **1** | rotina diária, sem toque humano |

---

## O diagnóstico

Ao olhar os casos um a um, ficou claro que a maior parte dos atrasos não vinha de quem não
queria ou não podia pagar. Vinha de quem **esqueceu**, de quem **perdeu o boleto no e-mail**,
ou de quem na hora de pagar **não achou o código** e deixou para depois.

Isso mudou o alvo do projeto. O objetivo deixou de ser *cobrar melhor* e passou a ser
**remover o atrito entre a intenção de pagar e o pagamento**. São problemas diferentes, com
soluções diferentes.

---

## As decisões

A parte difícil não foi técnica. Foi decidir o que o sistema **não** deveria fazer.

### Preventivo primeiro, e um limite para o corretivo

A primeira versão avisava apenas sobre parcelas a vencer, por uma razão de princípio:
automatizar cobrança de quem já está em dificuldade transforma um problema de relacionamento
num problema de robô.

Dois meses de operação mostraram o custo desse recorte, porque quem atrasava saía do radar do
sistema e dependia de alguém lembrar. Revi a decisão, mas com fronteira explícita: a automação
passou a cobrar atraso em **3, 7, 14, 21 e 28 dias** e **para por ali**. Passado um mês, não é
mais caso de robô insistir, é caso de conversa.

O valor da decisão original não era o preventivo, era o limite. O limite continua, só mudou de
lugar.

### Três toques antes do vencimento, não quatro

A ideia inicial era avisar com 15 dias, 7 dias, 1 dia e no dia. Reduzi para **7 dias, 1 dia e
no dia**. Quinze dias antes é cedo demais para gerar ação e perto demais de virar ruído. Toda
mensagem a mais desgasta o canal.

### Botão em vez de código colado na mensagem

Quando o código de pagamento vem junto com texto, o "segurar e copiar" do WhatsApp captura o
texto junto e quebra a colagem no banco. Com botão, o código chega **sozinho na mensagem** e a
cópia funciona de primeira. Detalhe pequeno que decide se a pessoa paga agora ou deixa para
depois.

### Nenhuma abertura para negociação na mensagem automática

Removi deliberadamente frases do tipo "se esse mês apertou, me chama". Negociação é **decisão
humana, caso a caso**, e oferecer flexibilidade de forma automática convida ao adiamento de
quem pagaria normalmente.

### Um botão "já paguei"

Dá ao aluno uma saída de um toque quando ele já pagou, e entrega o sinal de pagamento **antes
da conciliação bancária**. O aviso cai numa planilha marcado como "a confirmar".

### Tom acima de tudo

Sem identificar quem escreve, sem explicar ao adulto como se faz um Pix, sem linguagem de
protocolo do tipo "essa cobrança", e **nunca sinalizando desconfiança** de quem diz que pagou.
A resposta a "já paguei" agradece e pede o comprovante, em vez de dizer que vai conferir no
banco.

---

## A construção

### 1. Transformar boleto em dado

Os boletos existiam apenas como PDFs de carnê. Extraí de **105 arquivos** os dados de cada
parcela: pagador, vencimento, valor, linha digitável e código Pix. O código Pix não estava
acessível no texto dos arquivos e precisou ser lido do QR Code de cada boleto. O resultado foi
conferido **parcela a parcela contra o relatório do banco**, com 54 de 54 batendo.

### 2. A planilha como fonte única de verdade

Todos os dados passaram a viver em uma planilha com abas separadas para parcelas, alunos,
pagamentos e registro de envios. É o que qualquer pessoa da operação consegue abrir e
entender, sem depender de mim.

### 3. A automação

Uma rotina lê a planilha todo dia de manhã, cruza com a data, decide quem precisa ser avisado
e dispara a mensagem correta pelo WhatsApp oficial. Quando o aluno toca num botão, o sistema
identifica **de qual parcela específica** aquele toque veio e devolve o código daquele boleto,
não um genérico.

![Workflow de envio diário no n8n](img/n8n-envio-diario.png)

*Envio diário, exportado do n8n (dados removidos): lê as parcelas, escolhe quem avisar, acha o contato no CRM e envia o template.*

![Workflow de respostas no n8n](img/n8n-respostas.png)

*Respostas, exportado do n8n (dados removidos): lê o botão tocado, registra os avisos de pagamento e envia as respostas uma de cada vez.*

### 4. O caminho de volta

Toque em "já paguei" grava automaticamente na planilha, com nome, valor, vencimento e data do
aviso.

### 5. A plataforma mudou no meio, e o processo continuou

Durante a operação, o número de WhatsApp da empresa migrou para outra plataforma de
atendimento. A API pública dessa plataforma **não entrega mensagem recebida**, ou seja, o toque
do aluno no botão simplesmente não chegava ao sistema.

Em vez de esperar o fornecedor, desenhei uma ponte: uma automação por botão dentro da própria
plataforma, cada uma identificando qual botão foi tocado e repassando essa informação ao
processo. A régua voltou a funcionar sem que ninguém do lado do aluno percebesse a troca.

### 6. O dado que o banco já entregava e ninguém usava

A conferência de quem pagou dependia de alguém exportar um relatório do banco e interpretar.
Ao investigar, encontrei que o banco **já gerava todos os dias, automaticamente, um arquivo de
liquidação em formato de máquina**, com o número do boleto, o valor pago, os juros e a data do
crédito. Escrevi o leitor desse arquivo, que passou a alimentar a planilha com a baixa exata.

Com uma ressalva que faço questão de registrar: o download do arquivo ainda é manual, então
isso reduziu trabalho e erro, mas **não virou automação de ponta a ponta**. A integração direta
com o banco é o passo seguinte.

---

## O custo

| Item | Custo |
|---|---|
| Plataforma de automação | Mensalidade de plataforma, na casa das centenas de reais |
| Mensagens no WhatsApp oficial | Centavos por mensagem, poucos reais por mês no volume atual |
| Planilha e armazenamento | Sem custo adicional |

O custo mensal total equivale a uma fração de **uma única parcela** das 54 que o processo passa
a acompanhar.

---

## Medição

O processo roda diariamente desde setembro e segue em operação. Prefiro registrar o que é
verificável a apresentar uma taxa de conversão que o histórico ainda não sustenta.

**O que está demonstrado:**

- **Operação contínua**, com disparo diário automático e nenhuma parcela em aberto fora do
  radar dentro da janela definida
- **Cobrança convertida em pagamento no mesmo dia:** no primeiro ciclo da régua de atraso, uma
  aluna recebeu o aviso, pediu o código pelo botão e pagou algumas horas depois. O pagamento
  foi confirmado no arquivo de liquidação do banco, com os juros do período, sem nenhuma
  intervenção manual entre o aviso e a baixa.
- **Nenhuma cobrança indevida** enviada a quem já havia pago, porque o sistema confere a base
  de pagamentos antes de cada disparo e registra o que enviou
- **Acordos de renegociação absorvidos pelo mesmo processo**, inclusive parcelamentos fora do
  carnê original

A linha de base de pontualidade, atraso médio e cobranças manuais foi registrada antes do
início, então a comparação poderá ser feita com dado real quando houver histórico suficiente.

---

## Aprendizados

### Automação que falha em silêncio é pior que processo manual

Um processo manual falha de forma visível: alguém esquece e percebe. Uma automação pode parar
de funcionar sem gerar erro, sem alerta e sem deixar rastro, e ninguém descobre até o indicador
piorar semanas depois.

Escrevi isso como princípio em setembro e em outubro ele se provou em cima do meu próprio
código: uma etapa do processo vinha tratando **apenas o primeiro envio do dia e descartando os
demais, sem erro algum**. Ficou invisível enquanto houve um aviso por dia. No primeiro dia com
três, dois desapareceram. Desde então, a validação de qualquer automação que construo inclui o
cenário de volume, não só o de funcionamento.

### Aceito não é entregue

Durante a implantação, uma leva de mensagens foi aceita pela plataforma com confirmação de
sucesso e **não foi entregue a ninguém**. A verificação passou a ser sempre no destino final,
nunca no recibo de aceite.

### Cada mudança precisa de uma revalidação completa

Pequenos ajustes de texto derrubaram, sem aviso, a integração que já estava funcionando.
Ajuste cosmético e ajuste estrutural exigem o mesmo nível de conferência depois.

### A decisão mais valiosa foi de escopo, não de tecnologia

Definir onde a automação para, e a partir de que ponto o humano assume, foi o que tornou o
projeto viável e seguro. Esse limite mudou de lugar ao longo da operação, mas nunca deixou de
existir. A tecnologia foi a parte fácil.

### Operar ensina o que construir não ensina

As falhas mais custosas não estavam no código, estavam na borda entre o sistema e a rotina das
pessoas. Responder manualmente a um aluno pela plataforma suspende as automações daquela
conversa por meia hora, sem avisar ninguém. Aluno que responde por um número diferente da
empresa não é alcançado por automação nenhuma. Nada disso aparece em documentação de
fornecedor e nada disso gera erro: aparece em operação, e só para quem está olhando.

---

**Gabriella Grecco** · [LinkedIn](https://linkedin.com/in/gabriellagrecco)
Projeto realizado para uma operação de mentoria de alto ticket. Números do cliente omitidos por
confidencialidade.
