<img align="middle" hspace="100" src="https://www.corpsolution.com.br/wp-content/uploads/2018/02/infraestrutura.png">

## Infraestrutura

Para tornar possível a realização do trabalho foi necessário definir e implementar uma infraestrutura capaz de gerenciar toda a caixa comportamental visando melhor performance e estruturando um acesso remoto  via **Secure Shell** (SSH). 

<img align="middle" hspace="50" src="https://www.ssh.com/s/how-does-ssh-protocol-work-920x272-SWKuhzNV.png">

Para desenvolvimento optou-se por utilizar o microcomputador Raspberry PI 3 - Módulo B (detalhes em [Raspberry]). Utilizamos o sistema operacional **Linux** ([Ubuntu MATE 16.04 LTS]), a proposta do Linux é oferecer um sistema que qualquer pessoa possa utilizar sem dificuldades, independentemente de nacionalidade, nível de conhecimento ou limitações físicas. O sistema é constituído principalmente por software livre e deve também isento de qualquer taxa. Esta escolha foi realizada por possibilitar uma variedade de recursos para que seja possível desacoplar a caixa do sistema disponibilizado pelo fabricante.

<img align="left" hspace="47" src="https://cdn.iconscout.com/icon/free/png-256/raspberry-pi-4-599381.png">
<img align="right" hspace="32" src="http://vectorlogofree.com/wp-content/uploads/2014/08/37737-linux-penguin-icon-vector-icon-vector-eps.png">

Foram utilizados os seguintes sistemas no trabalho:
* **Docker** para visualização todos os box's. Docker é uma tecnologia de software que fornece contêineres, promovido pela empresa Docker, Inc. O Docker fornece uma camada adicional de abstração e automação de virtualização de nível de sistema operacional no Windows e no Linux. Docker usa as características de isolamento de recurso do núcleo do Linux como cgroups e espaços de nomes do núcleo, e um sistema de arquivos com recursos de união, como OverlayFS e outros para permitir "contêineres" independentes para executar dentro de uma única instância Linux, evitando a sobrecarga de iniciar e manter máquinas virtuais (VMs). 
* **SSH** para trabalhar de forma remota, o SSH um protocolo de rede criptográfico para operação de serviços de rede de forma segura sobre uma rede insegura. O melhor exemplo de aplicação conhecido é para login remoto de usuários a sistemas de computadores.
* **Python**, toda a parte de software foi desenvolvida utilizando a linguagem Python, que é uma linguagem de programação de alto nível, interpretada, de script, imperativa, orientada a objetos, funcional, de tipagem dinâmica e forte.
* **Github**, com o intuito de desenvolver um software aberto e integrar a equipe de maneira mais fácil e prática, decidimos utilizar o Github. GitHub é uma plataforma de hospedagem de código-fonte com controle de versão usando o Git. Ele permite que programadores, utilitários ou qualquer usuário cadastrado na plataforma contribuam em projetos privados e/ou Open Source de qualquer lugar do mundo

<img align="left" hspace="47" src="https://raw.githubusercontent.com/NLDev/GitHub-Commit-Streak/master/.img/git.png">
<img align="right" hspace="32" src="https://codeverdict.files.wordpress.com/2017/04/cropped-black-white-metro-python-icon.png">


## Como acessar o nosso SSH?
* IP: 10.1.1.189
* Port: 22
* Username: ramonhypolito
* Password: **Entre em contato com a equipe de desenvolvimento**

## Links Úteis
- [Git]
- [Github] 
- [Python]
- [Docker]
- [SSH]
- [Ubuntu MATE 16.04 LTS]


<!-- Links -->
[Python 3.7]: https://www.python.org/downloads/
[Git]: https://git-scm.com/
[Github]: https://github.com
[repositório soinho]: https://github.com/tuliofalmeida/Caixa-Comportamental
[Wiki]: https://github.com/tuliofalmeida/Caixa-Comportamental/wiki
[Configurar um *remote* para o *fork*]: https://help.github.com/en/articles/configuring-a-remote-for-a-fork
[Sincronizar o fork]: https://help.github.com/en/articles/syncing-a-fork
[Relizar push (Remotes e forks)]: https://help.github.com/en/articles/pushing-commits-to-a-remote-repository
[Quadro tarefas do projeto]: https://github.com/tuliofalmeida/Caixa-Comportamental/projects/1
[Issues do projeto]: https://github.com/tuliofalmeida/Caixa-Comportamental/issues
[Git - guia prático]: https://rogerdudler.github.io/git-guide/index.pt_BR.html
[VSCode]: https://code.visualstudio.com/
[Git + VSCode]: https://code.visualstudio.com/docs/editor/versioncontrol
[Python]: https://www.python.org/
[Raspberry]: https://github.com/tuliofalmeida/Caixa-Comportamental/wiki/Hardware
[Docker]: https://www.docker.com/
[SSH]: https://www.ssh.com/
[Ubuntu MATE 16.04 LTS]: https://ubuntu-mate.org/blog/ubuntu-mate-xenial-final-release/