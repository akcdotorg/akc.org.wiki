# Setting-up Compass and Foundation

1. Install Ruby On Rails with rbenv and bundler:  
Follow instructions here: http://wylbur.us/2014-09-10-ruby-sass-and-compass-in-ubuntu-1404-the-right-way-with-rbenv-and-bundler

2. Initialize the project in your local: Assuming your webroot is /var/www/akc-org/
  * cd /var/www/akc-org/
  * git fetch origin
  * git checkout scss-to-compass
  * git pull origin scss-to-compass
  * cd public_html/assets/akcorg/
  * bundle (follow any instructions, report any errors to Kyle, and we'll add to this documentation as we go)

3. When editing scss:
  * cd /var/www/akc-org/public_html/assets/akcorg/
  * bundle exec compass watch
