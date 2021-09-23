## API keys

To hide API keys, passwords etc. that should not be visible in the repo on Github, their values can be stored as environment variables. These can be put in a file called .env where each line is an environment variable on the format `variable_name=variable_value`. This file must be created locally at the root of the project (under the epic-integration directory).\
\
Intellij IDEA requires a plugin to read the .env-file. Go to File -> Settings... -> Plugins and install the EnvFile plugin, then restart Intellij. To enable the plugin go to Run -> Edit configurations... and there should be a new tab called EnvFile. Check the box labeled "Enable EnvFile", then press the +-icon and find the .env file you created earlier. Environment variables can now be accessed in the code by calling `System.getenv("variable_name")`.\
\
Environment variables currently needed to run the project:
* **epic_private_key** - Ask Ole-Magnus (or someone else who has it) for the key
* **epic_client_id** - You can find this under the Epic app on their website. Copy the field titled "Non-Production Client ID"