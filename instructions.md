# Guia de Instalação e Compilação: MMIXware (mmix & mmixal)

Este guia cobre o processo completo para sistemas Linux, utilizando as correções necessárias para o GCC moderno.

## 1. Pré-requisitos

Certifique-se de ter o compilador gcc e as ferramentas cweb (para o comando ctangle) instaladas.

- **Ubuntu/Debian:** `sudo apt install build-essential texlive-binaries`

## 2. Download do Código-Fonte

Sempre utilize as fontes oficiais para evitar binários renomeados incorretamente:

```bash
git clone https://gitlab.lrz.de/mmix/mmixware.git
cd mmixware
```

Ou baixe o arquivo `mmix-20160804.tgz` do site oficial [http://mmix.cs.hm.edu/src/](http://mmix.cs.hm.edu/src/) e extraia-o.

## 3. Geração dos Fontes (.c e .h)

O código MMIX é escrito em CWEB e precisa ser extraído. Atenção especial ao arquivo de tempo:

### Extraia os módulos principais:

```bash
ctangle mmix-arith.w
ctangle mmix-io.w
ctangle mmix-sim.w
ctangle mmixal.w
```

### Gere o arquivo abstime.h corretamente:

Não crie o arquivo manualmente e não use o comando `ctangle abstime.w - abstime.h`. O processo oficial exige compilar um pequeno gerador:

```bash
ctangle abstime.w             # Isso gera abstime.c
gcc abstime.c -o abstime      # Compila o gerador
./abstime > abstime.h         # Executa e redireciona a saída para o cabeçalho
```

Isso garante que a macro ABSTIME seja definida com o carimbo de data atual, resolvendo o erro de "ABSTIME undeclared".

## 4. Compilação Final (Resolvendo Conflitos)

Para evitar os erros de redefinição de main e o conflito com as palavras reservadas true/false do padrão C23, use os comandos abaixo:

### Gerar o Montador (mmixal)

O montador precisa das rotinas aritméticas vinculadas:

```bash
gcc -std=c99 mmixal.c mmix-arith.c -o mmixal
```

### Gerar o Simulador Funcional (mmix)

Este binário é o simulador de nível de instrução correto para o seu estudo:

```bash
gcc -std=c99 mmix-sim.c mmix-arith.c mmix-io.c -o mmix
```

O uso de `-std=c99` é obrigatório para que o compilador não trate `false` e `true` como erros de compilação.

## 5. Verificação e Uso

Agora você terá dois binários na sua pasta: `./mmixal` e `./mmix`.

### Verifique o simulador:

```bash
./mmix -h
```

Se aparecer uma lista de opções sem pedir um "configfile", a compilação foi um sucesso.


## Soluções para Problemas Comuns (Checklist)

- **Erro de redefinição de main:** Ocorre se você tentar compilar `mmixal.c` e `mmix-sim.c` no mesmo comando. Eles são programas independentes e devem ser compilados separadamente, conforme os comandos na seção 4.

- **Erro de "Usage" pedindo configfile:** Isso acontece se você usar o código de `mmmix.w` (com três "m"). O código correto para o simulador simples é `mmix-sim.w`.

- **Undefined reference (ominus, omult):** Significa que você esqueceu de incluir `mmix-arith.c` no comando de compilação do GCC.
