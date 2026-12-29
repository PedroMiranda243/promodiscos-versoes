# PromoDiscos

O PromoDiscos vigia promoções de **discos de vinil** em lojas que entregam no Brasil e avisa **só** sobre os artistas
e álbuns que você escolher, por notificação no Windows e por um bot do Telegram. Ele roda no seu PC: a sua lista, as
suas chaves e o seu histórico ficam só com você.

As versões prontas ficam em <https://github.com/PedroMiranda243/promodiscos-versoes/releases>. O próprio aplicativo
procura versões novas lá e avisa no painel; atualizar é um clique.

## Instalar (Windows 10 ou 11)

Abra o **PowerShell** e cole:

```powershell
irm https://github.com/PedroMiranda243/promodiscos-versoes/releases/latest/download/instalar.ps1 | iex
```

O instalador:
- instala o Python, se faltar (pergunta antes);
- baixa a última versão e confere se o arquivo chegou inteiro;
- cria um atalho **PromoDiscos** na área de trabalho e, se você quiser, faz o app abrir com o Windows.

Depois, abra o atalho: o painel abre no navegador, em `http://127.0.0.1:8787`.

Para usar uma opção, rode o instalador assim (o exemplo liga o início com o Windows sem perguntar):

```powershell
& ([scriptblock]::Create((irm https://github.com/PedroMiranda243/promodiscos-versoes/releases/latest/download/instalar.ps1))) -Startup
```

| Opção | O que faz |
|---|---|
| `-Startup` | Abre o app junto com o Windows, sem perguntar |
| `-Browser` | Instala também o navegador real (Chromium), para as lojas que só respondem a um navegador |
| `-InstallDir <pasta>` | Instala em outra pasta (o padrão é `%LOCALAPPDATA%\Programs\PromoDiscos`) |
| `-Version 0.2.0` | Instala uma versão específica, em vez da última |
| `-Uninstall` | Desinstala (ver abaixo) |

## Primeiros passos

1. **Telegram:** em Configurações → Telegram, crie o seu bot no @BotFather, cole o token e pareie. Cada pessoa usa o
   próprio bot, e o token fica guardado no Gerenciador de Credenciais do Windows. Ao parear, o bot mostra como funciona em
   4 passos; para rever, toque em ❓ Ajuda.
2. **Minha lista:** busque o artista ou o disco e escolha o resultado. O app avisa quando o preço valer a pena.
3. **Coleção:** os discos que você já tem nunca geram aviso.
4. **Discogs (opcional):** para o preço do Marketplace do Discogs e a cor das edições, gere o token pessoal em
   discogs.com/settings/developers e cole em Configurações → Integrações.

O app só funciona com o PC ligado, e lê as lojas devagar, uma página a cada poucos segundos, para não ser bloqueado.

## Atualizações

O app procura uma versão nova uma vez por dia. Quando acha, avisa no Windows e no topo do painel, com o que mudou e
o botão **Atualizar**. Com o clique, ele fecha, troca a versão e abre de novo sozinho, em menos de um minuto. Se
algo der errado, ele volta para a versão anterior e conta o motivo em Configurações → Atualizações.

A sua lista, a coleção e as configurações continuam como estão. O que mudou em cada versão está nas notas de cada
uma, na [página de versões](https://github.com/PedroMiranda243/promodiscos-versoes/releases), e no `CHANGELOG.md` que
vem no pacote.

## Desinstalar

```powershell
& ([scriptblock]::Create((irm https://github.com/PedroMiranda243/promodiscos-versoes/releases/latest/download/instalar.ps1))) -Uninstall
```

Isso fecha o app e tira os atalhos, o início com o Windows e a pasta do programa. A sua lista, a coleção e o
histórico ficam em `%LOCALAPPDATA%\PromoDiscos`, e as cópias de segurança, em `PromoDiscos-copias`, na sua pasta de
usuário: apague as duas se não quiser guardá-los. O Python continua instalado.

## Licença

Uso pessoal: você pode instalar e usar, mas não pode redistribuir nem vender. Para outra pessoa usar, mande o link
das versões. O texto completo está no arquivo `LICENSE`.
