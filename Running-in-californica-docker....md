We're going to try to get californica docker running and run the tutorials from there.  We'll capture details for Bess here...

1. Install docker:  
    mac: `brew cask install docker`  
    linux: ...  
    windows:  ...  
1. Launch docker - varies by OS - you should have a `Docker Desktop` service running in your status bar once docker is launched.
1. Follow the califronica docker setup info here https://github.com/UCLALibrary/californica#getting-started
    ```
    git clone git@github.com:UCLALibrary/californica.git
    cd californica
    mv docker* ../ && rm -r * && mv ../docker* ./
    docker-compose run web bash
   
    #You should now be at a bash prompt inside your docker web container
    bundle config --global frozen 0
    bundle config --delete frozen
    ```
1. Follow the building from scratch info here https://github.com/RepoCamp/ucla2019/wiki/Building-from-Scratch