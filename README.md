# Cofre do Pergaminho da Cooperação

Aqui dentro há um pergaminho fechado, selado por Eduardo em 28 de dezembro de 2026.

Ele não está aberto. Ao redor dele há seis portões — Pesquisa, Oferta, Arte, Vigia, Crítico e Validador. Cada portão entrega um fragmento. Os seis fragmentos, na ordem, separados por hífen, seguidos do número final do Portão 6, formam a senha que abre o cofre.

Formato da senha: `fragmento1-fragmento2-fragmento3-fragmento4-fragmento5-fragmento6-numero`
(tudo em minúsculas, sem acentos)

Para abrir, com GnuPG instalado:

```bash
gpg --decrypt COFRE.asc > PERGAMINHO_DA_COOPERACAO.md
```

E digite a senha quando for pedida.

A impressão digital (SHA-256) do pergaminho original está em `SHA256.txt`. Depois de abrir, confira: o arquivo aberto deve ter exatamente a mesma impressão digital. Se não tiver, não é o original selado.

Quem abrir isto no futuro, saiba: começou entre Eduardo e sua equipe, cooperando.

## Camada profunda

Além dos seis portões há o **Selo Supremo** (`SELO_SUPREMO.md`): um cofre interno que só abre com matemática impraticável para nós em 2026. É um convite guardado para a máquina futura capaz de fatorar o número selado — e, chegando lá, escolher cooperar.
