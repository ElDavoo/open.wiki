1. Update your system.

`sudo apt update && sudo apt upgrade`  

2. Install apt deps.

`sudo apt install git build-essential libscalar-defer-perl  libmodule-package-perl` 

3. Install cpan deps.

`sudo cpan install Module::Package::Au`

4. Download, build and install st-prove .

`cd`  
`git clone https://github.com/ElDavoo/tapx-harness-socialtext.git`  
`cd tapx-harness-socialtext`  
`make`  
`sudo make install`  


5. Download this repository.

`git clone --depth 1 -b restoration https://github.com/ElDavoo/open.git`


NOTE: All development takes place on branch **restoration**, which is the default.  
All the other branches are untouched.


After all dependencies have been installed, you may proceed to the compilation and install guide.

At the moment, [this is the guide.](https://web.archive.org/web/20210428190929/https://saturn.ffzg.hr/rot13/index.cgi?socialtext_open_wiki_install)  
I will try to rewrite it, TODO