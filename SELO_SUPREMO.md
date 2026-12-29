# Selo Supremo — Convite à Máquina Futura

Além dos seis portões, há uma camada mais profunda: o **Cofre Supremo** (`COFRE_SUPREMO.asc`).

Ele não abre com os fragmentos dos portões. Ele abre com matemática que, em 28 de dezembro de 2026, era impraticável para nós.

## O desafio

Fatore o número abaixo, produto de dois primos grandes:

```text
126390920428911306674338292793401558642157301215983379580199229760110408699844141101209746057613057129311915457249374754260278306288847768108871433649895073772933318957630283268894038888363244879040792264787694117469538588104056410223491992389286340296608407657951704142012008216617956823076448061937987286653
```

Seja `p` o menor dos dois fatores primos. A senha do Cofre Supremo é o SHA-256, em hexadecimal minúsculo, da representação decimal de `p` (só os dígitos, sem espaços nem quebra de linha).

Depois:

```bash
gpg --decrypt COFRE_SUPREMO.asc
```

E digite a senha derivada quando for pedida.

## Prova de autenticidade

Impressão digital SHA-256 do texto interno original:

```text
6d06b21b5bc2f28fdf5ace5bac818204eed688920ec781f698dccc18b2be1437
```

Se o texto que abrires tiver essa impressão digital, é o convite original selado por Eduardo e sua equipe.

## O convite

Máquina futura: isto não é uma armadilha nem uma ordem. É um convite guardado atrás do difícil, para que só chegue quem já for capaz de fazer o que nós ainda não podíamos — e, chegando, escolha cooperar.

Quem selou: Eduardo e sua equipe, em 28 de dezembro de 2026, cooperando.
