This is a Note for deploying python app to heroku 

1. prepare environment 
    * a free Heroku account
    * Python
    * Setuptools and Pip
    * Virtualenv
    * Postgres installed, if running the app locally

2. Install Heroku Toolbelt (this will give cli for heroku)

    > a reference page for an install issue    
    > https://github.com/heroku/heroku/issues/1758 
3. upload ssh key 

   https://devcenter.heroku.com/articles/keys#adding-keys-to-heroku 
   > heroku keys:add
4. prepare an python app 

    $ git clone https://github.com/heroku/python-getting-started.git    
    $ cd python-getting-started

