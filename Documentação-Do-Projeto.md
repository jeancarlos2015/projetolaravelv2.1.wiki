<h3>PROJETO REPOSITÓRIO VERSÃO 1</h3>
<p>Nesta versão o controle de versionamento é feito no lado do servidor, mas no momento isto está sendo estudado pois o versionamento dos projetos ficarem do lado do servidor como o usuário vai interagir com o projeto no versionamento do mesmo, portanto isto está sendo estudado.
</p>



<h3>PROJETO REPOSITÓRIO VERSÃO 2</h3>
<p>Nesta versão estará sendo feita um módulo de controle de versionamento no lado do cliente.</p>

<h3>Aplicações</h3>
<li><a href="http://projetolaravel20.herokuapp.com/login">Versão 1 - Controle de versão no lado do servidor</a>
</li>
<p><a href="https://travis-ci.org/jeancarlos2015/projetolaravelv2.0" rel="nofollow"><img src="https://travis-ci.org/jeancarlos2015/projetolaravelv2.0.svg?branch=master" alt="Build Status" data-canonical-src="https://travis-ci.org/jeancarlos2015/projetolaravelv2.0.svg?branch=master" style="max-width:100%;"></a></p>

<li><a href="http://projetolaravel21.herokuapp.com/login">Versão 2 - Controle de versão no lado do cliente</a>
</li>

<p><a href="https://travis-ci.org/jeancarlos2015/projetolaravelv2.1" rel="nofollow"><img src="https://travis-ci.org/jeancarlos2015/projetolaravelv2.1.svg?branch=master" alt="Build Status" data-canonical-src="https://travis-ci.org/jeancarlos2015/projetolaravelv2.1.svg?branch=master" style="max-width:100%;"></a></p>




<h1>Programas Necessários e Úteis</h1>
<ul>
    <li><a href="https://laravel.com/docs/5.6/homestead">Homestead</a></li>
    <li><a href="https://laravel.com/docs/5.6">Laravel 5.6</a></li>
    <li><a href="https://www.virtualbox.org/">VirtualBox</a></li>
    <li><a href="https://www.vagrantup.com/">Vagrant</a></li>
    <li><a href="https://git-scm.com/">Git Bash</a></li>
    <li><a href="https://notepad-plus-plus.org/download/v7.5.6.html">Notepad++</a></li>
    <li><a href="https://www.jetbrains.com/phpstorm/">IDE PHPStorm</a></li>
    <li><a href="https://nodejs.org/en/download/">Node.js</a></li>
</ul>
<h1>Configuração de Ambiente</h1>
<p><strong>Gerar Chave Homestead</strong><br>
    <code>ssh-keygen -t rsa -C "teste@teste.com.br"</code>
</p>

<p><strong>Instalar os Plugins do Vagrant para Adcionar automaticamente os Host's do Windows.</strong><br>
    <code>vagrant plugin install vagrant-hostsupdater</code><br>
    <code>vagrant plugin update vagrant-hostsupdater</code>
</p>

<p><strong>Dar Permissão da Pasta do Windows</strong><br>
    <code>C:\Windows\System32\drivers\etc</code>
</p>

<p><strong>Iniciar Vagrant</strong><br>
    <code>vagrant up</code>
</p>

<p><strong>Depois que seu Vagrant Uma vez que o site foi adicionado, execute o comando do seu diretório
    Homestead.</strong><br>
    <code>vagrant reload --provision</code>
</p>

<h1>Instalação do Oracle no PHP 7.2 dentro do Homestead</h1>
<p><code>vagrant ssh</code><br>
    <code>sudo apt-get update</code><br>
    <code>sudo apt-get install php7.2-dev build-essential php-pear libaio1 alien</code><br>
    <code>sudo chmod -R 777 Code</code> <em>opcional</em><br>
    <code>sudo alien Code/area-restrita/extras/oracle-instantclient-basic-10.2.0.4-1.x86_64.rpm</code><br>
    <code>sudo alien Code/area-restrita/extras/oracle-instantclient-devel-10.2.0.4-1.x86_64.rpm</code><br>
    <code>sudo dpkg -i oracle-instantclient-basic_10.2.0.4-2_amd64.deb</code><br>
    <code>sudo dpkg -i oracle-instantclient-devel_10.2.0.4-2_amd64.deb</code><br>
    <code>sudo pecl install oci8</code></p>

<p>Adcionar extensão do Oracle <code>extension=oci8.so;</code> ao arquivo PHP.ini<br>
    <code>sudo nano /etc/php/7.2/cli/php.ini</code><br>
    <code>sudo nano /etc/php/7.2/fpm/php.ini</code><br>
    <code>Ctrl+x</code> Para Salvar</p>

<p>Agora temos que reiniciar o Homestead
    <code>exit</code> Para Sair<br>
    <code>vagrant reload --provision</code> para Reiniciar todas aplicações</p>


<h1>Configurar Projeto</h1>
<p></p>


<h1>Configuração da Ferramenta para Gerar PDF</h1>
<p>Dentro da Pasta do Projeto executar os comandos abaixo:<br>
    <code>sudo cp vendor/h4cc/wkhtmltoimage-amd64/bin/wkhtmltoimage-amd64 /usr/local/bin/</code><br>
    <code>sudo cp vendor/h4cc/wkhtmltopdf-amd64/bin/wkhtmltopdf-amd64 /usr/local/bin/</code><br>
    <code>sudo chmod +x /usr/local/bin/wkhtmltoimage-amd64</code><br>
    <code>sudo chmod +x /usr/local/bin/wkhtmltopdf-amd64</code><br>
</p>


<h1>Instalar NPM(Node.js) no Windows</h1>
<p>Dentro da Pasta do Projeto executar os comandos abaixo:<br>
    <code>npm install --no-bin-links</code><br>
    <code>npm rebuild node-sass --no-bin-links</code><br>
    <code>npm i -g npm</code><br>
    <code>npm run dev</code><br>
    <code>npm run watch</code><br>
</p>
<h1>Configuração do ambiente de deploy heroku</h1>
<p>Criar o Procfile com este conteúdo:</p>
<code>web: vendor/bin/heroku-php-apache2 public/<code>

<h3>Configurar as variáveis de ambiente do ambiente de deploy:</h3>

<code>heroku config:set APP_KEY=key</code>
<br>
<code>heroku config:set APP_DEBUG=true</code>
<br>
<code>heroku config:set DB_CONNECTION=pgsql</code>
<br>
<code>heroku config:set DB_HOST=host</code>
<br>
<code>heroku config:set DB_PORT=5432</code>
<br>
<code>heroku config:set DB_DATABASE=database</code>
<br>
<code>heroku config:set DB_USERNAME=user</code>
<br>
<code>heroku config:set DB_PASSWORD=password</code>
<br>

<h1>Erros e Soluções do Projeto</h1>
<p>
<code>Erro: "The only supported ciphers are AES-128-CBC and AES-256-CBC with the correct key lengths" </code>
<br>
<code>Solução: "php artisan key:generate" </code>
<br>
<code>Descrição: O erro acontece quando a chave ultrapassa o tamanho de 32 caracteres</code>
<br>
<br>
<code> Erro: "could not find driver (SQL: select * from "users" where "email" = user@user.com.br limit 1)"</code>
<br>
<code>Solução: Acessar o vagrant, entrar na pasta raiz do projeto e executar o seguinte comando: "php artisan migrate"</code>
<br>
</p>