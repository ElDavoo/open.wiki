1. Configure the system.  

`cd open/nlw/`  
`ST_SRC_BASE=../../ ./configure --socialtext-open 1 --hostname=example.com --server-admin you@example.com --support-address suppyou@example.com`  

Please replace the hostname and address when appropriate. I also advise you to set ST_SRC_DIR to an absolute path.  

2. Allow user access

`sudo nano /etc/postgresql/11/main/pg_hba.conf`  
Add:  
`local   template1   nlw                      trust`  
`local   NLW         nlw                      trust`  
` `  
Before everything else in the file  

3. Create postgres databases  
`sudo -u postgres createuser --superuser --createdb --no-createrole nlw`  
`sudo -u postgres psql template1 -c 'CREATE LANGUAGE plpgsql'`  
`sudo -u postgres createdb -O nlw NLW`  
`sudo -u postgres createuser test`  
`sudo -u postgres createdb -O test NLW_test_testing`  
` `   

4. Restart postgresql  
`sudo systemctl restart postgresql`  


`make`

3. TODO

Look, ma! Many guides!
[1](https://web.archive.org/web/20210428190929/https://saturn.ffzg.hr/rot13/index.cgi?socialtext_open_wiki_install)
[2](https://web.archive.org/web/20080411225128/http://www.socialtext.net/open/index.cgi?socialtext_open_install_guide_for_ubuntu_6_06)
[3](https://web.archive.org/web/20090628103157/http://datenzoo.de/pub/install-opentext.txt)  
