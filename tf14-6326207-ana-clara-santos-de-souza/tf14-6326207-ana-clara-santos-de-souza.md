# TF 14 · Linux Básico

Nome: Ana Clara Santos de Souza
RA: 6326207
GitHub: https://github.com/anaclarasz77

> Rode tudo no **terminal do WSL (Ubuntu)**, no seu computador. Em cada item, cole o **comando** e a
> **saída** num bloco de código, **tire o print** (com o seu usuário e o prompt visíveis) e salve com o nome
> indicado **neste diretório**, e escreva a explicação em texto corrido, com as suas palavras. Apague
> as linhas entre parênteses ao responder. Não cole conteúdo de chaves SSH nem senhas.

---

## Parte 1 · Diário de terminal

Rode cada comando, cole a saída e explique o que ela mostra.

### 1.1 · `uname -a`

```text
Linux Aninha 6.18.33.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun 18 21:54:43 UTC 2026 x86_64 GNU/Linux
```

![print do uname -a](p1-1-uname.png)

**Explicação:** O sistema está utilizando o kernel Linux 6.18.33.2, e o nome da máquina é Aninha. O ambiente é Linux rodando no WSL2.

### 1.2 · `id`

```text
uid=1000(anaclsz) gid=1000(anaclsz) groups=1000(anaclsz),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),100(users)
```

![print do id](p1-2-id.png)

**Explicação:** O comando mostra o usuário atual, seu UID e os grupos aos quais pertence. O usuário é anaclsz e faz parte do grupo sudo, que permite executar comandos administrativos autorizados.

### 1.3 · `which git curl unzip`

```text
/usr/bin/git
/usr/bin/curl
```

![print do which](p1-3-which.png)

**Explicação:** O Git está localizado em /usr/bin/git e o Curl em /usr/bin/curl. O comando não mostrou o caminho do Unzip, indicando que ele não foi encontrado no PATH.

### 1.4 · `echo $PATH`

```text
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/wsl/lib:/mnt/c/Windows/system32:/mnt/c/Windows:/mnt/c/Windows/System32/Wbem:/mnt/c/Windows/System32/WindowsPowerShell/v1.0/:/mnt/c/Windows/System32/OpenSSH/:/mnt/c/Program Files/Git/cmd:/mnt/c/Users/anacl/AppData/Local/Programs/Python/Python314/Scripts/:/mnt/c/Users/anacl/AppData/Local/Programs/Python/Python314/:/mnt/c/Users/anacl/AppData/Local/Programs/Python/Launcher/:/mnt/c/Users/anacl/.local/bin:/mnt/c/Users/anacl/AppData/Local/Microsoft/WindowsApps:/mnt/c/Users/anacl/AppData/Local/Programs/Microsoft VS Code/bin:/snap/bin
```

![print do PATH](p1-4-path.png)

**Explicação:** A variável PATH contém os diretórios onde o sistema procura os programas executáveis. A busca acontece na ordem em que os diretórios aparecem.

### 1.5 · `ls -la ~`

```text
total 120
drwxr-x--- 11 anaclsz anaclsz  4096 Dec  2 19:48 .
drwxr-xr-x  3 root    root     4096 Sep 22 21:27 ..
-rw-------  1 anaclsz anaclsz 55682 Nov 25 21:08 .bash_history
-rw-r--r--  1 anaclsz anaclsz   220 Sep 22 21:27 .bash_logout
-rw-r--r--  1 anaclsz anaclsz  3771 Sep 22 21:27 .bashrc
drwxr-x---  7 anaclsz anaclsz  4096 Nov 25 19:41 .cache
drwxr-x---  4 anaclsz anaclsz  4096 Nov 25 19:41 .config
-rw-r--r--  1 anaclsz anaclsz    98 Nov  3 20:01 .gitconfig
drwxr-xr-x  2 anaclsz anaclsz  4096 Sep 24 20:20 .landscape
-rw-------  1 anaclsz anaclsz    20 Dec  2 19:48 .lesshst
drwx------  3 anaclsz anaclsz  4096 Nov 17 20:40 .local
-rw-r--r--  1 anaclsz anaclsz     0 Dec  2 19:45 .motd_shown
-rw-r--r--  1 anaclsz anaclsz   807 Sep 22 21:27 .profile
drwx------  2 anaclsz anaclsz  4096 Nov 11 19:33 .ssh
drwxr-xr-x 20 anaclsz anaclsz  4096 Nov 17 20:20 aulas_rpa_2026
drwxr-xr-x  4 anaclsz anaclsz  4096 Sep 24 21:18 tf-04
drwxr-xr-x  3 anaclsz anaclsz  4096 Sep 27 13:04 tf-05
drwxr-xr-x  4 anaclsz anaclsz  4096 Nov 11 19:58 tf-10
```

![print do ls](p1-5-ls.png)

**Explicação:** O comando lista os arquivos e diretórios da pasta pessoal, incluindo os ocultos. A opção -l mostra detalhes, -a inclui arquivos ocultos e ~ representa a pasta pessoal do usuário.

### 1.6 · `apt-cache depends git`

```text
git
  Depends: libc6
  Depends: libcurl3t64-gnutls
  Depends: libexpat1
  Depends: libpcre2-8-0
  Depends: zlib1g
  Depends: perl
  Depends: liberror-perl
```

![print do apt-cache](p1-6-apt-depends.png)

**Explicação:** O comando mostra as dependências do Git, ou seja, os pacotes necessários para seu funcionamento. Entre elas estão libc6, libcurl3t64-gnutls e zlib1g.
---

## Parte 2 · Permissões na prática

Rode os comandos na ordem e cole a saída de cada `ls -l` e de cada execução.

```bash
mkdir -p ~/tf14 && cd ~/tf14
echo 'echo "deploy ok"' > deploy.sh
ls -l deploy.sh
./deploy.sh
chmod u+x deploy.sh
ls -l deploy.sh
./deploy.sh
chmod 644 deploy.sh
ls -l deploy.sh
chmod 755 deploy.sh
ls -l deploy.sh
chmod 600 deploy.sh
ls -l deploy.sh
```

**Saídas:**

```text
-rw-r--r-- 1 anaclsz anaclsz 17 Dec  2 19:53 deploy.sh
-bash: ./deploy.sh: Permission denied
-rwxr--r-- 1 anaclsz anaclsz 17 Dec  2 19:53 deploy.sh
deploy ok
-rw-r--r-- 1 anaclsz anaclsz 17 Dec  2 19:53 deploy.sh
-rwxr-xr-x 1 anaclsz anaclsz 17 Dec  2 19:53 deploy.sh
-rw------- 1 anaclsz anaclsz 17 Dec  2 19:53 deploy.sh
```

![print das permissões](p2-permissoes.png)

**Explicação:** 

1. A primeira execução apresentou Permission denied porque o arquivo ainda não tinha permissão de execução.
2. O comando chmod u+x adicionou a letra x nas permissões do proprietário, permitindo executar o arquivo.
3. A permissão 644 permite leitura e escrita para o dono e somente leitura para grupo e outros. A 755 permite leitura, escrita e execução para o dono, e leitura e execução para grupo e outros. A 600 permite leitura e escrita somente para o dono. A 644 é comum em arquivos de texto, a 755 em scripts e executáveis, e a 600 em arquivos privados.
4. A chave SSH privada exige permissão 600 para impedir que outros usuários leiam seu conteúdo.

---

## Parte 3 · Gerenciador de pacotes (apt)

Rode os comandos na ordem e cole a saída de cada um (se a saída for muito longa, cole só as
**10 primeiras linhas** e escreva `(...)`).

```bash
sudo apt update && sudo apt upgrade -y
apt show tree
apt-cache depends tree
sudo apt install tree -y
which tree
tree --version
sudo apt remove tree -y
which tree
```

**Saídas:**

```text
Encountered debconf setting for cloud-init-base/datasources.
Setting up cloud-init (26.2-0ubuntu1~26.04.2) ...
Setting up libheif-plugin-aomdec:amd64 (1.21.2-3ubuntu0.7) ...
Setting up libheif1:amd64 (1.21.2-3ubuntu0.7) ...
Setting up glycin-loaders (2.1.5+ds-0ubuntu0.2) ...
Setting up libglycin-2-0:amd64 (2.1.5+ds-0ubuntu0.2) ...
Setting up libheif-plugin-aomenc:amd64 (1.21.2-3ubuntu0.7) ...
Setting up glycin-thumbnailers (2.1.5+ds-0ubuntu0.2) ...
Processing triggers for dbus (1.16.2-2ubuntu4) ...
Processing triggers for libgtk-3-0t64:amd64 (3.24.52-0ubuntu1) ...
(...)

Package: tree
Version: 2.3.1-1
Priority: optional
Section: universe/utils
Origin: Ubuntu
Maintainer: Ubuntu Developers <ubuntu-devel-discuss@lists.ubuntu.com>
Original-Maintainer: Florian Ernst <florian@debian.org>
Bugs: https://bugs.launchpad.net/ubuntu/+filebug
Installed-Size: 125 kB
Depends: libc6 (>= 2.38)
Homepage: http://oldmanprogrammer.net/source.php?dir=projects/tree
(...)

tree
  Depends: libc6

Installing:
  tree

Summary:
  Upgrading: 0, Installing: 1, Removing: 0, Not Upgrading: 6
  Download size: 53.5 kB
  Space needed: 125 kB / 1022 GB available

(...)

/usr/bin/tree

tree v2.3.1 © 1996 - 2026 by Steve Baker, Thomas Moore, Francesc Rocher, Florian Sesser, Kyosuke Tokoro

REMOVING:
  tree

Summary:
  Upgrading: 0, Installing: 0, Removing: 1, Not Upgrading: 6
  Freed space: 125 kB

(...)

/usr/bin/tree

tree v2.3.1 © 1996 - 2026 by Steve Baker, Thomas Moore, Francesc Rocher, Florian Sesser, Kyosuke Tokoro

[Remoção do pacote tree concluída.]

[O segundo which tree não apresentou nenhum caminho, pois o pacote foi removido.]
```

![print do apt](p3-apt.png)

**Explicação:**

1. O comando apt update atualiza a lista de pacotes disponíveis. Já o apt upgrade instala as atualizações dos pacotes. A ordem importa porque primeiro é necessário atualizar a lista para depois instalar as versões mais recentes.
2. Segundo o apt-cache depends, o pacote tree depende de libc6.
3. O binário foi instalado no diretório /usr/bin/tree.
4. Depois da remoção, o segundo which tree não mostrou nenhum caminho, indicando que o executável não está mais instalado.
Observação: após a remoção do pacote, o segundo comando which tree não apresentou saída, pois o executável já não estava instalado.
