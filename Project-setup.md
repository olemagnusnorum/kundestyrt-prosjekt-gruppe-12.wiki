## API keys

To hide API keys, passwords etc. that should not be visible in the repo on Github, their values can be stored as environment variables. If you are using Intellij Idea, add an environment variable by going to Run -> Edit configurations... -> Environment variables. To access the value of an environment variable in the code, call `System.getenv("my_environment_variable")`.

Environment variables currently needed to run the project:
* **epic_private_key** - Ask Ole-Magnus for the key