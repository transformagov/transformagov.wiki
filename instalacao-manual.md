# Subindo a plataforma manualmente

Caso o desenvolvedor não queira utilizar Docker, é possível subir a plataforma manualmente. A configuração manual
não foi devidamente testada, então é possível que algumas adaptações (e correções) tenham que ser feitas.
Lembrando que todas as dependências listadas aqui são para sistemas Debian-like.

## Server

O servidor utiliza as seguintes dependências:

	- php7.3
	- php-fpm
	- php-pgsql
	- php-mbstring 
	- php-curl 
	- php7.3-mysql 
	- nginx 
	- sendmail

### Nginx

A instância do nginx que rodará no servidor é controlada pelo arquivo `transforma.conf`.
O desenvolvedor precisa move-lo para `/etc/nginx/conf.d/`. Esse arquivo aponta para diretórios
que provavelmente não irão existir no ambiente, logo, adaptações terão que ser feitas para que
o nginx encontre os arquivos estáticos e scripts do php no ambiente.

### Variáveis de ambiente

É necessário a configuração de algumas variáveis de ambiente, essas estão listadas no arquivo ".env" na raiz do projeto.

#### Para o envio de e-mails
- ENV_SMTP_HOST: Host que será utilizado para o envio de emails, exemplo: smtp.mailgun.org
- ENV_SMTP_PORT: Porta utilizada para o envio de email, exemplo: 587
- ENV_SMTP_USER: Usuário utilizado para o envio do email(depende do host escolhido)
- ENV_SMTP_PASS: Senha do usuário em ENV_SMTP_USER

#### Formulaŕio de contato do transforma
O sistema precisa de um e-mail que irá receber os dados do formulário de contato.
- ENV_CONTACT_EMAIL: E-Mail que irá receber os dados do formulário de contato.

#### Para o correto funcionamento do horário do sistema e banco de dados:
Para que os horários funcionem corretamente tanto no PHP quanto banco de dados, é necessário setar a variável de ambiente TZ e disponibilizar o acesso a essa tanto no PHP quando no banco de dados. Por padrão ela já vem setada como "America/Sao_Paulo" nos arquivos ".env"(php) e "docker-compose.yml"(mysql).

- TZ: Time zone que será utilizada pelo sistema e pelo banco de dados, exemplo: America/Sao_Paulo

### Banco de dados

O desenvolvedor pode subir o banco mariadb, ou postgres/mysql, e apontar o servidor php para ele.
Essa configuração é feita no arquivo `application/config/database.php`. O restore dos arquivos sql
deve funcionar tanto para o postgresql, mysql e mariadb. Os arquivos sql com o schema do banco e
os dados iniciais estão na pasta `db`. Vale ressaltar que o php depende de um conector, para conseguir
acessar o banco. No caso do mariadb estamos usando a dependência `php7.3-mysql`. Para outros bancos esse
conector deverá ser adaptado.

Lembre-se de setar o time zone do banco dados(TZ) como descrito na seção de Variáveis de ambiente, mesmo sem a utilização do docker, o banco precisa saber qual a time zone correta a ser utilizada. 

### Executando o php

Existe um script chamado `run.sh`, no repositório. Ele executa tarefas como iniciar o nginx e o php-fpm.
Após instalar as dependências, realizar a configuração do banco e do nginx, o desenvolvedor pode reutilizar
esse script para subir a aplicação. Lembrando que, subindo manualmente, a aplicação irá responder na porta 80.
Isso pode ser alterado no arquivo de configuração do nginx.

# Pasta de uploads

De acordo com a [documentação do Codeigniter 3](https://codeigniter.com/userguide3/libraries/file_uploading.html#the-upload-directory), a pasta de uploads de arquivos precisa ter a sua permissão em 777.
Então, estando na raiz do projeto execute o seguinte comando:
```bash
chmod 777 anexos
```
