# Projecte 3 · Sprint 1 · Implantar Nextcloud

Implantació d'Aplicacions Web · 2n ASIX

Alumne: Oscar Bravo Villada

En aquest Sprint he implantat Nextcloud 35.0.3 sobre la mateixa instància EC2 de PorçonsTech dels projectes anteriors (Ubuntu Server 24.04, Apache, PHP, MariaDB i HTTPS amb certificat autofirmat). No he creat cap servidor nou ni he tocat WordPress, que continua a /var/www/html/wordpress. Nextcloud s'ha instal·lat de manera independent a /var/www/nextcloud i és accessible a https://3.223.239.190/nextcloud.

Les captures estan a la carpeta imatges/ i la configuració d'Apache a conf/.

---

## 1. Abans de començar

| Plataforma | Funció principal | On s'allotgen les dades? | Avantatge principal |
|---|---|---|---|
| Nextcloud | Guardar i compartir fitxers i treballar en equip | Al servidor propi de l'empresa | Control total sobre les dades |
| Google Workspace | Ofimàtica i correu al núvol (Drive, Docs, Gmail) | Als servidors de Google | Fàcil d'utilitzar i sense manteniment |
| Microsoft 365 | Ofimàtica Office i col·laboració (OneDrive, Teams) | Als servidors de Microsoft | Integració amb Office |

Per què pot interessar a una empresa una plataforma col·laborativa pròpia?

Perquè les dades es queden a la infraestructura de l'empresa i és ella qui decideix qui hi accedeix. Així és més fàcil complir el RGPD, no depens d'un proveïdor extern ni dels seus canvis de preus o condicions, i pots adaptar la plataforma a les teues necessitats. A canvi, l'has de mantenir i actualitzar tu.

---

## 2. Comprovar el servidor

M'he connectat per SSH a la instància i he comprovat les versions i els serveis:

- apache2 -v: Apache 2.4.58 (Ubuntu)
- php -v: PHP 8.3.6
- mysql --version: MariaDB 10.11.14
- systemctl status apache2: active (running)
- systemctl status mariadb: active (running)

El meu servidor té MariaDB en lloc de MySQL. És compatible i Nextcloud el suporta, però alguns fitxers i variables canvien de nom respecte a l'enunciat.

---

## 3. Preparar PHP

He actualitzat els repositoris amb sudo apt update i he instal·lat els mòduls php-curl, php-gd, php-mbstring, php-intl, php-gmp, php-xml, php-imagick, php-zip i unzip. Després he reiniciat Apache i continua funcionant.

També he pujat el límit de memòria de PHP a 512 MB, que és el que recomana Nextcloud.

---

## 4. Crear la base de dades

Com que tinc MariaDB, la configuració no està a /etc/mysql/mysql.conf.d/mysqld.cnf sinó a /etc/mysql/mariadb.conf.d/50-server.cnf. Dins de la secció [mysqld] he afegit aquestes dues línies:

- transaction_isolation = READ-COMMITTED
- binlog_format = ROW

He reiniciat MariaDB i he comprovat que la configuració s'ha aplicat. En MariaDB 10.11 la variable es diu tx_isolation:

- SELECT @@tx_isolation; dona READ-COMMITTED
- SHOW VARIABLES LIKE 'binlog_format'; dona ROW

Després he creat:

- La base de dades nextcloud, amb el joc de caràcters utf8mb4 i la col·lació utf8mb4_general_ci.
- L'usuari nextcloud_user@localhost, amb una contrasenya pròpia.
- Els permisos: ALL PRIVILEGES només sobre nextcloud.*, i després FLUSH PRIVILEGES.

He comprovat amb SHOW GRANTS que l'usuari només té permisos sobre la base de dades nextcloud.

Per què un usuari específic i no root?

Pel principi de mínim privilegi. La contrasenya de la base de dades queda guardada al fitxer config.php de Nextcloud. Si algú la trobara, amb nextcloud_user només podria accedir a la base de dades de Nextcloud, però no a la de WordPress ni a la resta del servidor. Amb root tindria el control de tot.

---

## 5. Descarregar Nextcloud

Des de /tmp he descarregat l'última versió amb wget, l'he descomprimida amb unzip i he mogut la carpeta nextcloud a /var/www/nextcloud.

---

## 6. Configurar els permisos

- He fet propietari de /var/www/nextcloud l'usuari www-data, que és el que utilitza Apache.
- He creat la carpeta de dades /var/nextcloud-data, també amb propietari www-data i permisos 750.

Per què els fitxers dels usuaris fora del directori públic?

Tot el que hi ha dins de /var/www el pot servir Apache. Si les dades estigueren dins i hi haguera un error de configuració, algú podria descarregar documents dels usuaris directament amb una URL. A /var/nextcloud-data Apache no hi publica res: només s'hi accedeix a través de Nextcloud, que comprova qui és l'usuari i quins permisos té. A més, amb els permisos 750 cap altre usuari del sistema pot llegir-les.

---

## 7. Configurar Apache

He creat el fitxer /etc/apache2/sites-available/nextcloud.conf (en tens una còpia a conf/nextcloud.conf). Fa tres coses:

- Crea l'Alias /nextcloud, que apunta a /var/www/nextcloud.
- Permet l'accés a la carpeta i activa AllowOverride All, perquè Nextcloud puga utilitzar el seu .htaccess.
- Desactiva el WebDAV d'Apache (Dav off), perquè Nextcloud ja porta el seu.

Després he activat el lloc amb a2ensite nextcloud.conf i els mòduls rewrite, headers, env, dir i mime. La comprovació amb apache2ctl configtest ha donat Syntax OK i he reiniciat Apache.

Com que he utilitzat un Alias i no un VirtualHost nou, Nextcloud funciona dins dels VirtualHost que ja tenia: el del port 80, que redirigeix a HTTPS, i el del 443, amb el mateix certificat del Sprint 5.

---

## 8 i 9. Completar la instal·lació

He completat la instal·lació amb occ, l'eina de línia d'ordres de Nextcloud, que demana les mateixes dades que l'assistent web:

- Compte administrador: admin_porconstech, amb una contrasenya segura.
- Carpeta de dades: /var/nextcloud-data.
- Base de dades: MySQL/MariaDB, usuari nextcloud_user, base de dades nextcloud, servidor localhost.

Com que no tinc domini, accedisc per la IP elàstica. L'he afegida als dominis de confiança de Nextcloud (trusted_domains).

La comprovació amb occ status diu que està instal·lat (installed: true) i que la versió és la 35.0.3.

---

## 10. Comprovació inicial

Amb l'usuari admin_porconstech he comprovat que:

- Puc iniciar sessió.
- Veig l'apartat de fitxers.
- Puc crear una carpeta (he creat Prova).
- Puc pujar un fitxer (he pujat prova.txt dins de Prova).
- Puc tancar sessió i tornar a entrar.

---

## 11. Usuaris i grup

He creat:

- Els usuaris anna, marc i laura.
- El grup projectes, amb anna i marc. Laura queda fora del grup.

Ara existeixen els comptes admin_porconstech, anna, marc i laura.

---

## 12. Espai compartit

Amb l'usuari anna he creat la carpeta Projecte PorçonsTech i, dins, el fitxer necessitats.txt amb el text "Necessitats inicials del projecte PorçonsTech."

L'he compartida amb el grup projectes amb permís per a editar (llegir, modificar, crear i eliminar).

---

## 13. Treball cooperatiu

Amb l'usuari marc he comprovat que:

- Veu la carpeta Projecte PorçonsTech, compartida per Anna.
- Pot obrir necessitats.txt i llegir-lo.
- Pot afegir fitxers: ha creat proposta-marc.txt dins de la carpeta.

Després, tornant a entrar com anna, veig el fitxer proposta-marc.txt que ha creat Marc. Per tant, els dos treballen sobre la mateixa carpeta.

---

## 14. Permisos de Laura

Des d'anna he compartit Projecte PorçonsTech amb laura amb només permís de lectura. Amb l'usuari laura he comprovat que:

- Pot veure el contingut: veu necessitats.txt i proposta-marc.txt.
- Pot obrir els fitxers.
- No pot modificar-los: el servidor ho denega.
- No pot eliminar-los: el servidor ho denega.
- No pot afegir fitxers nous: el servidor ho denega i no li apareix el botó + Nou.

Després dels intents, necessitats.txt continua tenint el text original.

Quina diferència hi ha entre Marc i Laura i per què és útil?

Marc, com a membre del grup projectes, pot llegir, modificar, crear i eliminar fitxers. Laura només pot consultar-los. En una empresa això permet donar a cada persona només l'accés que necessita per a la seua feina: qui treballa en el projecte pot editar, i qui només ha d'estar informat pot llegir sense risc d'esborrar o canviar res per error.

---

## 15. HTTPS

L'adreça del navegador comença per https:// (https://3.223.239.190/nextcloud). Si entre per http://, Apache em redirigeix a HTTPS. El navegador marca "No segur" perquè el certificat és autofirmat (el mateix del Sprint 5), però la connexió va xifrada.

Per què és especialment important HTTPS aquí?

Perquè per la connexió viatgen noms d'usuari, contrasenyes, sessions i documents interns de l'empresa. Sense HTTPS anirien en text pla i qualsevol que interceptara el trànsit (per exemple en una Wi-Fi pública) podria llegir-los o robar la sessió. Amb HTTPS van xifrats.

---

## 16. WordPress continua funcionant

- https://3.223.239.190/wordpress/ continua mostrant el portal de PorçonsTech.
- https://3.223.239.190/nextcloud mostra Nextcloud.

El meu WordPress està a la subcarpeta /wordpress perquè a l'arrel /var/www/html ja tenia l'aplicació PHP del Sprint 4.

Arquitectura final: Internet, per HTTPS, arriba a Apache. Apache envia /wordpress a WordPress i /nextcloud a Nextcloud. Les dues aplicacions utilitzen MariaDB, però cadascuna té la seua carpeta, la seua configuració, la seua base de dades i el seu usuari. Els fitxers dels usuaris de Nextcloud es guarden a /var/nextcloud-data.

---

## 17. Evidències

### E1. Nextcloud accessible

Pàgina d'inici de sessió a https://3.223.239.190/nextcloud:

![E1a Nextcloud accessible](imatges/e1a-nextcloud-login.png)

Sessió iniciada amb admin_porconstech, amb la carpeta Prova creada:

![E1b Fitxers de l'administrador](imatges/e1b-admin-fitxers.png)

### E2. Usuaris creats

Els quatre comptes: admin_porconstech (grup admin), anna i marc (grup projectes) i laura (sense grup):

![E2 Usuaris](imatges/e2-usuaris.png)

### E3. Grup projectes

El grup projectes amb Anna i Marc:

![E3 Grup projectes](imatges/e3-grup-projectes.png)

### E4. Carpeta Projecte PorçonsTech

La carpeta als fitxers d'Anna, marcada com a compartida:

![E4a Carpeta d'Anna](imatges/e4a-anna-carpeta.png)

Contingut de la carpeta, amb necessitats.txt i el fitxer de Marc:

![E4b Contingut](imatges/e4b-anna-contingut.png)

Apartat "Compartit amb altres" d'Anna:

![E4c Comparticions](imatges/e4c-anna-comparticions.png)

### E5. Accés de Marc

Marc veu la carpeta compartida i els dos fitxers, i té el botó + Nou per a crear-ne:

![E5 Marc](imatges/e5-marc.png)

### E6. Accés limitat de Laura

Laura veu els mateixos fitxers, però no té el botó + Nou perquè només té permís de lectura:

![E6 Laura](imatges/e6-laura.png)

### E7. Connexió HTTPS

En totes les captures es veu la barra d'adreces amb https://3.223.239.190/... i l'avís "No segur" del certificat autofirmat. Per exemple, a E1a, E5 i E6.

### E8. WordPress continua funcionant

![E8 WordPress](imatges/e8-wordpress.png)

---

## 18. Preguntes finals

1. Quina funció té Apache en aquesta infraestructura?

És el servidor web: rep les peticions HTTPS, s'encarrega del xifratge i, segons la ruta, envia la petició a WordPress (/wordpress) o a Nextcloud (/nextcloud), executant-ne el codi PHP.

2. Per què Nextcloud necessita MySQL?

Perquè hi guarda tota la informació de l'aplicació: usuaris, grups, comparticions, permisos, la informació dels fitxers i la configuració. Els fitxers en si es guarden a /var/nextcloud-data.

3. Per què utilitzem un usuari de MySQL específic per a Nextcloud?

Per seguretat (mínim privilegi): nextcloud_user només pot accedir a la base de dades nextcloud. Si es comprometera Nextcloud, no afectaria WordPress ni la resta de MariaDB.

4. Quina diferència existeix entre els permisos de Marc i Laura?

Marc pot llegir, modificar, crear i eliminar fitxers de la carpeta. Laura només pot veure'ls i obrir-los.

5. Quin avantatge aporta HTTPS en aquesta plataforma?

Xifra la comunicació, de manera que les contrasenyes, les sessions i els documents no es poden llegir ni modificar si algú intercepta el trànsit.

6. Quin avantatge pot tindre per a PorçonsTech una plataforma pròpia com Nextcloud?

Les dades es queden als seus servidors i decideix qui hi accedeix, no depén d'empreses externes, és programari lliure sense cost de llicències i el pot integrar amb la infraestructura que ja té.

---

## Checklist final

- WordPress continua funcionant.
- Nextcloud és accessible.
- Nextcloud utilitza HTTPS.
- La base de dades funciona.
- He creat els tres usuaris.
- He creat el grup projectes.
- Anna i Marc poden treballar de manera cooperativa.
- Laura té permisos limitats.
- He comprovat els accessos amb cada usuari.
- He documentat les evidències.
- He contestat les preguntes finals.
