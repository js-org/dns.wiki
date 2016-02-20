It happens quite often that pull requests "try" to map files from the ```gh-pages``` branch to ```master``. That results in a big mess, and it is just bogus to change 200+ lines in 19 files when you only whant to add a single subdomain record.

If you have problems to submit a valid pull request with the tools you have choosen, you should try to do it directly on the webfrontend:

- navigate to the file you wantto change: https://github.com/js-org/dns.js.org/edit/master/cnames_active.js
- add your line in the editor
- press the green button

If this doesn´t work for you either I´m willing to help you by adding the the record manually (but thats far from ideal)