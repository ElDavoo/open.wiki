1) `make`  
2) Delete existing user accounts (DANGER)  
`alias dua="sudo -u postgres psql -d NLW -c 'DELETE FROM \"Account\";'"`  
3) As root, `ST_CURRENT=/home/socialtext/socialtext/ make install`  
Run it FOUR TIMES. It will fail three times.  

Look, ma! Many guides!
[1](https://web.archive.org/web/20210428190929/https://saturn.ffzg.hr/rot13/index.cgi?socialtext_open_wiki_install)
[2](https://web.archive.org/web/20080411225128/http://www.socialtext.net/open/index.cgi?socialtext_open_install_guide_for_ubuntu_6_06)
[3](https://web.archive.org/web/20090628103157/http://datenzoo.de/pub/install-opentext.txt)  
