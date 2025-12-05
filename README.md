# Turorial 2 - Teste_GTKwave
Esse teste remeterá a uma dúvida da aula de hoje 04/12 de como verificar através do GTKwave e investigar o resultado para o básico de projetos em HDL.

**Autor:** André Felipe

---
# 1. Baixar o verilog e o GTKwave
No terminal do linux digitar:

```bash
sudo apt-get install iverilog gtkwave
```
Esse comando irá instalar o icarus verilog e o GTKwave caso ainda não tenha em seu sistema linux.

# 2. Procurar onde está o arquivo gerado em hdl no tutorial 1

Digite ls no terminal para listar os diretórios e arquivos existentes.

```bash
ls
```
# 3. Após isso veja se possui o arquivo projeto_hdl se sim entre no diretório.

Digite isso em seu terminal:

```bash
cd projeto_hdl
```
Esse comando lhe levará diretamente para o diretório que foi criado.

# 4. Verificar o arquivo nano and2.v.

Verifique se está tudo certo com o arquivo, ele executa uma programação para uma porta AND, no terminal rode o seguinte comando.
```bash
nano and2.v
```
O nano irá abrir, se tudo estiver correto salve com CTRL+ O + ENTER e depois saia com CTRL + X.

# 5. Criar o testbench para verificar o circuito.

Crie um arquivo nano da seguinte forma:

```bash
nano tb_and2.v
```
Após o nano abrir copie e cole o seguinte código:

```bash
`timescale 1ns/1ps

module tb_and2;

    reg a, b;
    wire y;

    and2 uut (
        .a(a),
        .b(b),
        .y(y)
    );

    initial begin
        $dumpfile("tb_and2.vcd");
        $dumpvars(0, tb_and2);
        $monitor("time=%0t: a = %b, b = %b, y = %b", $time, a, b, y);

        a = 0; b = 0; #5;
        a = 0; b = 1; #5;
        a = 1; b = 0; #5;
        a = 1; b = 1; #5;

        $finish;
    end

endmodule

```
Após colar o código, salve com CTRL+ O + ENTER e depois saia com CTRL + X.
# 6. Simulando o circuito.
Uma vez que os código já estão copiados dentro dos devidos lugares, você pode iniciar a silumação para ver o funcionamento, rode os comandos abaixo.
```bash
iverilog -o and2 and2.v tb_and2.v
```
Depois disso você roda no terminal o que segue abaixo.
```bash
./and2
```
Este mostrará o funcionamento da porta lógica e você conseguirá ver se deu certo.

# 7. Vendo as formas de onda por meio do GTKwave.
Para visualizar o resultado através do GTKwave primero rode o seguinte comando para ver se o VCD foi gerado:
```bash
vvp sim.vvp
```
Após isso voce digita ls:
```bash
ls
```
Assim você verifica que o arquivo tb_and2.vcd foi gerado corretamente. Após esses passos você pode rodar o comando para visualizar no GTKwave.
```bash
gtkwave tb_and2.vcd &
```
Dessa forma você pode investigar o resultado.

