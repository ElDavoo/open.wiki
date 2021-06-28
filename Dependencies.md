1. Update your system.

`sudo apt update && sudo apt upgrade`  

2. Install apt deps.

Manually install libv8-3.14-dev  

`sudo apt install gettext git build-essential feersum imagemagick libapache-session-wrapper-perl 
 libbsd-resource-perl libscalar-defer-perl libclass-field-perl libanyevent-perl libclone-perl libcoro-perl libdbd-pg-perl libdatetime-perl libdatetime-format-pg-perl libv8-dev 
 libdbi-perl libdigest-sha-perl  libdata-pageset-perl libjson-any-perl 
 libemail-valid-perl libexception-class-perl libev-perl libfile-map-perl libfile-slurp-perl libguard-perl libhtml-truncate-perl libjavascript-minifier-xs-perl liblist-moreutils-perl liblog-dispatch-perl libmoosex-singleton-perl libhtml-prettyprinter-perl libxml-feed-perl libhttp-parser-xs-perl 
 libipc-run-perl libemail-mime-perl libhtml-scrubber-perl libimager-perl 
 libmldbm-perl libemail-messageid-perl  libtie-ixhash-perl  
 libmoose-perl libparams-validate-perl libfile-chdir-perl libanyevent-http-perl libmoosex-attributehelpers-perl libmoosex-strictconstructor-perl libtext-autoformat-perl librest-application-perl 
 libmethod-signatures-simple-perl libmodule-package-perl libossp-uuid-perl librtf-writer-perl libsql-abstract-limit-perl libtemplate-perl liburi-fromhash-perl libyaml-perl mecab-jumandic perl-doc postgresql svtools`  

3. Install cpan deps.

`sudo cpan Module::Package::Au Cache::FileCache Encode::HanConvert Digest::SHA1 Email::Send Jemplate Judy::1 Template::Plugin::FillInForm WikiText::Socialtext::Parser MooseX::AttributeInflate TheSchwartz::Moosified::Utils Time::Duration::Object PerlIO::via::Logger JavaScript::V8`  
`sudo cpan -fi AnyEvent::Worker Socialtext::Resting REST::Google::Search`  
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