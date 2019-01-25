This guide walks you through the steps to set up a template-generated instance of Hyrax which can be used with the other tutorials in this Wiki. We have followed the main outline of the [instructions in the Hyrax README](https://github.com/samvera/hyrax#creating-a-hyrax-based-app), and we have added the steps to make using a Vagrant-based virtual machine easier.

## Goals:

* Start a vagrant-based virtual machine
* Set up a Hyrax-based Rails application
* Start Solr, Fedora, and Web servers
* Be able to log into a local Hyrax instance and submit a work

### Prerequisites

* Recent version of VirtualBox installed
* Recent version of Vagrant installed
* A [Vagrantfile](http://camp.curationexperts.com/Vagrantfile) which loads a VM pre-loaded with the Hyrax prerequisites

## Steps

1. Start your VM using `vagrant up` and connect with `vagrant ssh`.
1. Navigate to your working directory - `/vagrant` will give you a VM-mounted instance of the directory from which you started vagrant
    ```shell
    cd /vagrant
    ```
1. *In Californica based docker environments* `bundle config --global frozen 0`
1. Generate a Hyrax application using the basic application template
    ```shell
    rails _5.1.6_ new hyrax_demo -m https://raw.githubusercontent.com/samvera/hyrax/v2.3.3/template.rb --no-spring
    ```
    >NOTE: using the template file above to set up your application is equivalent to running the following individual commands
    >1. Run `rails _5.1.6_ new hyrax-demo --no-spring`
    >1. `cd hyrax-demo`
    >1. Add `gem 'hyrax', '2.3.3'` to your Gemfile
    >1. `bundle install`
    >1. `rails generate hyrax:install -f`
    >1. `rails db:migrate`
1. Change directory to the root of the newly generated application
    ```shell
    cd hyrax-demo
    ```
1. For the tutorials, set background jobs to run inline by editing `config/application.rb` around line 11
    ```ruby
    # after the line
    #   class Application < Rails::Application

        config.active_job.queue_adapter = :inline
    ```
1. *Solrwrapper not used with UCLA docker* ~Point your solr config at the local (already downloaded) Solr instance in `/var/tmp` by adding these lines to the top of  `hyrax-demo/.solr_wrapper`:~
    ```yaml
    version: 6.6.0
    download_dir: /var/tmp
    ```
1. *FCRepowrapper not used with UCLA docker* ~Point your fedora config at the local (already downloaded) Fedora instance in `/var/tmp` by adding these lines to the end of `hyrax-demo/.fcrepo_wrapper`:~
    ```yaml
    version: 4.7.5
    download_dir: /var/tmp
    ```
1. Start Solr, Fedora, and Web servers in a new terminal window.  ~You'll want to leave these running in a separate window while you use your first terminal session for command-line exercises in the tutorials.~
    ```shell
    
    # after you open a new terminal window
    docker compose up
    ```
    then, in the new terminal session after you ssh
    ```shell
    cd /vagrant/hyrax-demo
    bundle exec rails hydra:server
    ```
    >NOTE: alternatively you can start services individually and send them to the background:
    >```
    >cd /vagrant/hyrax-demo
    >solr_wrapper &
    >fcrepo_wrapper &
    >rails server &
    >```
    Leave this session running for the rest of the tutorial. Hold down Ctrl-C to stop the servers,
    and type `exit` when you're done with the terminal window. You can now use your primary terminal window for the remaining exercises.
1. Generate the default admin set:
    ```shell
    bundle exec rails hyrax:default_admin_set:create
    ```
1. Create a work type to be used in future tutorials. To generate a new work type, we follow [the instructions in the Hyrax README](https://github.com/samvera/hyrax#generate-a-work-type). In this case, our work type will be *Image*.
    ```shell
    bundle exec rails generate hyrax:work Image
    ```
    Restart Rails after generating a new work type, if Rails was running already.
1. Open a browser window and go to [`http://localhost:3000`](http://localhost:3000). You should be able to create an account and log in. Once you have logged in, go to [`http://localhost:3000/concern/images/new`](http://localhost:3000/concern/images/new). You should be able to submit a new Work object.

## Sample Code

To see the sample application at this stage, go to https://github.com/RepoCamp/berlin2018/tree/walkthrough