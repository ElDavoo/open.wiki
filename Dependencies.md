1. Update your system.

`sudo apt update && sudo apt upgrade`  

2. Install apt deps.

`sudo apt install gettext git build-essential feersum imagemagick libapache-session-wrapper-perl 
 libbsd-resource-perl libscalar-defer-perl libclass-field-perl libanyevent-perl libclone-perl libcoro-perl libdbd-pg-perl libdatetime-perl libdatetime-format-pg-perl libv8-dev 
 libdbi-perl libdigest-sha-perl  libdata-pageset-perl libjson-any-perl libgdbm-dev 
 libemail-valid-perl libexception-class-perl libev-perl libfile-map-perl libfile-slurp-perl libguard-perl libhtml-truncate-perl libjavascript-minifier-xs-perl liblist-moreutils-perl liblog-dispatch-perl libmoosex-singleton-perl libhtml-prettyprinter-perl libxml-feed-perl libhttp-parser-xs-perl libcgi-psgi-perl 
 libipc-run-perl libemail-mime-perl libhtml-scrubber-perl libimager-perl libnet-ldap-perl 
 libmldbm-perl libemail-messageid-perl  libtie-ixhash-perl  libmethod-signatures-perl 
 libmoose-perl libparams-validate-perl libfile-chdir-perl libanyevent-http-perl libmoosex-attributehelpers-perl libmoosex-strictconstructor-perl libtext-autoformat-perl librest-application-perl 
 libmethod-signatures-simple-perl libmodule-package-perl libserver-starter-perl libossp-uuid-perl libperl-dev librtf-writer-perl libsql-abstract-limit-perl libtemplate-perl liburi-fromhash-perl libyaml-perl mecab-jumandic nginx npm perl-doc postgresql svtools`  

For ubuntu 08.04  
`sudo apt-get install gettext git build-essential imagemagick libapache-session-wrapper-perl libbsd-resource-perl libclone-perl libdbd-pg-perl libdatetime-perl libdatetime-format-pg-perl libdbi-perl libdigest-sha-perl libjson-any-perl libgdbm-dev libemail-valid-perl libexception-class-perl libfile-slurp-perl liblist-moreutils-perl liblog-dispatch-perl libxml-feed-perl libipc-run-perl libemail-mime-perl libhtml-scrubber-perl libimager-perl libmldbm-perl libemail-messageid-perl libtie-ixhash-perl libmoose-perl libparams-validate-perl libfile-chdir-perl libtext-autoformat-perl libossp-uuid-perl libperl-dev libsql-abstract-limit-perl libtemplate-perl libyaml-perl mecab-jumandic nginx perl-doc postgresql svtools`  

3. Install cpan deps.

`sudo cpan Module::Package::Au Cache::FileCache Encode::HanConvert Digest::SHA1 Email::Send Judy::1 Template::Plugin::FillInForm WikiText::Socialtext::Parser MooseX::AttributeInflate TheSchwartz::Moosified::Utils Time::Duration::Object PerlIO::via::Logger`  
`sudo cpan -fi AnyEvent::Worker Socialtext::Resting REST::Google::Search Jemplate HTML::WikiConverter
HTML::WikiConverter::Socialtext`  

sudo cpan SMUELLER/ExtUtils-ParseXS-3.11.tar.gz  

4. sudo npm install -g coffee-script@1.1.3 optimist zappa jsdom@4.0.0 jquery@1.6.3 async
4. If you want tests, Download, build and install st-prove .

`cd`  
`git clone https://github.com/ElDavoo/tapx-harness-socialtext.git`  
`cd tapx-harness-socialtext` 
`perl Makefile.PL `
`make`  
`sudo make install`  
` `  

5. Download this repository.

`git clone --depth 1 -b restoration https://github.com/ElDavoo/open.git socialtext`  

NOTE: All development takes place on branch **restoration**, which is the default.  
All the other branches are untouched.


After all dependencies have been installed, you may proceed to [configure the system.](https://github.com/ElDavoo/open/wiki/Configuration)