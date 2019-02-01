This guide assumes you are starting with a template-generated instance of Hyrax and running your application inside a set of docker containers.

## Goals:

* Understand the way an item in Hyrax
  * is displayed in the **User Interface**,
  * is represented in the application **Code**
  * is stored in **Fedora**
  * is indexed in **Solr**

## Lesson Setup

* Open a terminal window and clone this repository and check out the lesson:
  ```bash
   git clone https://github.com/RepoCamp/ucla2019.git hyrax_demo
   cd hyrax_demo
   git checkout walkthrough
  ```
* Start the docker containers
  ```bash
  # from the hyrax_demo directory
  docker-compose up
  ```
    >This launches containers running Solr, Fedora, Redis, a database, and your web application server. You'll leave the containers running for the rest of this lesson. Logs from all of the containers will display in this window, so you can check back here if you want to see log output during any part of the lesson.  

* Open *a new terminal window* and connect to the main samvera web application container  
  ```bash
  # in new terminal window
  cd hyrax_demo
  docker-compose run web bash
  ```
  This should give you a prompt something like `root@5b7d9b5c4b0d:/californica#`  

* Update dependencies:  
  `bundle install`

* Run migrations:  
  `rails db:migrate`

* Create the default Admin Set (an administrative collection -- every work instance deposited must belong to one and only one Admin Set):  
  `rails hyrax:default_admin_set:create`

* Check that your application is running by visiting [http://localhost:3000](http://localhost:3000)
> *TIP:* If you get a can't connect error, your web server container may not have launched successfully due to a bundle error before you ran bundle install.  Try fixing this by opening a new terminal window and restarting the container using `docker restart hyrax_demo_web_1`.

## Steps

1. Inspect an empty repository
You rarely see this in the real world...
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the blue search button labeled `Go`
        *you should see a message like "No results found for your search"*
    * **Code:** in a new terminal window, `rails console`, then enter `Image.count`, then `Collection.count`
        *both should return 0*
    * **Fedora:** go to [http://localhost:8080/fcrepo/rest/dev](http://localhost:8080/fcrepo/rest/dev)
        *check the number of children - what does it look like they are?*
    * **Solr:** go to [http://localhost:8983/solr/#/californica](http://localhost:8983/solr/#/californica)
        *note the document counts under "Statistics" - what shows up when you [search Solr](http://localhost:8983/solr/hydra-development/select?indent=on&q=*:*&wt=json)?*

1. Set up a user and create a work using the **User Interface**
    1. Go to [http://localhost:3000](http://localhost:3000), click on the
       [`Login` link](http://localhost:3000/users/sign_in?locale=en) in the upper right-hand corner
    1. If you haven't created a user yet, click the [`Sign up` link](http://localhost:3000/users/sign_up?locale=en)
       just below the login button
    1. Enter your chosen e-mail and password
    1. From your [Dashboard](http://localhost:3000/dashboard?locale=en), click on the [`Works` link](http://localhost:3000/dashboard/my/works?locale=en) in the left-hand navigation bar
    1. Click on the [`Add new work` button](http://localhost:3000/concern/images/new?locale=en) to add a new item to the repository
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Fill out the fields marked with blue `required` labels
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click on the `Files` tab
    1. Click on the **+ Add Files** button and select a file to upload
       *NOTE: if you copied files from a thumb-drive, there are sample files to use in your `tutorial/vagrant/samples-assets` folder*
       *Notice the Requirements section in the* **SAVE WORK** *panel*
    1. Click the checkbox for the deposit agreement and click the **SAVE** button
    1. Wait a second and take a look at your new Work!

1. Now that you have something in your repository, let's take a look at it
    * **User Interface:** go to [http://localhost:3000](http://localhost:3000), click on the search icon
        *you should see your new item listed in the results along with a facet list to the left*
    * **Code:** from the Rails console, check `Image.count`, then `Collection.count` again
        *you now have 1 work and no collections*
    * **Fedora:** go to [http://localhost:8080/fcrepo/rest/dev](http://localhost:8080/fcrepo/rest/dev)
        *note the number of new children in this container - can you figure out what any of them are?*
    * **Solr:** go to [http://localhost:8983/solr/#/californica](http://localhost:8983/solr/#/californica)
        *check whether the document counts under "Statistics" has changed*

1. Find a work by its identifier
    *Do a search from the user interface and click on your work, you can read the `id` from the work's URL*

    * **User Interface:** go to http://localhost:3000/concern/images/IDENTIFIER
    * **Code:** `i = Image.find(id)`
    * **Fedora:** First find the work using the Rails console, the get a link to it using `i.uri`
    * **Solr:** go to [http://localhost:8983/solr/#/californica/query](http://localhost:8983/solr/#/californica/query) enter `id:your_work_id_here` in the `q` field and click the "Execute Query" button

## Exercises
1. Add an optional field using the **User Interface**
    * Verify the change in the **Code**.  *HINT* use the ID in the url and use it to find the item using the console.
    You might need to use the `.reload` method on your work to refresh attributes in memory.
    * Verify the change in **Fedora**.
    * Verify the change in **Solr**.

1. What other fields are available? Does what you see in the **User Interface** match the code at [hyrax/basic_metadata.rb](https://github.com/samvera/hyrax/blob/master/app/models/concerns/hyrax/basic_metadata.rb)?
Also see: [https://github.com/no-reply/sufia-profile/blob/master/profile.md](https://github.com/no-reply/sufia-profile/blob/master/profile.md)

1. What happens when you add multiple entries for a field?

1. What happens when you remove all the entries for a field?

1. Add a second description using the console. *HINT* you'll need to use the `.save` method to make changes in memory persist to Solr and Fedora.
    * Verify the change in the **User Interface**.
    * Verify the change in **Fedora**.
    * Verify the change in **Solr**.

1. Find the access controls in **Fedora**
    * Change the access control (visibility) using the **User Interface**
    * What changes in **Fedora**

1. Create an empty Collection using the **User Interface**   
    * since this an out of the box hyrax you need to create a collection type first   
      * run in a console (vagrant@camper:/vagrant/berlin2018$)   
      `rails hyrax:default_collection_types:create`
    * Verify that `Collection.count` has changed in the rails console
    * What does the collection look like in **Code**?
    * What does the collection look like in **Fedora**?
    * What does the collection look like in **Solr**?

1. Add a new Work to your collection using the **User Interface**
    * What does the Work look like in **CODE**
    * What does the collection look like now in **Code**?
    * What does the collection look like now in **Fedora**?
    * What does the collection look like now in **Solr**?
    * What does the Work look like in **Solr**?

1. Attach an image to a Work using the UI.  Then look at FileSets (`i.file_sets`) and Files (`i.files`) in the Rails console. Then try `i.file_sets.first.files` to see the files attached to the first file_set.

1. Interact with a File object. You can get a File object like this: `file = i.file_sets.first.files.first`
    1. Find the original `file_name` (`file.file_name`)
    1. Display the `width`, `height`, `color_space`, `profile_name`, `size`, `mime_type`, `fits_version`
    1. Inspect the content
    1. Show predicate mappings inherited from `Hydra::Works::Characterization::ImageSchema`
    https://github.com/samvera/hydra-works/blob/master/lib/hydra/works/characterization/schema/image_schema.rb