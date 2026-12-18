Desafio de Cibersegurança — Força Bruta com Medusa e Kali Linux

Esse repositório é a entrega do desafio final do curso "Santander - Cibersegurança do Zero à Prática" (DIO).

A proposta era simular, num ambiente controlado, ataques de força bruta contra três serviços diferentes (FTP, um formulário de login web e SMB), usando Kali Linux e a ferramenta Medusa, contra máquinas propositalmente vulneráveis (Metasploitable 2 e DVWA), e depois pensar em como se defender desses ataques.

⚠️ Um aviso antes de começar

O próprio desafio diz que é flexível e aceita como entrega "documentar em detalhes o que foi aprendido, com estudos, reflexões e exemplos de código". Foi esse caminho que segui, porque, no meio do curso, meu computador deu problema e fiquei usando um emprestado, sem recursos pra rodar duas máquinas virtuais ao mesmo tempo (Kali + Metasploitable 2).

Por isso, tudo que está aqui (comandos, lógica dos ataques, saídas de exemplo) é baseado no que estudei nas aulas e na documentação oficial das ferramentas — não é uma execução real feita agora. Quando eu tiver acesso a um ambiente com mais recursos (seja um PC melhor ou uma máquina na nuvem), pretendo rodar os testes de verdade e trocar os exemplos por prints e saídas reais, dentro da pasta /images.

O que eu aprendi com esse desafio

Força bruta é uma das técnicas de ataque mais antigas que existem, e mesmo assim continua sendo usada até hoje. O motivo é simples: muita gente ainda usa senha fraca, repetida ou padrão. Entender esse tipo de ataque na prática ajuda a ver os dois lados: como uma ferramenta automatiza milhares de tentativas de login, e por que coisas simples (bloquear a conta depois de algumas tentativas, exigir autenticação em duas etapas) já reduzem bastante o risco.

O que mais me chamou atenção: o que mais ficou na minha cabeça foi perceber o quanto um ataque desses é simples de montar, mesmo sem nenhuma habilidade avançada de programação. Basta uma ferramenta pronta, duas wordlists e um pouco de paciência. Isso deixa bem claro por que senha fraca não é um detalhe bobo: é literalmente a porta mais fácil de abrir. Como também dou aula de programação, esse desafio me fez pensar em como eu mesmo trato autenticação nos sistemas que ensino pros alunos construírem — é um lembrete de que validar login e tratar tentativa errada direito não é "frescura", é parte do trabalho.

Ambiente proposto
Componente	Função
Kali Linux (VM)	Máquina atacante — Medusa, Nmap
Metasploitable 2 (VM)	Alvo vulnerável — FTP, SMB
DVWA	Alvo vulnerável — formulário web de login
VirtualBox, rede Host-Only	Isola o laboratório da rede real

A rede host-only é importante porque garante que os testes fiquem só dentro da rede virtual, sem risco de atingir nada fora dali.

Primeiro passo: reconhecer o alvo
bash
nmap -sV -p- 192.168.56.102

Antes de qualquer ataque, é preciso saber quais portas estão abertas e quais serviços estão rodando. Pular essa etapa é perder tempo e também chama mais atenção (gera tráfego desnecessário).

Cenário 1 — Força bruta em FTP

O Metasploitable 2 deixa o FTP configurado de propósito com falhas, como o usuário msfadmin com senha msfadmin. O FTP também é um protocolo antigo, sem criptografia — as credenciais passam em texto puro pela rede.

bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
-h: IP do alvo
-U / -P: listas de usuários e senhas
-M ftp: módulo de FTP

Saída esperada (exemplo ilustrativo):

ACCOUNT FOUND: [ftp] Host: 192.168.56.102 User: msfadmin Password: msfadmin [SUCCESS]

O que fica de aprendizado: protocolos antigos como o FTP puro deveriam ser trocados por versões mais seguras (SFTP/FTPS), e senha padrão de fábrica nunca deveria continuar ativa.

Cenário 2 — Formulário web (DVWA)

Esse cenário é o que mais se parece com o dia a dia, porque a maioria dos sistemas que uso (sistema da escola, da faculdade, sites em geral) usa login por formulário web, não FTP nem SMB.

bash
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -P wordlists/senhas.txt \
  -M web-form \
  -m FORM:"/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"

Diferente do FTP, aqui não existe um código de erro padrão — cada site responde de um jeito quando o login falha. Por isso, antes de atacar, é preciso olhar a requisição que o formulário manda (dá pra ver pelo navegador, na parte de rede/DevTools), entender o nome certo de cada campo, e ver se existe um token de segurança (CSRF). Se tiver, esse ataque simples já não funciona mais.

Saída esperada (exemplo ilustrativo):

ACCOUNT FOUND: [web-form] Host: 192.168.56.102 User: admin Password: password [SUCCESS]

O que isso me fez pensar: depois desse cenário passei a reparar bem mais em detalhes de login nos sites que uso no dia a dia — se aparece CAPTCHA, se o sistema avisa "muitas tentativas, tente novamente mais tarde", esse tipo de coisa. Muita gente nem percebe que isso está ali fazendo um trabalho de defesa. E também me fez enxergar diferente a parte de autenticação quando estou montando algum sistema nas minhas aulas: não dá pra tratar login só como "se usuário e senha batem, libera", tem que pensar em quantas tentativas, em que tempo, e como registrar isso.

Cenário 3 — SMB com enumeração de usuários (password spraying)

Diferente da força bruta clássica (um usuário, várias senhas), o password spraying testa poucas senhas comuns contra muitos usuários, o que evita travar qualquer conta.

bash
# Etapa 1: descobrir usuários
enum4linux -U 192.168.56.102

# Etapa 2: testar a mesma senha em todos os usuários
medusa -h 192.168.56.102 -U wordlists/usuarios.txt -p "123456" -M smbnt

O detalhe mais interessante aqui: em configurações antigas e mal feitas do SMB, dá pra listar os usuários sem nenhuma senha, só com uma sessão anônima. Ou seja, antes mesmo de tentar adivinhar senha, já existe uma falha — deixar qualquer pessoa ver quem são os usuários do sistema.

Saída esperada (exemplo ilustrativo):

ACCOUNT FOUND: [smbnt] Host: 192.168.56.102 User: msfadmin Password: 123456 [SUCCESS]

O que fica de aprendizado: bloquear sessões anônimas no SMB e desativar versões antigas do protocolo (SMBv1) já tira boa parte do risco.

Wordlists usadas

Disponíveis na pasta /wordlists:

usuarios.txt — nomes de usuário comuns (admin, root, msfadmin, guest...)
senhas.txt — senhas fracas típicas (123456, password, admin...)

Numa auditoria de verdade, listas maiores como a rockyou.txt (que já vem no Kali, em /usr/share/wordlists/) costumam ser usadas.

Como se defender (mitigação)
Vulnerabilidade explorada	Como mitigar
Senhas fracas ou padrão	Política de senha forte + troca obrigatória das senhas padrão
Sem limite de tentativas	Bloqueio temporário de conta depois de algumas tentativas erradas
Sem CAPTCHA no login web	Adicionar CAPTCHA/reCAPTCHA
Sem autenticação em duas etapas	Exigir MFA, principalmente pra contas administrativas
Serviços antigos expostos (FTP, SMBv1)	Desativar o que não é essencial; usar SFTP/FTPS no lugar do FTP puro
Sem monitoramento	Configurar alertas pra múltiplas tentativas de login falhas
Enumeração de usuários via SMB	Bloquear sessões anônimas no SMB

Um resumo do que entendi sobre isso: nenhuma proteção sozinha resolve o problema todo. A segurança de verdade vem da soma de várias camadas — cada uma pensando que a anterior pode falhar. Esse conceito se chama defesa em profundidade.

Alternativas pra quem não tem recursos de VM

Deixo aqui pra lembrar depois, caso alguém esteja na mesma situação que eu:

Oracle Cloud Free Tier: VMs gratuitas "pra sempre", dá pra montar Kali + Metasploitable 2 remotamente
Google Cloud / AWS Free Tier: créditos iniciais que cobrem um laboratório temporário
TryHackMe ou Hack The Box: já oferecem Kali direto pelo navegador
GitHub Codespaces: serve pra testar scripts e wordlists, mas não roda VirtualBox
Conclusão

Esse desafio me ajudou a sair só da teoria e entender na prática como uma ferramenta como o Medusa automatiza um ataque de força bruta, e por que pequenos detalhes de configuração (um CAPTCHA, um limite de tentativas, uma sessão anônima desativada) fazem tanta diferença na segurança de um sistema.

O principal aprendizado que levo desse desafio: segurança não é um recurso extra que se adiciona depois, é parte do projeto desde o começo. Um sistema "funcionar" não é a mesma coisa que um sistema "estar seguro", e esse desafio deixou isso bem concreto pra mim — não só como professor passando isso pra frente nas aulas, mas pensando nos próprios sistemas que ajudo a montar no dia a dia.

Referências
Documentação oficial do Medusa: http://www.foofus.net/jmk/medusa/medusa.html
Kali Linux: https://www.kali.org
DVWA: http://www.dvwa.co.uk/
Nmap: https://nmap.org/book/
