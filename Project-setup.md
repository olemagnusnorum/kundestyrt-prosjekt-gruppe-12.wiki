## API keys

To hide API keys, passwords etc. that should not be visible in the repo on Github, their values can be stored as environment variables. To create an environment variable in Intellij IDEA, go to Run -> Edit configurations... -> Environment variables. Environment variables can be accessed in the code by calling `System.getenv("variable_name")`.\
\
Environment variables currently needed to run the project:
* **epic_private_key** - Ask Ole-Magnus (or someone else who has it) for the key
* **epic_client_id** - You can find this under the Epic app on their website. Copy the field titled "Non-Production Client ID"

## Local HAPI Server

