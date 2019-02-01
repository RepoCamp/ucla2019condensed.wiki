# Commands to run from your host machine

Run these commands from the `californica` directory of your host system – i.e., not inside the container.

- Stop the containers if they're running:
  `docker-compose down`

- Start the containers if they're not running:
  `docker-compose up`

- Connect to a `web` container to run ruby commands:
  `docker-compose run web bash`

  <aside class="notice">
    Note that this doesn't actually connect to the container that's running your web server. Instead, it creates a _new_ container based on the same image. This is the docker philosophy of keeping things isolated – _contained_, if you will.
  </aside>

- Run a single command in a container:
  `docker-compose run web [command]`

  e.g. `docker-compose run web rake db:setup`

- Wipe out everything and start over

  `docker-compose down --volumes` (or just `docker-compose down -v`)

  <aside class="warning">
    The `--volumes` bit tells docker to destroy all your data volumes. This includes your Fedora, Solr, and mysql data, so make sure you only do this if that's what you want!
  </aside>

- See the output from a single container
  `docker-compose logs [container]`
  e.g. `docker-compose logs web`

- Restart the rails server

  `docker-compose restart web`

<!-- - Start Solr, Fedora, and web servers **hydra:server**

  1. Open a separate terminal and connect to a new ssh session where
     you can leave the servers running (see the steps above)
  1. Type `cd /vagrant/duke2018` to change directory to the root of your Rails application
  1. Type `rails hydra:server` to start Solr, Fedora, and the Web server

- Start Solr, Fedora servers for you test environment _hydra:test_server_

  1. Open a separate terminal and connect to a new ssh session where
     you can leave the servers running (see the steps above)
  1. Type `cd /vagrant/duke2018` to change directory to the root of your Rails application
  1. Type `rails hydra:test_server` to start Solr, Fedora, and the Web server
     > _ALTERNATE_ Instead of leaving your test servers running using the command in 3.
     > You can start your servers each time using `rails ci` and Solr and Fedora will start
     > before running the tests and then shut down automatically after the test suite has run -->

<!-- - Editing files

  1. This tutorial assumes that you run the examples within your virtual machine from the `/vagrant/duke2018` directory
  1. The entire `/vagrant` directory in your virtual machine (guest) is shared to your laptop (host),
     so you can use your favorite [editor or IDE](Additional-Resources#editors-and-integrated-development-environments)
     to edit files easily at `path-you-copied-to-on-your-host-system/vagrant/ohsu2018`
  1. Inside the guest machine, you can also use common Linux editors like `vim` and `nano` to edit files. -->

# Commands to run inside a container

Unless otherwise noted, these should be run inside your `web` container – e.g., in a shell you opened with `docker-compose run web bash`.

- Start a Rails console

  1. Type `rails console` to enter the console (or `rails c` for shorthand)

<!-- - Fix Solr if you get an error like `ERROR: Core 'hydra-test' already exists!`

  1. Clear the test solr instance using `rm -rf tmp/solr-test/server/solr/hydra-test`
  1. _ALTERNATE_ Try `solr_wrapper --config config/solr_wrapper_test.yml clean`
  1. Try `rails ci` again and things should work; if not, _ask for help_! -->
