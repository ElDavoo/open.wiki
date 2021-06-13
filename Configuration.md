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

5. Well done, you can continue to the [installation guide.](https://github.com/ElDavoo/open/wiki/Configuration)
