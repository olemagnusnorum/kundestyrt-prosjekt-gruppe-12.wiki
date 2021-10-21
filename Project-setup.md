## API keys

To hide API keys, passwords etc. that should not be visible in the repo on Github, their values can be stored as environment variables. To create an environment variable in Intellij IDEA, go to Run -> Edit configurations... -> Environment variables. Environment variables can be accessed in the code by calling `System.getenv("variable_name")`.\
\
Environment variables currently needed to run the project:
* **epic_private_key** - Ask Ole-Magnus (or someone else who has it) for the key
* **epic_client_id** - You can find this under the Epic app on their website. Copy the field titled "Non-Production Client ID"

## Local HAPI Server

The NAV Ktor server and the HAPI server need to be able to communicate both ways, and for this to work we run them both locally. To set up the HAPI server locally [docker](https://www.docker.com/get-started) needs to be installed. Then download the image of the HAPI server by running `docker pull hapiproject/hapi:latest`. To start a new container running the server, run the command `docker run -p 8000:8080 hapiproject/hapi:latest`. 

To enable the subscription resource for the local HAPI server we have to edit the application.yaml file. First we got to open the docker terminal by running the command `docker exec -it name-of-docker-container bash` in another terminal window. Since this docker container don't come with a terminal based text editor, we have to download one before we can edit the application.yaml file. Run the commands `apt-get update` and `apt-get install vim`. Now navigate and open the application.yaml file with vim by running `vim webapps/ROOT/WEB-INF/classes/application.yaml` and uncomment the lines "subscription:" and "resthook_enabled: true" by typing `i` and removing the hashtags on those two lines. To exit vim press escape and enter `:wq`. Now the HAPI server should be able to use the subscription resource once you restart the docker container.

The container running the server can then be started and stopped in the docker desktop application, and will retain all resources written to the server. For more information see the [HAPI jpa server Github repository](https://github.com/hapifhir/hapi-fhir-jpaserver-starter) or this [Youtube tutorial](https://www.youtube.com/watch?v=EaJpJ0aQjiM) for setting it up.

Which server that is used in the code is decided by the EpicCommunication constructor, and this class is instantiated in the Routing files. To use your own local server use `EpicCoummunication("local")`, and to use the public server use `EpicCoummunication("public")` or `EpicCoummunication()`.