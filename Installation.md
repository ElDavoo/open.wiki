1. Configure the system.

`cd open/nlw/`
`./configure --socialtext-open 1 --hostname=example.com --server-admin you@example.com --support-address suppyou@example.com`

Please replace the hostname and address when appropriate.

2. Allow user access
sudo nano /etc/postgresql/11/main/pg_hba.conf
local   template1   nlw                      trust
local   NLW         nlw                      trust

Note that these lines must come _before_ this line in the standard Debian
pg_hba.conf:

    local   all         all                      ident sameuser

3. Create postgres databases
sudo -u postgres createuser nlw
sudo -u postgres createdb -O nlw NLW
sudo -u postgres createdb -O template1 template1
sudo -u postgres createuser test
sudo -u postgres createdb -O test NLW_test_testing

4. Restart postgresql
sudo systemctl restart postgresql


`make`

3. TODO

Look, ma! Many guides!
[1](https://web.archive.org/web/20210428190929/https://saturn.ffzg.hr/rot13/index.cgi?socialtext_open_wiki_install)
[2](https://web.archive.org/web/20080411225128/http://www.socialtext.net/open/index.cgi?socialtext_open_install_guide_for_ubuntu_6_06)
[3](https://web.archive.org/web/20090628103157/http://datenzoo.de/pub/install-opentext.txt)  
